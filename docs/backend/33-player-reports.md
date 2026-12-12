# Player Reports

> Status: built 2026-12-11 on `feature/player-reports` in cr-api, cr-api-unity and cr-admin-web; not merged or deployed yet. Replies to players (this page's "Replies to players" section) built 2026-12-12 on `feature/report-replies` in the same three repos; not merged or deployed. Design: `CR/docs/specs/2026-12-10-player-reports-design.md`. Game client: [Player Reports (game client)](?page=unity/53-player-reports). Studio: [Reports](?page=admin-web/12-reports).

A player report is a bug report, an idea or another note that a player sends from the game. It holds the player's text, a few facts about the running game (diagnostics) and, optionally, a screenshot and this session's game log. Operators read and triage reports in Studio under **Live Ops → Reports**.

## Who decides what

Sending a report is an intent. The server decides whether it is accepted and what is stored.

- The account comes from the bearer token, never from the body.
- The body may name a `trainerId`. The server keeps it only when the token's account owns that trainer; otherwise the report is stored with no trainer. A trainer that cannot be read is also stored as no trainer.
- Status, the report code, timestamps and attachment keys are set by the server.
- A report never changes game state. Nothing in it is read by gameplay code.

The domain is `cr-api/Feedback/` (same layout as `Analytics/`). It is server only: it is not in the Unity package, has no offline table and needs no floor rebake. It uses the main database.

## Tables

Migration `M23001CreateFeedbackTables`. All three tables use soft deletes (`deleted`), and every query filters `deleted = false`.

`feedback_report`

| Column | Type | Notes |
|---|---|---|
| `id` | uuid, PK | |
| `code` | varchar(12), unique | Short reference shown to the player and in Studio, for example `R-7K3F9Q`. Random; a new one is drawn on collision (up to 5 tries). |
| `account_id` | uuid | From the token |
| `trainer_id` | uuid, null | Kept only when the account owns the trainer |
| `kind` | varchar(16) | `bug`, `feature` or `other` |
| `summary` | varchar(120) | |
| `description` | varchar(4000) | |
| `status` | varchar(16) | `new`, `open` or `closed`; new reports start as `new` |
| `client_version` | varchar(32), null | Clamped to 32 characters |
| `platform` | varchar(32), null | Clamped to 32 characters |
| `play_mode` | varchar(8), null | `online` or `offline`; any other value is stored as null |
| `diagnostics_json` | text, null | Free-form string map, at most 8 KB serialized |
| `screenshot_key`, `screenshot_bytes` | varchar(200) / int, null | Store key and size of the JPEG |
| `log_key`, `log_bytes` | varchar(200) / int, null | Store key and gzipped size of the log |
| `created_at`, `updated_at` | timestamp | UTC |
| `player_seen_at` | timestamp, null | The `created_at` of the newest reply the player has seen (migration `M23002`) |
| `deleted` | boolean | |

Indexes: unique `code`; `(status, created_at)`; `(account_id, created_at)`.

`feedback_response` holds operator responses on a report: internal notes and replies to the player.

| Column | Type | Notes |
|---|---|---|
| `id` | uuid, PK | |
| `report_id` | uuid | Indexed |
| `author_account_id` | uuid | The admin who wrote it |
| `body` | varchar(4000) | |
| `visible_to_player` | boolean | `false` = internal note, `true` = reply the player can read |
| `created_at` | timestamp | |
| `emailed_at` | timestamp, null | Set when the reply email was reserved, sent, or timed out (migration `M23002`); counts toward the email caps |
| `email_outcome` | varchar(20), null | `sending`, `sent`, `no_address`, `not_configured`, `cap_reached` or `failed`; null for internal notes (migration `M23002`) |
| `deleted` | boolean | |

`feedback_settings` has one live row, seeded by the migration with the defaults.

| Column | Default | Notes |
|---|---|---|
| `max_open_per_account` | 5 | |
| `max_reports_per_day` | 500 | |
| `max_attachment_mb_per_day` | 400 | |
| `updated_at`, `updated_by_account_id` | null | Set on each Studio save |

## Attachment storage

`IFeedbackAttachmentStore` puts, reads and deletes objects by key. `FeedbackAttachmentStoreFactory` picks the store from `Feedback:Storage`.

| Mode | Store | Notes |
|---|---|---|
| `none` (default) | `NoFeedbackAttachmentStore` | Reports are saved; screenshots and logs are dropped. The API starts unchanged before any setup. |
| `disk` | `DiskFeedbackAttachmentStore` | Files under `Feedback:Disk:Path`. For local development and tests. A key can never resolve outside that folder. |
| `s3` | `S3FeedbackAttachmentStore` | Private bucket `crystallinerift-feedback` |

| Config key | Used by |
|---|---|
| `Feedback:Storage` | `s3`, `disk` or `none` |
| `Feedback:Disk:Path` | `disk` |
| `Feedback:S3:Bucket` | `s3` |
| `Feedback:S3:Region` | `s3` |
| `Feedback:S3:AccessKeyId` | `s3` |
| `Feedback:S3:SecretAccessKey` | `s3` |

A missing key or an unknown mode logs a warning and falls back to `none`, so the API still starts. The S3 credentials are read by name, never from the ambient AWS environment pair (that pair belongs to the SES user).

Keys are made by the server, never taken from the client:

```
reports/<yyyy>/<mm>/<report id>/screenshot.jpg
reports/<yyyy>/<mm>/<report id>/log.txt.gz
```

The bucket is private: Block Public Access on, SSE-S3, no CloudFront, no CORS. A lifecycle rule expires objects under `reports/` after 180 days. The IAM user `cr-api-feedback` may put, get and delete under `reports/`, and list the bucket (`s3:ListBucket`, so a missing key reads as not found). Setup steps are in `cr-ops/README.md`, section "Player reports (S3 attachments)".

Studio never gets a store URL. The admin routes read the object and stream the bytes to the admin caller. There are no presigned URLs.

Storing an attachment is best effort. If a put fails, or recording the keys fails (the stored objects are then removed), the error is logged and the report is kept without that file: the answer is still 201 with `screenshotStored` / `logStored` false.

## Limits

| Limit | Default | Where it is edited | What happens |
|---|---|---|---|
| Open reports per account | 5 | Studio, Live Ops → Reports → Limits | Counts reports with status `new` or `open`, all kinds together. At the limit the POST answers 409 `open_report_limit`. Closing a report frees a slot. |
| Open reports per account = 0 | | same | Pauses all new reports: 503 `reports_paused` |
| Reports per day (all players) | 500 | same | Counted from the start of the UTC day, including reports deleted that day. At the cap the POST answers 503 `reports_paused` and a warning is logged. |
| Attachment MB per day (all players) | 400 | same | Stored attachment bytes since the start of the UTC day, including reports deleted that day. Once reached, reports are still accepted but their screenshot and log are dropped (a warning is logged). |
| Submits per IP | 10 per hour | `RateLimits:FeedbackSubmitPerHour` | Fixed-window policy `cr-feedback-submit` on the POST; 429 when exceeded |

The open limit is checked before the insert and again after it: when two submits race past the check, the newer report is withdrawn (soft-deleted, nothing stored) and answers 409. The first four are counted from the database and read from `feedback_settings`, so they survive a deploy and change without one. Each setting accepts 0 to 100000.

Reports from shadow-banned accounts are accepted and flagged in the Studio list.

## Routes

### Player

Bearer token, policy `RequirePlayer`.

| Route | Request | Response |
|---|---|---|
| `POST /api/v1/feedback/reports` | JSON body below, at most 1.5 MB | 201 `{ id, code, screenshotStored, logStored }` |
| `GET /api/v1/feedback/reports/allowance` (rate limit `PlayerIntent`, per account) | | 200 `{ canSubmit, openCount, maxOpen, reason }`; `reason` is null, `open_report_limit` or `reports_paused` |
| `GET /api/v1/feedback/reports/mine` (rate limit `PlayerIntent`) | | 200 MyReports (see "Replies to players"); 401 |
| `POST /api/v1/feedback/reports/{id}/seen` (rate limit `PlayerIntent`) | `{ "lastReplyId": "<reply id>" }` | 204; 400 when `lastReplyId` is missing or empty; 401; 404 when the report is not the caller's live report or the reply is not one of its live visible replies |

POST body (camelCase). Every field after `description` is optional.

```json
{
  "kind": "bug",
  "summary": "Short summary",
  "description": "What happened",
  "trainerId": "<trainer id>",
  "clientVersion": "0.2.29",
  "platform": "linux-deck",
  "playMode": "online",
  "diagnostics": { "scene": "Core", "area": "Meadow" },
  "logText": "<scrubbed log text>",
  "screenshotJpegBase64": "<base64 JPEG>"
}
```

| Status | When |
|---|---|
| 201 | Accepted |
| 400 | Validation failed or the body is not valid JSON; the problem `title` names the field |
| 401 | No account in the token |
| 409 | `{ "code": "open_report_limit", "openCount": 5, "maxOpen": 5 }` |
| 413 | Body larger than 1.5 MB (checked on Content-Length and while reading) |
| 429 | Per-IP limit |
| 503 | `{ "code": "reports_paused" }` (open limit set to 0, or the daily report cap reached) |

### Validation

| Field | Rule |
|---|---|
| `kind` | `bug`, `feature` or `other` (case-insensitive) |
| `summary` | 1 to 120 characters after trimming |
| `description` | 1 to 4000 characters after trimming |
| `diagnostics` | String map, at most 8 KB serialized |
| `logText` | At most 384 KB UTF-8. Gzipped before it is stored. |
| `screenshotJpegBase64` | Valid base64, decoded at most 525 KB, a JPEG (magic bytes and header are checked by `JpegInspector`, no full decode), at most 4096 px on a side |
| `playMode` | `online` or `offline`; anything else is stored as null |
| `clientVersion`, `platform` | Clamped to 32 characters |

### Admin

Policy `RequireAdmin`, under `/api/v1/admin/feedback`.

| Route | Request | Response |
|---|---|---|
| `GET /reports?status=&kind=&limit=&offset=` | `status` new / open / closed, `kind` bug / feature / other; `limit` default 50, 1 to 200 | 200 `{ total, countsByStatus: { new, open, closed }, items: [ReportSummary] }`, newest first; 400 for an unknown status or kind |
| `GET /reports/{id}` | | 200 ReportDetail; 404 |
| `PATCH /reports/{id}` | `{ "status": "new" \| "open" \| "closed" }` | 200 ReportDetail; 400; 404 |
| `POST /reports/{id}/responses` | `{ "body": "...", "visibleToPlayer": false }`, body 1 to 4000 characters. `false` is an internal note, `true` a reply to the player (any status). | 200 ReportDetail; 400; 404 |
| `GET /reports/{id}/screenshot` | | 200 `image/jpeg`; 404 when none, deleted or expired |
| `GET /reports/{id}/log` | | 200 `text/plain; charset=utf-8` (gunzipped, read up to 5 MB); 404 when none or expired |
| `DELETE /reports/{id}` | | 204; 404 |
| `GET /settings` | | 200 Settings |
| `PUT /settings` | `UpdateFeedbackSettingsRequest` `{ maxOpenPerAccount, maxReportsPerDay, maxAttachmentMbPerDay }`; all three required, each 0 to 100000. Upserts the settings row. | 200 Settings; 400 |

The screenshot and log answers carry `Content-Disposition: attachment; filename="<code>.jpg"` (or `<code>.log.txt`) `X-Content-Type-Options: nosniff` and `Cache-Control: no-store`. A missing or expired object (including S3 AccessDenied on a missing key) answers 404.

| Shape | Fields |
|---|---|
| ReportSummary | `id, code, kind, summary, status, clientVersion, platform, playMode, accountId, accountName, trainerId, trainerName, accountFlagged, hasScreenshot, hasLog, responseCount, awaitingPlayerRead, createdAtUtc, updatedAtUtc` |
| ReportDetail | ReportSummary plus `description, diagnostics, screenshotBytes, logBytes, playerHasEmail, responses: [ { id, authorAccountId, body, visibleToPlayer, createdAtUtc, emailedAtUtc, emailOutcome } ]` |
| Settings | `maxOpenPerAccount, maxReportsPerDay, maxAttachmentMbPerDay, updatedAtUtc, updatedByName` |

`awaitingPlayerRead` is true when the newest player-visible reply is later than `player_seen_at` (or the player has seen none). `playerHasEmail` is true when the reporter's account has a verified email and mail is configured, so a reply would also be emailed; the address itself is never returned. `emailOutcome` is null for internal notes.

`accountFlagged` is true when the account is under an active shadow ban. `trainerName` is read from the trainer repository. `accountName` and `updatedByName` are in the shape but the server does not fill them yet (an account has no display name, and its email is kept off the list).

Delete soft-deletes the report and deletes its screenshot and log from the store. A failed object delete is logged; the report stays deleted.

## Replies to players

An operator response with `visibleToPlayer: true` is a reply the player can read in the game (System → My reports) and, when the account has a verified email, also by email. It is accepted for a report in any status. `visibleToPlayer: false` stays an internal note that the player never sees.

### Unread

Unread is derived, not stored as a flag. A report is unread when its newest live visible reply was created later than `feedback_report.player_seen_at`, or the player has never seen a reply (`FeedbackReadExtensions.IsAwaitingPlayerRead`). Studio shows the same value as `awaitingPlayerRead`.

The seen route is an intent: the client names the newest reply it showed, and the server copies that reply's stored `created_at` into `player_seen_at`. The update keeps the later of the saved value and the reply's time, so it never moves backwards, and ownership (`account_id` from the token) is in the `WHERE`.

### MyReports shape

`GET /api/v1/feedback/reports/mine` returns the caller's 20 newest live reports (`PlayerReportService.MineLimit`), newest first:

```json
{
  "unreadCount": 1,
  "items": [
    {
      "id": "<report id>", "code": "R-7K3F9Q", "kind": "bug", "summary": "...", "description": "...",
      "status": "open", "createdAtUtc": "2026-12-12T10:00:00Z", "unread": true,
      "replies": [ { "id": "<reply id>", "body": "...", "createdAtUtc": "2026-12-12T11:00:00Z" } ]
    }
  ]
}
```

Only player-visible replies are included. Internal notes, the author's account id and the email outcome never reach the player.

### Reply email

`IFeedbackReplyNotifier` sends the email. The domain default is `NoFeedbackReplyNotifier` (in-game only, outcome `not_configured`). `AddFeedbackReplyEmail` in `CR.Feedback.Service.REST` replaces it with `EmailFeedbackReplyNotifier` (call it after `AddFeedbackDomainServices`; the AIO `Program.cs` does).

- **Verified address only.** The email goes to the account's verified address from `IAccountVerifiedEmailRepository.GetVerifiedEmailAsync`, never to an address from a request. An account email can be set without proof (for example on Studio/operator paths), so `accounts.email` alone is not enough. An address counts as verified only while `LOWER(email) = LOWER(verified_email)`; see [Auth and Accounts](?page=backend/06-auth-and-accounts).
- **Reservation before send.** When a visible reply is saved, its row is written with `emailed_at` = now and `email_outcome = sending`, so concurrent replies count each other against the caps. The outcome replaces `sending` when the notifier returns. `sent` keeps `emailed_at`; a timeout (10 s, `FeedbackAdminService.DefaultReplyEmailTimeout`) records `failed` and keeps `emailed_at` (SES may have accepted it); other outcomes clear it. Recording the outcome is retried once; if it still fails the row stays `sending` and keeps counting.
- **Caps.** Replies emailed in the last 24 hours may not exceed `Feedback:ReplyEmailsPerDay` (default 100). Sign-in codes sent plus replies emailed in the last 24 hours may not exceed the shared `Email:DailySendCap`, so replies cannot use up the budget for sign-in codes. Over either cap the outcome is `cap_reached` and a warning is logged.
- **Best effort.** The email never fails the reply. Any exception is `failed`.
- **Content.** Subject "Reply to your Crystalline Rift report <code>". The body has our own text, the report code and date, and the operator's reply, rendered through `EmailLayout`. No player-written text (summary or description) is included.
- **Privacy.** The address is never logged, audited or returned. Error logs carry the exception type only, since a message can echo the recipient.

| Outcome | Meaning |
|---|---|
| `sending` | Reserved, the send is in flight (or recording the result failed) |
| `sent` | Handed to the mail sender |
| `no_address` | The account has no verified email; the reply is in-game only |
| `not_configured` | No mail sender (or the in-game-only notifier); in-game only |
| `cap_reached` | A daily cap was reached; in-game only |
| `failed` | The send threw or timed out |

Real SES delivery of the reply email has not been tested; the tests use a fake sender.

## Adding a route

Every feedback route has a row in the route policy manifest, `Convenience/CR.Api.IntegrationTests/RoutePolicyCoverageTests.cs`. A new route needs a row there or that test fails. The player routes `GET /reports/mine` and `POST /reports/{id}/seen` are `Player` / `Account` rows (the token's own reports only; another account's id is 404). `POST /reports/{id}/seen` also has an exemption row in `IdempotencyKeyHttpTests.cs`: it is a read marker, not game state, and a replay can never move it backwards.

## Audit

Every admin write records an admin action (Moderation's audit log), with the report id and code in `Metadata`. A failed audit write is logged and does not fail the change.

| Kind | Value | Recorded on |
|---|---|---|
| `FeedbackStatus` | 25 | Status change (before and after) |
| `FeedbackReply` | 26 | Internal note added, or reply sent to player (metadata carries `visibleToPlayer` and `emailOutcome`, never the address) |
| `FeedbackDelete` | 27 | Report deleted |
| `FeedbackSettings` | 28 | Limits changed (before and after) |

## Account merge

`FeedbackAccountMergeParticipant` moves `feedback_report.account_id` and `feedback_response.author_account_id` from the losing account to the surviving one, so reports made on an anonymous account survive link-later.

## Not in v1

- Player replies back to the team (the player sends a new report instead).
- A global hotkey or gamepad chord.
- A title-screen entry (there is no token there).
- The previous session's log, for "it crashed last time" reports.
- Saving a report to disk when offline, or a queue to send later.
- Text search and a version filter in Studio.

## Try it locally

Set disk storage, start the AIO server, and post a report with a player token.

```bash
cd cr-api/Convenience/CR.REST.AIO
Feedback__Storage=disk Feedback__Disk__Path=/tmp/cr-feedback dotnet run --framework net8.0
```

```bash
curl -s -X POST http://localhost:5000/api/v1/feedback/reports \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"kind":"bug","summary":"Test report","description":"Sent from curl","logText":"line one\nline two"}'
```

The answer is 201 with the report code and `"logStored": true`. The log is at `/tmp/cr-feedback/reports/<yyyy>/<mm>/<report id>/log.txt.gz`. Use the port your AIO prints at startup. `GET /api/v1/feedback/reports/allowance` with the same token shows the open count.
