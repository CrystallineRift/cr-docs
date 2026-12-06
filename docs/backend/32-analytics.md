# Gameplay Analytics

> Status: merged and deployed 2026-12-05 (cr-api #107, cr-api-unity #197, cr-admin-web #48); the client side ships in game build v0.2.27. Numbers start from that deploy. Design: `CR/docs/specs/2026-12-05-analytics-design.md`.

What players do, recorded on our own server so we can answer: which quests get finished, how often each creature is captured, what each spawner produces, where players travel, where they get stuck, and what breaks. Online play only. An offline trainer records nothing and nothing from offline play is ever sent.

## Why it is custom (not Unity Analytics)

The facts we want are decided by the server: a quest completed, a capture succeeded or failed, a spawner rolled a creature. A client-side analytics SDK would have the client report those, which the server-authoritative rule forbids trusting. The server already passes every decided outcome through one pipeline (`IProgressOutcomeSink` → `IProgressOutcomeHandler`), so one more handler sees them all. The client also already reports its position (see [Server-Counted Steps](31-server-counted-steps.md)), so the travel heat map needs no new client reporting.

## What is recorded

| Signal | Who decides it | Kind | Subject | Extra |
|---|---|---|---|---|
| Quest accepted | server, quest accept path (new acceptances, restarts and server grants; not idempotent replays) | `quest_accepted` | quest key | detail = accept reason |
| Quest completed | server outcome `QuestCompleted` | `quest_completed` | quest key | |
| Capture attempt | server, `CaptureAttemptService` | `capture_attempt` | species key | outcome `captured` or `failed` |
| Wild encounter | server, battle start by intent (the spawner's roll) | `encounter_started` | spawner key | detail = species key, quantity = level |
| Battle ended | server outcomes `BattleWon` / `BattleLost` | `battle_won` / `battle_lost` | | |
| Creature defeated, trainer defeated, location first entered, item collected, creature level reached | server outcomes | `creature_defeated`, `trainer_defeated`, `location_discovered`, `item_collected`, `creature_level_reached` | outcome subject | quantity |
| Travel | server, each accepted position report | heat bin `travel` | | |
| Faint spot | server, `BattleLost` at the trainer's last saved position | heat bin `faint` | | |
| Stuck | client telemetry | `client_stuck` + heat bin `stuck` | | area key, x, z |
| Client error | client telemetry | `client_error` | exception type or server error code | detail, client version, platform |
| Server error | server, any response that ends 5xx | `server_error` | route template | detail = exception type name only |

Capture attempts are recorded once per real attempt: `captured` after the creature is placed, `failed` after a failed roll. A lost claim, full storage, a refused target and replays record nothing. Trainer battles do not record `encounter_started`.

"Where players get stuck" has three answers: the `stuck` heat layer (the player pushed and did not move), the `faint` layer, and quests that are accepted but not completed.

## Storage

Domain `Analytics/` (server only: it is not in the Unity package, has no offline table and needs no floor rebake). Migration `M22001`. Connection string `ConnectionStrings:AnalyticsDatabase`, falling back to the Stat database when unset.

| Table | Holds | Retention |
|---|---|---|
| `analytics_event` | one row per event: kind, subject, outcome, quantity, account and trainer ids, area key, x, z, client version, platform, detail (512) | 90 days, pruned |
| `analytics_heat_bin` | a count per (kind, UTC day, area key, bin x, bin z); bins are 8 m (`floor(x / 8)`, `floor(z / 8)`) | 180 days, pruned |

Heat bins carry no account or trainer id. Pruning is a hard delete, the same as spawn-history and session pruning, and runs at most once a day.

Recording never fails or slows a gameplay request. `IGameplayAnalytics.Track` only puts the event on a bounded in-memory queue and returns; it adds no database read to the request. An event carries ids (`SubjectId`), and the background writer resolves them: the species key for a capture or an encounter, and the trainer's last saved position for a faint spot (no saved position means no faint bin). A hosted writer flushes every 2 s or 100 events, sums heat increments in memory and upserts them. A failed write is logged and that batch is dropped.

There are two queues. Server-decided events use one (default 10,000; the oldest is dropped when full). Client telemetry uses its own (default 2,000; the newest is dropped when full), so a flood of client reports cannot push out server events.

| Config key | Default |
|---|---|
| `Analytics:QueueCapacity` | 10000 |
| `Analytics:ClientQueueCapacity` | 2000 |
| `Analytics:BatchSize` | 100 |
| `Analytics:FlushIntervalSeconds` | 2 |
| `Analytics:EventRetentionDays` | 90 |
| `Analytics:HeatRetentionDays` | 180 |
| `RateLimits:TelemetryPerMinute` | 6 |

## The seam in shared code

`CR.Game.Model/Analytics`: `IGameplayAnalytics`, `GameplayEvent`, `GameplayEventKinds`. Four shared services take it as an optional last constructor parameter (`IGameplayAnalytics? analytics = null`): `CaptureAttemptService`, `BattleEncounterDomainService`, `QuestDomainService`, `TrainerLocationService`. The server registers the recorder. The offline client registers nothing, so the parameter is null there and nothing is recorded. `AnalyticsOutcomeProjector` (order 900, registered on the server only) maps progress outcomes to events.

To record something new: if it is already a `ProgressOutcomeKind`, add a mapping in the projector. Otherwise add a kind to `GameplayEventKinds` and one `_analytics?.Track(...)` after the authority's decision is committed.

## Routes

| Route | Policy | Notes |
|---|---|---|
| `POST /api/v1/telemetry/client` | any authenticated, rate limit `cr-telemetry` (6 per minute per account) | body `{ clientVersion, platform, trainerId?, events: [ { kind: "stuck" \| "error", areaKey?, x?, z?, code?, detail?, occurredAtUtc? } ] }`; at most 50 events (400 above); unknown kinds dropped; strings clamped; body at most 64 KB (413 above); answers `202 { accepted }` |
| `GET /api/v1/admin/analytics/summary?days=7` | RequireAdmin | quests (accepted, completed), captures (attempts, captured, rate), spawners (encounters, species mix), battles, errors, active trainers; days 1 to 90 |
| `GET /api/v1/admin/analytics/heat?kind=travel\|stuck\|faint&days=7` | RequireAdmin | `{ kind, binSize: 8, days, bins: [ { x, z, count } ] }`, summed over days and area keys |

Telemetry identity is the token's account. A `trainerId` in the body is accepted and ignored: client rows store no trainer id. Positions outside ±100,000 are dropped, a stuck bin's area key must match `[A-Za-z0-9_-]{1,64}` (otherwise it is stored without one), and emails, bearer tokens and JWTs in `code` or `detail` are replaced with `[redacted]` before storing. The route records what a client saw and never changes game state. It needs no Idempotency-Key.

The admin reads are bounded: at most 100 error groups and the 20,000 busiest heat cells.

## Unity client

Online only (a live online session, not just the remembered mode), behind **System → Privacy → Share gameplay data** (default on; off captures and sends nothing).

| Piece | Role |
|---|---|
| `StuckDetector` (pure) | movement input held at 0.5 or more for 4 s with under 0.75 m of movement reports one stuck spot; 30 s cooldown per 8 m bin |
| `StuckFeeder` | feeds the detector from the `Player/Move` action and the player's position; feeds zero input during menus, battles, dialogue, cutscenes, scripted moves and streaming holds |
| Error capture | `LogType.Exception` (code = exception type, detail = first line + first stack frame) and server refusals from `SimpleWebClient` (5xx, 400, 403, 409, 422; code = server error code, detail = route with ids replaced) |
| `ClientErrorFilter`, `TelemetryText` | dedupe by code + first line, 20 distinct per session; urls, emails, tokens, GUIDs and the user folder in file paths are scrubbed; 300 characters |
| `ClientTelemetry` | queue of 200, a batch of at most 50 every 60 s or at 20 queued, never more often than every 10 s, best-effort send on pause and quit; a failed batch is dropped, never retried |

Platform strings: `editor`, `linux-deck`, `linux`, `windows`, `mac`.

## Studio

**System → Analytics** (admin). Range 1, 7 or 30 days. Overview: cards and sortable tables for quests (accepted, completed, completion %, open), capture rate by creature, encounters by spawner with the species mix, and errors. Heat map: the continent image (1956×1476 px, 1 px = 1 m, world z = 1476 − pixel y) with a canvas overlay; layers travel, stuck, faint; log colour scale; the bin under the cursor shows its world range and count.

## Limits (v1)

- Numbers start when this is deployed. Nothing is backfilled from existing quest or battle tables.
- The summary window is a rolling N × 24 hours; the heat window is N UTC calendar days including today.
- The travel layer counts position reports (about one per 10 s or per 0.5 m moved), so it mixes time spent and distance covered.
- Interiors and dungeons report positions in their own scene space; the continent overlay does not separate them yet.
- No per-objective timing, sessions, cohorts, alerts or export.
