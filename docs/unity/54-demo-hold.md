# Demo Hold (game client)

> Status: built 2026-12-12 on `feature/demo-hold` (cr-api-unity #203, with cr-api #112 and cr-admin-web #53); not merged or deployed. Checked in Play in the Editor with the access answer forced to "demo" (offline world, no server): see [Play check](#play-check). Server side and rollout: [Demo Hold and Account Tags](?page=backend/34-demo-hold-and-account-tags).

When the server's demo hold is on, an account without full access plays the opening area and Act 1 only. The server decides who is held and refuses the main story past Act 1. The client only shows the edge: it turns a held player back at the border, leaves far wagon stops off the menu, plays a demo ending instead of the ride to Mirandale, and hides offline play. Nothing here grants, reports or refuses anything on its own.

## The access read and the remembered answer

`IGameAccess` (`Assets/CR/Core/Access/GameAccessService.cs`) holds what the server last said. It is bound by `Container.BindGameAccess()` (`GameAccessBindingsExtensions`). `GameAccessClientUnityHttp` reads `GET /api/v1/account/access` with one quiet attempt; any failure returns null and changes nothing.

`Current` (a `GameAccessState`):

- Full while playing offline (`IsPlayingOnline` false).
- Full once the version check has said the hold is off.
- Otherwise the last answer from the server. Before the first read this session, it is the answer stored on the device, so a failed read does not drop the walls.

Two device keys in the game data store (player data, never the content floor):

| Key | Value |
|---|---|
| `remembers_full_access` | `"True"` / `"False"`: whether the server last said this device's account has full access. Unset means the device never heard from a server. |
| `last_game_access` | The last access answer as JSON, with the account it was given to: `{ "accountId": "...", "answer": { ... } }`. An answer stored for another account (or with no account id) is ignored, so a second player on the same device does not inherit the first one's. |

Both version-check readers feed the global switch through `SetServerHoldEnabled(demo_hold_enabled)`: `GameSessionManager` (boot) and `ConnectivityProbe`. When the version check says the hold is off, the device remembers full access and the state becomes full. An older server sends no field, which reads as off.

`RefreshAsync` runs:

- At boot, after session init (not awaited, so a slow server does not hold the boot).
- Whenever a trainer session becomes ready (`GameAccessSessionRefresher`, on `IQuestService.OnSessionReady`).
- Once after an auto-grant sweep that met a `demo-hold` refusal.

It does nothing when the server said the hold is off. With no signed-in token it remembers "not full" and stops. Otherwise it stores the answer, remembers whether it is full, and raises `Changed` when the state actually changed. `Changed` also fires when only the offline offer changed (the main menu listens for that).

## When offline play is offered

`OfflineOfferRule.IsOffered`:

| Device | Play Offline offered |
|---|---|
| Editor or development build | Always |
| Remembered full access | Yes |
| Remembered held | No |
| Never contacted a server | The build default `offlineWhenNeverContacted` in `GameSettings` |

The shipping default is the constant `GameSettingsShipCheck.ShippingOfflineWhenNeverContacted = false`. The ship check blocks a release build whose `GameSettings` asset has a different value; change the constant (or tick Development Build) to ship otherwise. The plan is to flip it to true for a release that must work with no connection.

Offline play itself is never held: the local quest service has no access service, so offline the full game is open. Offline saves already on the device are left alone and come back when offline play is offered again.

## Main menu

`MainMenuController` follows `MainMenuOfflineRule`:

- **Play Offline** shows only when offline play is offered.
- **Continue** shows when a mode was chosen before, and either the last mode was online or offline play is offered.
- Both are re-checked on every show and whenever `IGameAccess.Changed` fires. If focus was on a button that just hid, it moves to the first visible entry.
- A Play Offline or offline Continue press that lands after the hide does nothing (the menu refreshes instead of starting offline play).

## Region guard

`RegionHoldGuard` (`Assets/CR/Game/OpenWorld/RegionHoldGuard.cs`) is bound in `OpenWorldBindingsExtensions` as a new GameObject, `NonLazy`. It does nothing for full access or while the region tracker is held.

- **What counts as a region:** only real map regions. A key the region mask does not know (tech demo, prologue, unassigned) is ignored, and so are the ring and the sea (the top parent must be discoverable). A region is allowed when it, or one of its parents, is in the allowed list.
- **Return point:** about once a second, while the player stands in an allowed region, the guard adds his pose to a short trail (`RegionHoldCore`: 4 points, at least 3 m apart, so standing still does not wear it down; a step of more than 30 m between samples is a placement such as the wagon, and starts the trail again). The return point is the **oldest** point of the trail, about 20 m short of the edge at a run. A point is only taken when the region mask under the player agrees with the tracker (the tracker lags the player by its debounce, so the last sample before a crossing may already be past the line). After a turn-back the newer points are dropped, so the return point does not creep toward the edge. The trail is cleared when the trainer changes.
- **Turning back:** when `RegionTracker` reports a region outside the list, or the access answer arrives while the player already stands outside, the guard moves him back through `IOpenWorldRelocator` (never a transform write). It uses the remembered point; with none, it uses the wagon stop named by the answer's `returnLocation`. It then shows the toast `ui.demo.border`: "The road beyond opens in the full game." Before moving him the guard waits for any placement already in flight (`IOpenWorldRelocator.IsMoving`), and skips the move if that placement already put him inside. If the remembered point itself turns out to lie outside (the list changed), it is dropped and the return stop is used.
- **Re-check:** the same one-second tick re-checks the tracker's region (`RecheckAsync`). The two events are not enough on their own: a region change raised while a relocation is still in flight is dropped, and a player put back near the edge can be over it again before the tracker has seen him inside, which raises no change at all. Found in Play: without the re-check a player who kept holding forward walked through.
- **Return stop:** sent at most once per episode, so a return stop that itself lies outside the list does not loop. The episode ends when the player stands in an allowed region again. If the key is not a wagon stop, the guard logs a warning once and leaves the player where he is.

## Wagon

`WagonTravelService` passes a region filter (`IsTopLevelAllowed`) to the wagon rules. For a held account:

- Stops whose `region` is outside the allowed top-level regions are left off the menu (also the extra, gated destinations).
- `CanTravel` and `ResolveRide` refuse such a stop with `WagonRideRefusal.NotAllowed`, even for a gated ride.
- A stop with no region is always allowed. With no access bound, everything is allowed.

## Barn sleep for a held player

`BarnSleepInteraction` reads `Held` at call time.

- A held player who has handed in Runaway Cargo still gets the night and the morning. Instead of the ride to Mirandale, the demo ending plays.
- The `barn-morning` flag is not set for a held player, so the barn stays open. When the account later gets full access, the player can sleep and ride as normal.
- Once this trainer has `event.demo-ending`, `BarnSleepRule` closes the barn while held (no second night).

## Demo ending

`DemoEnding` (`Assets/CR/Game/Story/DemoEnding.cs`), bound in `LocalDevGameInstaller` with `DemoEndingCard`:

1. Sets `event.demo-ending` for the trainer first, so quitting midway does not replay it. If the flag is already set, nothing plays.
2. Holds gameplay input and HUD notices.
3. Philroe's line as a bark anchored on the player: `ui.demo.ending.philroe`, "Road's open all the way to Mirandale. She'll keep till you're ready." (6 s, next step after 3 s).
4. A wide story-camera shot of the Mirandale skyline (point 354, 25, 758), held 4 s, when the story camera setting allows it.
5. The card (`Assets/CR/UI/Demo/`, own UIDocument at scene root): `ui.demo.ending.title` "Thanks for playing", `ui.demo.ending.body` "Mirandale opens with the full game. Your progress is saved.", and one focused button `ui.demo.ending.continue` "Keep exploring". The card's GameObject is `DontDestroyOnLoad`, so a scene change under it does not strand the await.
6. Returns the camera to the player and releases input and notices. The player is at the farm, free to roam. `PlayAsync` takes a cancellation token; a cancelled or failed run still releases the input and notice holds.

Nothing is granted or reported. The flag is device-side, so a second device shows the ending again.

## Quiet quest refusals

`QuestRefusal.IsDemoHold` matches the online code `demo-hold` and the offline `QuestDemoHoldException` (by type name). Dialogue accept and claim handlers and `QuestAutoGranter` treat it as quiet: a debug log, no error, no retry. After a sweep that met one, the auto-granter asks for the access answer once. When shown to the player, the code maps to `ui.error.demo-hold`, "That opens in the full game." (`ErrorText`).

## Play check

2026-12-12, in the Editor, offline world, **access forced to "demo" by reflection** on the bound `GameAccessService` (allowed `1a, 1b, 2a, 2b`, return stop `farm`). No local server database was running, so the real `/account/access` read, the 409 on a held quest and the version-check field were not exercised in Play.

| Check | Result |
|---|---|
| Walk over the 2b → 6b line south of the farm, holding forward for 24 s | Turned back every time to the same point about 20 m short; never outside for more than 0.9 s |
| Border message | On screen, bottom-left (panel bounds read back, and a screenshot in PR #203) |
| Wagon at the farm, everything discovered | A held player is offered 0 of the 13 destinations |
| Demo ending | Line, shot, card; the button has focus; "Keep exploring" closes it; a second call does nothing |
| Main menu with offline not offered | Play Online and Quit only |

Notes from the check:

- The story gate on the same road (`Pass_act1-done@farm-road-south`) was switched off by hand, as it is once Act 1 is done. With it still closed, the gate and the guard both push the player back on one spot. He does not get through.
- **Bottom-left toasts were drawing above the screen** (every `ToastKind.Info`: pickups, the world edge, this border). The instantiated toast template is a zero-high box at the top of the panel, and the bottom-left slot's `bottom` offset measured from it. `AchievementToastPresenter.AsLayer` now makes the instance a passive layer over the whole panel (`.achievement-toast-layer` in `AchievementToast.uss`).
- The ending shot looks at a crystal over the farm rather than at Mirandale. Staging belongs to the first-hour polish.
- Region 3 (`3a`, `3c`) touches the allowed area on its east side and is outside the seeded list.


## Tests

EditMode fixtures added or extended:

- `Assets/CR/Core/Data/Logic/Tests/`: `GameAccessStateTests`, `OfflineOfferRuleTests`, `ServerErrorCodeTests`
- `Assets/CR/Game/OpenWorld/Logic/Tests/RegionHoldCoreTests`
- `Assets/CR/Game/Story/Logic/Tests/BarnSleepRuleTests`
- `Assets/CR/UI/Logic/Tests/MainMenuOfflineRuleTests`
- `Assets/CR/Tests/Editor/`: `AchievementToastResourcesTests` (the toast layer), `GameAccessServiceTests`, `GameAccessClientUnityHttpTests`, `GameAccessBindingsTests`, `GameSettingsShipCheckTests`, `VersionCheckClientUnityHttpTests`, `RegionHoldGuardTests`, `WagonRideGateTests`, `WagonTravelServiceTests`, `BarnSleepRideTests`, `DemoEndingTests`, `DemoEndingCardTests`, `QuestRefusalTests`, `QuestAutoGranterTests`

## Deferred to later pieces

- An authored stop on the road south of the farm (the road pass is baked by the corridor builder; the region guard covers it for now).
- Booth sign-up (QR) and session reset, as a mode of the same build.
- Convention rewards (`event:<key>` tags).
- A trimmed Steam demo build.
- Tuning the demo ending's staging.
