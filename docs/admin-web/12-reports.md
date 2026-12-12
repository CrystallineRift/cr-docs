# Reports

> Status: built 2026-12-11 on `feature/player-reports` (cr-admin-web, with cr-api and cr-api-unity); not merged yet. Server side: [Player Reports](?page=backend/33-player-reports). Game side: [Player Reports (game client)](?page=unity/53-player-reports).

**Live Ops → Reports** (`/live/reports`, admin scope) is where operators read the bug reports and ideas that players send from the game's System tab (Feedback card, **Report** button). Reports contain screenshots and logs, which are player data, so the page and its routes are admin only.

## The list

- **Status tabs:** New, Open, Closed and All, each with its count. The page opens on New.
- **Kind filter:** All kinds, Bug, Feature or Other.
- Columns: Code, Kind, Summary, Player, Version, Platform, Created, Attached. A player whose account is under an active shadow ban is marked "flagged". Attached shows IMG when a screenshot is stored and LOG when a log is stored.
- Newest first, 50 per page, with page controls under the table.
- The tab, filter, page and selected report are in the URL, so a link to a report can be shared with another admin.

## A report

Click a row to open it on the right.

- **Header:** code, kind and status, and a link to the player's dossier (Live Ops → Players, with the trainer selected when the report names one). The trainer is only shown when the player's account owns it.
- **Status:** New, Open or Closed. A report counts towards the player's open-report limit while it is New or Open; closing it frees a slot.
- **Description:** the player's text.
- **Diagnostics:** client version, platform, play mode and every diagnostic the game sent (build commit, OS, device, GPU, resolution, language, scene, area, position, tracked quest).
- **Screenshot:** fetched with your sign-in and shown in the page; click it to open full size. "Screenshot not stored / expired." means the player did not include one, storage was off, the daily attachment cap was reached, or the file passed its 180-day expiry.
- **Log:** this session's game log, already scrubbed of tokens, emails, URLs and user folder names (content ids are kept). Shown in a monospace block, with **Download log**. "Log not stored / expired." has the same reasons as the screenshot.
- **Internal notes:** notes for the team, with author and time. Players cannot see them. Players cannot read replies in v1, so there is no "reply to player" control.
- **Delete:** asks for confirmation ("The report, its screenshot and its log are deleted too. This cannot be undone."). The report is removed from Studio and its screenshot and log files are deleted from storage.

Every status change, note, delete and limits change is written to the audit log (kinds `FeedbackStatus`, `FeedbackReply`, `FeedbackDelete`, `FeedbackSettings`).

## Limits

The **Limits** panel at the top of the page holds three numbers. They are stored in the database and take effect on the next report, with no deploy. Each accepts 0 to 100000, and all three are saved together. The daily caps also count reports deleted that day.

| Field | Default | What it does |
|---|---|---|
| Max open per player | 5 | How many New or Open reports one account may have at once (all kinds together). At the limit the game tells the player how many they have open and will not send. **0 pauses all new reports.** |
| Max reports per day | 500 | Reports accepted from all players in one UTC day. At the cap the game tells players reports are paused until the next day. |
| Max attachment MB per day | 400 | Screenshot and log megabytes stored in one UTC day, all players. Once reached, reports are still accepted but without their screenshot and log. |

Press **Save limits** to apply. There is also a per-IP limit of 10 reports an hour, set in server configuration (`RateLimits:FeedbackSubmitPerHour`), not here.
