# Playthrough Bot

> Status: built 2026-12-13/14 on cr-api-unity `feature/playthrough-bot`; merged to main 2026-12-23 (PR #204), shipped in tag v0.2.33. Editor only, offline play only. Dev tool: `#if UNITY_EDITOR || DEVELOPMENT_BUILD`, never in a release player. Design and plan: `CR/docs/specs/2026-12-13-playthrough-bot-design.md`, `…-plan.md`.

A bot that plays the game the way a player does and says which quests it could not finish and why. It needs no script per quest: it reads the quest data the authority holds, finds each objective's target in the world, goes there and does the player's action. The opening (new trainer to the farm) is still the scripted smoke described in [Story Opening](?page=unity/38-story-opening); the bot takes over once Runaway Cargo is accepted.

The bot sends intents only, like the client: it never grants, heals by a direct write, or reports an outcome. Where it has to leave the player's path it says so with a `WARN non-player path` line and the quest is counted as completed with a bypass, not completed.

## Running it

1. Edit mode: `unity cmd --project-path <cr-api-unity> cr_bot_index_build`, then `cr_bot_index_status` until it says `done`. Needed once, and again after any cell or interior scene changes (the bot refuses to start on a missing or stale index).
2. Open `Assets/CR/Scenes/Core.unity`, enter Play, then `cr_story_smoke_start --args <mode>`:

| Mode | What it plays |
|---|---|
| `bot` | New offline trainer, the opening, then the main story. Stops at the first main-line quest it cannot finish. |
| `bot:all` | The same, then every side quest it can reach. Carries on past a stuck main-line quest so one run lists everything. |
| `bot:resume`, `bot:resume:all` | The loop on the trainer that is playing now (open world, not inside an interior). |
| `…:budget=<minutes>` | Stop cleanly when the time is spent (default 120). The trainer is kept, so `bot:resume` continues. |

Do not start Play straight after an EditMode test run: open Core first and check it is the active scene.

## What it writes

- `Temp/i2/playthrough_bot.txt` — one line per step (also in `Temp/i2/story_smoke.txt`). The last line is `run ended: done | failed | budget`.
- `Temp/i2/playthrough_bot.json` — one row per quest: `key`, `line`, `step`, `result` (`Completed`, `CompletedWithBypass`, `Stuck`, `NotReached`), the objective it stopped on, the reason, seconds, warnings; plus totals. Rewritten after every quest result, so a stopped run still leaves a report.

A run ends `failed` when any main-line quest is `Stuck` or `CompletedWithBypass`.

## How it works

**Target index** (`BotIndexBuilder`, `cr_bot_index_build`). No runtime catalog maps a content key to a place, so the builder opens each of the 46 cell scenes and 35 interior scenes additively (edit mode, never saves, refuses when a scene is dirty) and records every keyed object: NPCs, healers, location triggers, readables, pickups, spawners with their creature keys and gating quest, doors, one-shot events and what they switch on, gauntlet hosts. It writes `Library/CR/bot-target-index.json` (not committed). About 1,200 targets in under half a minute.

**Planner** (`BotPlanner`, pure). Each turn it picks one goal: claim a quest awaiting turn-in; else the first open objective of the lowest main-line quest (`line-act-1` … `line-act-5`, with the three `line-act-3-*` branches after `line-act-3`); else accept an offered quest; in `all` mode the same for side quests; else wait (auto-granted quests arrive after a delay) or finish.

**Executors** (partial files of `StorySmokeRunner`).

| Objective | What the bot does |
|---|---|
| TalkToNpc, accept, claim | Goes to the NPC, presses Interact (`NpcInteractionBehaviour.PressInteract`, the same path as the input), and follows the dialogue document to the node that carries `quest.recordTalk`, `quest.accept:<key>` or `quest.claim` (`BotDialogueRoute`). When the conversation opened somewhere else than the document's start it re-routes from the options on screen. With no route it tries each option once. |
| ReadReadable | `LoreReadable` read. |
| VisitLocation | Walks into the trigger; if it arrived inside, walks out first. |
| Defeat / capture creature | Picks the quest's own zone, else the nearest open zone whose pool has the creature; walks into a roaming creature or waits for the ambush; wins, or weakens and throws shards. |
| Trainers | Interact, then the route to `battle.start`; a gauntlet through its host. A FightTrainer loss counts. |
| CollectItem, UsedItem, ActivateKeyItem, WalkSteps | Walks onto a pickup that gives the item (from the pickup definitions); uses the item from the bag; walks. |

**Travel.** It relocates near the target (`IOpenWorldRelocator`, which warms the cell) and walks the last metres so triggers fire. Interiors are entered and left through their `WorldDoor`. A target that is switched off until a story event plays is reached through that event's trigger.

**Upkeep between goals.** Joins a battle that is already running, answers blocking dialogs, drives a conversation something else opened, heals with potions under half health and buys potions and shards from a merchant in reach. Two real losses on one goal: up to 6 training battles at the nearest open zone, one more try, then stuck with the levels.

**World gates** (`BotWorldGates`). Story steps that are not quest objectives: after Runaway Cargo is claimed the bot sleeps in the barn and takes the ride to Mirandale. Add a line there when a run finds the next one.

**Checks before it spends time.** At the start the bot reads the world locations the offline authority holds and warns how many VisitLocation targets are not among them; such an objective is marked stuck without walking there. A trainer the authority answers `NotFound` for is stuck without a second try. An opponent 6 or more levels above the team is stuck at once as `under-levelled` (a level gap, not a broken quest).

## First findings (run of 2026-12-14, `bot:all`, 60 minutes)

8 quests completed (Act 1 whole, plus Henhouse Snakelet and Lost Packs), 12 stuck, the rest not reached in the time. The run is `failed`: the main story stops at the first objective of Act 2.

| Finding | What the bot saw | Size | Fix |
|---|---|---|---|
| World locations missing offline | The Lockdown, "Ride in through Mirandale's south gate": the trigger fires and the visit is sent, the authority answers unknown location. The floor holds 10 world locations. | 102 VisitLocation targets, 21 on the main story | Push the World Location Catalog (157 keys) and re-export the floor seed: `cr-world-locations` skill, steps 3 to 6. The last export was 2026-10-09, before the world fill. |
| Trainer NPCs missing offline | Boundary Feud, Dobbin's Challenge, Goat Path Dues, Eleven Silver at the Teeth: the dialogue reaches `battle.start`, the authority answers `NotFound`. | About 114 of 133 trainer keys that quests name (24 on the main story); count from the local data, not confirmed against the server | `cr_npc_registry_export_seed`, rebake the floor. Same date problem. |
| Side quests far above the team | Crabby Bounty (opponent level 11), Keeper's Lamp (24), Note in the Stone (30) at team level 5. | Expected: the bot plays side quests in key order, not by region. | None for the game. The bot now stops at once on such a gap. |
| To look at | Hound Tor Ember Cat: Dunna Keel's conversation never offers the quest while Who Keeps the Bone is the one she is talking about (accepted by bypass); then a capture that did not count. Boundary Feud lets the beadle be reported to before both farmers are beaten (objective order). | 2 quests | Not investigated yet. |

Online play was not run. Whether the production server holds the missing rows was not checked.

**Fixed 2026-12-23:** the catalog was pushed to Production (157 locations), and both seeds were re-exported from it: M15040, and the NPC registry as M16102 with 446 NPCs. The floor was then rebaked with `cr_bake_floor_from_server` (cr-api PR #113, cr-api-unity PR #207).

## Second run (2026-12-23, `bot:all`, after the seed fix, 84 minutes)

23 completed, 1 completed with a bypass (The Gate That Goes Under), 31 stuck, 141 not reached. The Lockdown now completes, so the Act 2 location block is gone. The run is `failed`: the main story stops at The First Duel (`quest-shard-for-hellcat`).

| Finding | What the bot saw | Size | Fix |
|---|---|---|---|
| Trainer teams keyed by the wrong NPC | The authority refuses the duel with `OpponentTeamEmpty`. It builds a team only from `<npc key>-team` (`BattleEncounterDomainService`). The world NPC is `npc-izzandra-mirandale`, but its team was pushed as `trainer-izzandra-lesson-team`. The corridor pairs each NPC with a trainer key that nothing reads at runtime. | All 65 corridor trainer NPCs. 10 stuck quests, including the main story (Izzandra) and side quests: Boundary Feud, Dobbin's Challenge, Goat Path Dues, Eleven Silver, Diver Ivo, The Wreck Fire, Tor Rustlers, Signal Lamps, Dry Cache, Mauricio's Deed, Sealer's Shift, Tahrok Gate Picket. Online too: R-WRN1W7 shows `npc-hester-gale has 0 creatures`. | Needs a decision. Either push each trainer's team under its NPC key, or have the authority resolve the NPC's trainer key. |
| Talk objectives that did not count | Report to Helena, the beadle and Mauricio come after a duel that never happened, so they follow from the row above. The Bait Thief ("Show Grit the thief") and Candles Left on the Plateau ("Hear Ulla out") are separate. | 5 quests | Look at the last two. |
| Readable not placed | The Guest Book: `readable-29-guest-book` and `-margin` are in no scene. | 1 quest | Place the readables. |
| Sealer's Shift | Pressing Interact on Joss Tarrow opened no conversation. | 1 quest | Not investigated. |
| Bot limits, not game defects | 12 side quests well above the team (levels 11–35 against 5–6). Three capture or defeat objectives (Henhouse Snakelet, Pest Bounty, Sour Well) fought another species, because the wanted one was not standing; the species are still in the pools. | 15 | Bot: wait for or seek the wanted species; play side quests by region. |

## Limits

- Offline, Editor only. Not run in a development build or on the Steam Deck.
- It relocates between targets, so it does not test that the road is walkable or that a pass is open; the act plans (`cr_story_smoke_start --args act2…`) read those.
- Option matching is by English option text.
- The credits ride at the very end is not waited for yet.
