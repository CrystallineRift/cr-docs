# Demo Hold and Account Tags

> Status: merged 2026-12-13 (cr-api #112, cr-api-unity #203, cr-admin-web #53). Server deployed 2026-12-13 (cr-api main c9db175c; `M23003` and `M23004` ran; the hold is **off**, no account is tagged yet); game build v0.2.32. The game side was checked in Play in the Editor with the access answer forced; the server routes are covered by HTTP integration tests. Not yet done: a Play session against the live server with the hold on, and raising the minimum client version before it is turned on. Design: `CR/docs/specs/2026-12-12-demo-hold-design.md`. Game client: [Demo Hold (game client)](?page=unity/54-demo-hold). Studio: [Content Editing, Demo hold](?page=admin-web/01-content-editing#demo-hold).

The demo hold lets one build serve as both the demo and the full game. When the hold is on, an account without full access plays the opening area and Act 1 only. Two things move players to the full game: the master switch (everyone) and the `full-game` account tag (one account). The server holds back exactly one thing, the main story past Act 1. The game client shows the edge (border guard, wagon menu, demo ending); see the client page.

## Account tags

A tag is a short label on an account, granted and revoked by an admin with a reason. The known tag is `full-game`. Any other tag that matches the text rule is accepted, so later pieces (for example `event:<key>`) need no migration.

Migration `M23003CreateAccountTagTable` (Auth database) creates `account_tag`:

| Column | Type | Notes |
|---|---|---|
| `id` | uuid, PK | |
| `account_id` | uuid | |
| `tag` | varchar(64) | Stored trimmed and lower-cased |
| `granted_by` | varchar(128) | Operator label from `AdminActor` (not an account id) |
| `reason` | varchar(500) | Trimmed |
| `created_at`, `updated_at` | timestamp | `updated_at` is when the tag was granted or last revived |
| `deleted` | boolean | Revoke sets it |

Rules:

- Unique index `idx_account_tag_account_tag` on (`account_id`, `tag`), with no `deleted` term. A grant is an upsert (`on conflict (account_id, tag) do update set deleted = false, ...`), so a tag that was granted, revoked and granted again keeps one row.
- Tag text must match `^[a-z0-9:-]{1,64}$` after trimming and lower-casing (`AccountTags.Normalize`, `AccountTags.IsValid`).
- Code: `Auth/CR.Auth.Data/Interface/IAccountTagRepository.cs`, `BaseAccountTagRepository` and its Postgres and SQLite subclasses. Registered keyed (`AuthConstants.AUTH_DB`) and non-keyed in `Program.cs`.

### Admin routes

All under `/api/v1/admin/accounts` (admin policy, in `AdminAccountEndpoints`).

| Route | Body | Result |
|---|---|---|
| `GET /{accountId}/tags` | none | 200, list of `{ tag, grantedBy, reason, grantedAtUtc }`, sorted by tag |
| `PUT /{accountId}/tags/{tag}` | `{ "reason": "..." }` | 204. 400 for a bad tag (`UnknownTag`) or blank reason; 404 when the account does not exist. Re-granting a live tag is still 204. |
| `DELETE /{accountId}/tags/{tag}` | `{ "reason": "..." }` | 204, also when the tag was not live. 400 for a bad tag or blank reason; 404 when the account does not exist. |

The account list (`GET /api/v1/admin/accounts`) now fills `tags` on each row with one repository call for the page (one query per account over a single connection).

### Audit

Every grant and revoke writes an admin action row: kind `GrantTag` (29) or `RevokeTag` (30), the target account, the trimmed reason and metadata `{ "tag": "<tag>" }`. A revoke of a tag that was not live writes no row: only a real revoke is audited.

### Account merge

When two accounts merge (email-code link), the target keeps the union of tags. Each live source tag the target lacks is copied with the source's grantor and reason; a tag the target already has keeps its own grant. The source's tag rows are then soft-deleted. The merge log line and `AccountMergeFinalizeResult` carry `tagsCopied`.

## Hold settings

Migration `M23004AddDemoHoldToAppConfig` adds four columns to the `app_config` singleton (Game database, so it also reaches the offline floor):

| Column | Type | Default | Meaning |
|---|---|---|---|
| `demo_hold_enabled` | boolean | `false` | The master switch |
| `demo_allowed_regions` | text, CSV | `1a,1b,2a,2b` | Location-save region keys a held account may play in |
| `demo_allowed_quest_lines` | text, CSV | `line-act-1` | Main-story `quest_line` values a held account may take |
| `demo_return_location` | text | `farm` | Wagon stop key the client returns a held player to |

The CSV columns are read and written normalised: trimmed, lower-cased, empties and duplicates dropped, order kept (`DemoHoldSettingsExtensions`). The allowed top-level regions are derived, not stored: the leading digits of each allowed key (`1a` gives `1`), so the default gives `1` and `2`.

### Admin route

`PUT /api/v1/admin/app-config/demo-hold` (admin policy), body:

```json
{ "enabled": true, "allowedRegions": ["1a","1b","2a","2b"], "allowedQuestLines": ["line-act-1"], "returnLocation": "farm" }
```

Validation, in order (each failure is a 400 problem with the sentence shown):

1. A body is required.
2. No region, quest line or return location longer than 64 characters.
3. When `enabled` is true: at least one region, at least one quest line, and a non-blank return location.
4. Every quest line must be a main-story line (`QuestMainStoryExtensions.IsMainStoryLine`: `line-act-<n>`, optionally with a `-` spoke suffix). Others are named: "Not main-story quest lines (expected line-act-<n>): ...". A typo here would otherwise hold the whole main story.
5. Every region key must exist (`IWorldLocationDiscoveryService.AreaKeyExistsAsync`, which includes the legacy area keys). Unknown keys are named.

Quest lines are checked for their shape only, not against the quests that exist. The return location is not checked against content. The server does not check that the return stop lies in an allowed region.

The response, and `GET /api/v1/admin/app-config`, now carry `demoHoldEnabled`, `demoAllowedRegions`, `demoAllowedQuestLines`, `demoReturnLocation` and `fullGameAccounts` (how many accounts hold `full-game` live).

## Who is held

`GameAccessService` (`Game/CR.Game.Domain.Services/Implementation/Access/`) answers per account on every call (nothing is baked into the token). In order:

1. Hold off: full, with no tag or role read. With the switch off the hold costs one settings read per quest operation and nothing else.
2. Accountless (`Guid.Empty`, for example a service-key token): full.
3. The account has `full-game`: full.
4. The account has the `admin` or `content_editor` role: full.
5. Otherwise: demo, with the allowed regions, the derived top-level regions, the allowed quest lines and the return location.

While the hold is on the result carries the account's live tags. With it off the service reads none; the access endpoint reads them itself so its answer still lists them.

## What the server withholds

`DemoHoldQuestRule.IsHeld(template, access)` in the Quests domain:

- Not held: never.
- A main-story quest: held when its `quest_line` is empty or not in the allowed lines.
- Any other quest whose `area_key` is all digits (a top-level region): held when that region is not allowed.
- Anything else (empty or legacy `area_key` such as `Meadow`): not held.

Where it applies in `QuestDomainService`:

| Intent | Result when held |
|---|---|
| Available quests | Held quests are left out of the list, so the auto-granter never sees them |
| Player accept (by id or content key) and server grants that are not an admin action | `QuestDemoHoldException`; REST answers 409 `{ "code": "demo-hold", "error": "demo_hold", "message": ... }`. Only where an instance would be created or restarted: accepting a quest the account already holds (live or completed) stays the usual no-op, so a quest taken before the hold was turned on is not refused. |
| Location discovery quest grant | Treated as nothing granted; the location claim is released so a later entry retries after the hold lifts |
| Admin complete | Exempt: the operator decided |

The stable error code is `demo-hold`. The game shows it as `ui.error.demo-hold`.

The access service is optional in `QuestDomainService`. Offline play does not wire it, so offline nobody is held; whether the game offers offline play at all is a client rule (see the client page).

### The one known fall-through quest

`quest-heavy-pinecone` has `area_key` `Meadow` and no quest line, so the rule lets it through. It lies inside the demo area anyway.

## The access read

`GET /api/v1/account/access` (player policy, `Bootstrap` rate limit, `AccountAccessEndpoints`). The account comes from the token. An accountless token answers full with no tags.

```json
{ "mode": "demo", "allowedRegions": ["1a","1b","2a","2b"], "returnLocation": "farm", "tags": [] }
```

`mode` is the string `demo` or `full`. A full answer has an empty region list and an empty return location.

## Version check

The anonymous version check now includes `demo_hold_enabled` (the global switch), so the main menu knows it before anyone signs in. The per-account half comes from the access read.

## Not enforced on the server (on purpose)

The owner chose the lean version: the switch and the tag are the fulcrum, and no effort goes into sealing the game against a modified client. These were considered and not built:

- Refusing location saves, discoveries and pickups outside the allowed regions.
- Giving wild spawners a region on the server so battles outside the area can be refused.
- Rewriting where a held account is stored when it is already past the edge.
- A server-recorded "demo completed" event.
- A Studio count of accounts past the edge, and a filter by tag.

On an unmodified game, a held player is turned back at every border and never receives the Mirandale questline. A modified client could walk past the border and battle what lives there, but still gets no story past Act 1. Any of the checks above can be added later without changing the rest.

Known limits: the demo ending's "seen" flag is on the device, so a second device shows it again; side quests are judged by top-level region only.

## Rollout

1. Deploy with the switch off. Nothing changes for players.
2. Tag the current testers `full-game` in Studio (System → Accounts → Tags).
3. Raise the minimum client version to the first build that understands the hold, by hand on the server (there is no admin route for it).
4. Turn the switch on in Studio (System → Game Config → Demo hold) when the owner says so.

Both migrations touch tables the offline floor carries, so rebake and commit the floor before tagging the build.

## Give one account the full game

In Studio, System → Accounts, press **Tags** on the account's row, press the `full-game` shortcut (or type the tag), type a reason and press **Add tag**. Or call `PUT /api/v1/admin/accounts/{accountId}/tags/full-game` with `{ "reason": "..." }`. It takes effect on the account's next request; the game picks it up at its next session start.
