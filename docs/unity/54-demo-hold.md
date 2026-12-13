# Demo Hold (game client)

> Status: built 2026-12-12 on `feature/demo-hold` in cr-api-unity (with cr-api and cr-admin-web); not merged or deployed yet. The Play check is pending. Server side and rollout: [Demo Hold and Account Tags](?page=backend/34-demo-hold-and-account-tags).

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
| `last_game_access` | The last access answer as JSON |

Both version-check readers feed the global switch through `SetServerHoldEnabled(demo_hold_enabled)`: `GameSessionManager` (boot) and `ConnectivityProbe`. When the version check says the hold is off, the device remembers full access and the state becomes full. An older server sends no field, which reads as off.

`RefreshAsync` runs:

- At boot, after session init (not awaited, so a slow server does not hold the boot).
- Whenever a trainer session becomes ready (`GameAccessSessionRefresher`, on `IQuestService.OnSessionReady`).
- Once after an auto-grant sweep that met a `demo-hold` refusal.

It does nothing when the server said the hold is off. With no signed-in token it remembers "not full" and stops. Otherwise it stores the answer, remembers whether it is full, and raises `Changed` when the state actually changed.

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
- **Return point:** about once a second, while the player stands in an allowed region, the guard remembers the pose (`RegionHoldCore`). The point is cleared when the trainer changes.
- **Turning back:** when `RegionTracker` reports a region outside the list, or the access answer arrives while the player already stands outside, the guard moves him back through `IOpenWorldRelocator` (never a transform write). It uses the remembered point; with none, it uses the wagon stop named by the answer's `returnLocation`. It then shows the toast `ui.demo.border`: "The road beyond opens in the full game."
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
5. The card (`Assets/CR/UI/Demo/`, own UIDocument at scene root): `ui.demo.ending.title` "Thanks for playing", `ui.demo.ending.body` "Mirandale opens with the full game. Your progress is saved.", and one focused button `ui.demo.ending.continue` "Keep exploring".
6. Returns the camera to the player and releases input and notices. The player is at the farm, free to roam.

Nothing is granted or reported. The flag is device-side, so a second device shows the ending again.

## Quiet quest refusals

`QuestRefusal.IsDemoHold` matches the online code `demo-hold` and the offline `QuestDemoHoldException` (by type name). Dialogue accept and claim handlers and `QuestAutoGranter` treat it as quiet: a debug log, no error, no retry. After a sweep that met one, the auto-granter asks for the access answer once. When shown to the player, the code maps to `ui.error.demo-hold`, "That opens in the full game." (`ErrorText`).

## Tests

EditMode fixtures added or extended:

- `Assets/CR/Core/Data/Logic/Tests/`: `GameAccessStateTests`, `OfflineOfferRuleTests`, `ServerErrorCodeTests`
- `Assets/CR/Game/OpenWorld/Logic/Tests/RegionHoldCoreTests`
- `Assets/CR/Game/Story/Logic/Tests/BarnSleepRuleTests`
- `Assets/CR/UI/Logic/Tests/MainMenuOfflineRuleTests`
- `Assets/CR/Tests/Editor/`: `GameAccessServiceTests`, `GameAccessClientUnityHttpTests`, `GameAccessBindingsTests`, `GameSettingsShipCheckTests`, `VersionCheckClientUnityHttpTests`, `RegionHoldGuardTests`, `WagonRideGateTests`, `WagonTravelServiceTests`, `BarnSleepRideTests`, `DemoEndingTests`, `DemoEndingCardTests`, `QuestRefusalTests`, `QuestAutoGranterTests`

## Deferred to later pieces

- An authored stop on the road south of the farm (the road pass is baked by the corridor builder; the region guard covers it for now).
- Booth sign-up (QR) and session reset, as a mode of the same build.
- Convention rewards (`event:<key>` tags).
- A trimmed Steam demo build.
- Tuning the demo ending's staging.
