# Account Mode &amp; Startup

The game boots with an account already in hand and presents a **mode-first** main menu:
**Continue · Play Online · Play Offline**. Online and offline are two non-crossing worlds — there is
**no reconciliation**: an offline character can never play online, and an online character never plays
offline. The choice is per play session.

## Core model

- **One device-bound account identity.** Derived from the device id already in use
  (`DeviceIdHolder.DeviceId` → `GameInstallationId`). The same id anchors both worlds.
- **Offline world** — local SQLite (player-data / offline DBs). Offline characters. Zero network.
  The account is a silent local anonymous account.
- **Online world** — server-authoritative. The account is a silent **guest** account on the server,
  fetched/created by device id. Local **OnlineCache** DBs cache downloaded content.
- Routing leans on the existing `IsPlayingOnline` flag (read fresh per repository access) and the
  `IsOnlineTrainer` per-character tag. Player data never crosses between worlds.

## Boot: account is always present

`GameSessionManager.Start()` runs the version check, then `IGameSessionService.InitializeAsync()`, then —
if no account was loaded from a persisted session — calls `AccountBootstrapper.EnsureLocalAccountAsync()`.
This guarantees `CurrentAccountId` is never null from frame one, fixing the long-standing "no account at
startup" failure. `EnsureLocalAccountAsync` is **mode-neutral**: it resolves the stored/anonymous local
account and sets the session, but does **not** touch `IsPlayingOnline` — the mode is chosen later at the menu.
If a session already exists, its account (and last mode) is left untouched so Continue can resume.

The menu is held behind the loading screen until `BootSequence.Ready`: `MainMenuController` waits on it before `NavigateToScreen("MainMenu")`. Online entry (Play Online, Link Email) runs behind the same screen as an `OnlineEntry` session. See [Loading Screens](?page=unity/48-loading-screens).

## Menu (`MainMenuController`)

The live menu is `Assets/MainMenuController.cs` — the existing, scene-wired `IUIScreen` named `"MainMenu"`
(already present in the boot scene with a UIDocument + PanelSettings). It renders
`Assets/CR/UI/Resources/MainMenu.uxml` (styled by `Assets/main-menu.uss`), whose buttons are named
`continue`, `play-online`, `play-offline` (plus `btnOptions` / `btnQuit`) and a `status-message` label.
Buttons are queried and wired in `Start()` (after the UIDocument has built its visual tree and Zenject has
injected) — not `OnEnable`, which is racy against the UIDocument lifecycle.

Because `MainMenuController` is a registered screen, `IUIManager.NavigateToScreen("CharacterSelect")` hides
every registered screen (including the menu) and shows the target — so the menu no longer overlays character
select; no manual hide is needed. (A separate `StartMenuController` prototype was removed in favor of reusing
`MainMenuController`.)

Demo hold (built 2026-12-12, not merged): Play Offline, and Continue into an offline last mode, show only when the device remembers full access from the server (always in the Editor and development builds). See [Demo Hold (game client)](?page=unity/54-demo-hold#when-offline-play-is-offered).

### Title screen look

The menu is laid out like the hero of [crystallinerift.com](https://www.crystallinerift.com/): a "Counterspell
Games presents" line (`menu-studio`, `loc-skip` — brand text is never translated), the **Crystalline Rift**
lockup (`title-lockup`, `Assets/CR/UI/Title/Art/title_lockup.png`, rendered from the site's own typography:
Josefin Sans + Nanum Brush Script with the ember gradient), then the actions as cream pills that turn ember
when focused or pressed; the bottom-left corner holds Link Email (or the account id once linked — never the address, see
[Link Email](#link-email)) and the bottom-right the build stamp. Every colour is a `--cr-brand-*` token (see [UI theme](33-ui-theme.md)); the layout
carries no inline styles (`MainMenuTitleStyleTests`). `btnOptions` is kept for its localization key but hidden —
nothing wires it yet.

Under every PreGame screen sits the **painted backdrop**: `TitleBackdropController`
(`Assets/CR/UI/Title/TitleBackdropController.cs`), created by `MainMenuController.Awake` as a child UIDocument on
the same PanelSettings with sorting order **-10** (MainMenu 0, LinkAccount 10, CharacterSelect 20). It registers
with `IUICoordinator` and follows the `UIContext`: shown in PreGame, hidden the moment the player enters the
world, shown again on "Quit to Main Menu". It renders `Assets/CR/UI/Resources/TitleBackdrop.uxml` — the site's
fourteen parallax layers (`Assets/CR/UI/Title/Art/title_*.png`, 2880×1620 from the 5760×3240 KickstarterWeb
sources) listed back to front in `CR.UI.Logic.TitleBackdropLayers` with the site's depths and idle loops:

| Piece | Where | What |
|---|---|---|
| `TitleBackdropLayers` | `Assets/CR/UI/Logic/` | The 14 layers: element/texture name, depth (0 sky … 3.3 soulstone), idle loop + delay |
| `ParallaxDrift` | `Assets/CR/UI/Logic/` | Pointer → per-layer pixel offset (away from the pointer, × depth, half vertically; 16 px at depth 1), frame-rate-independent lerp |
| `ParallaxFloat` | `Assets/CR/UI/Logic/` | The site's `drift` (40 s, ±1.2 % x), `bob` (8 s, ±1 % y) and `pulse` (7 s, opacity .94→1, scale 1.08→1.092) loops; art is drawn at scale 1.08 so the drift never shows an edge |
| `ParallaxIdleSway` | `Assets/CR/UI/Logic/` | Where the "pointer" wanders after 2.5 s without mouse or stick input (a Deck has no cursor) |
| `TitleBackdropController` | `Assets/CR/UI/Title/` | Reads `Gamepad.current` sticks, then `Mouse.current`, then the sway; writes `translate`/`scale`/`opacity` per layer each frame |

Presentation only: nothing in the backdrop or the menu styling reads or writes game state. The world still
loads behind it as before (`AreaLoader` "menu backdrop" path) so streaming is warm when the player enters.
Tests: `ParallaxDriftTests`, `ParallaxFloatTests`, `TitleBackdropLayersTests` (pure), `TitleBackdropLayoutTests`
and `MainMenuTitleStyleTests` (real laid-out panel: every layer resolves its texture, fills the panel, stack order,
nothing picks the pointer; lockup above centred pills).

| Button | Behavior |
|---|---|
| **Play Offline** | `AccountBootstrapper.PlayOfflineAsync()` (sets `IsPlayingOnline=false`, resolves local account) → navigate to character select. No network. |
| **Play Online** | Probe the server first (`IConnectivityProbe`). Reachable → `PlayOnlineAsync()` (silent guest: token ladder, then the session adopts the **server's** account id — see "Online session identity") → character select. Unreachable → stay on menu, show "Online unavailable — check your connection." Never enters online. |
| **Continue** | Reads the last chosen mode from the dedicated `LastPlayMode` key (written only on an explicit menu choice — distinct from the `IsPlayingOnline` routing flag) and runs the same path as that mode's button, dropping the player at that mode's **character selection** (not straight into the world). Online resumption is probe-gated identically. Shown only once a mode has been chosen at least once. |

## Character select (`CharacterSelectController`)

Rebuilt 2026-10-25 after the Stitch "Character Select Menu" (project `6481024048933492445`, light variant —
its sky/slate palette is CrTheme's paper palette). `Assets/CR/UI/Resources/CharacterSelect.uxml` + `.uss`:

- **Top bar**: brand eyebrow, "Character Select", and an Online/Offline pill (`IsPlayingOnline`).
- **Headline**: "Save slots / Choose your hero" and a capacity pill — "2 of 3 characters" with a dot per slot
  when the online cap is known, else a plain count (`CharacterSelectLayout`, pure and tested).
- **Card row** (`FocusScrollView`, horizontal, so the focused card stays in view): one `.cs-card` Button per
  trainer — a dark art panel with the trainer's monogram (no per-trainer portraits are baked yet), the lead
  creature's badge ("Cindris Lv.5", from `ICreatureInventoryService.GetTeamAsync` + the species name), and a
  plate with the name, "Seeker · Level N" (`ITrainerProgressReader`) and a SELECTED / READY pill. The selected
  card also shows an **A** keycap. Then ONE "Create character" card (`btn-create-new`) for the next free slot;
  it stays visible but disabled, with the reason, when the cap is reached.
- **Bottom bar**: "Ready to play as {name}", **Delete** (ghost; opens the destructive `ChoiceDialog`) and
  **Play** (primary, A keycap), and an A / B legend.

Interaction: focus or hover on a card selects it (the bottom bar acts on the selected card); A or a click on a
card plays it; **B / Escape returns to the title** (`NavigationCancelEvent` on the root, ignored while a select
or delete is in flight); `UiFocusRecovery` re-anchors on the selected card after a background click. Level and
badge are fetched after the cards are on screen and never block the list; any failure leaves the card as built.

## Online session identity

An online session is keyed by the account the **server** named on the token it issued — never by an account
read out of the device's local auth database. `PlayOnlineAsync()` walks the token ladder
(`IGameAuthRepository.TryGetAccessToken()`: live token → refresh → register this installation anonymously and
authenticate; `GameAuthRepository.PersistAccountTokenLocally` writes the server's account id into
`GameConfigurationKeys.AccountIdKey` on every successful auth), then `OnlineSessionIdentity.Resolve(authenticated,
storedServerAccountId)` (`CR.Core.Data.Logic`, pure) hands that id to `IGameSessionService.SetAccountAsync`. No
token, or a token naming no account → `InvalidOperationException`; the menu shows "Something went wrong" and nothing
starts under a stand-in account.

Before 2026-10-01 `PlayOnlineAsync` reused the offline helper (`EnsureAnonymousAccountAsync`: first no-email row of
`GetAccountsPaginatedAsync`, which routes to the **offline** DB always), so the online session ran under the local
anonymous account (`34dd0b10…`) while the token, every server row and every online-cache row carried the server
account (`bc51456e…`). Every account-scoped online-cache read (`GetTrainersInAccountPaginated`, `GetInventories`,
creature/item entry lists) missed, each remote read re-inserted the rows, and the trainer list came back empty after
a reload. Offline is untouched: `PlayOfflineAsync`/`EnsureLocalAccountAsync` still resolve the local anonymous account
and never reach for a token — online and offline trainers stay separate worlds. Pinned by
`AccountBootstrapperOnlineIdentityTests` (Assets/CR/Tests/Editor) and `OnlineSessionIdentityTests`.

`CharacterSelectController.SelectAsync` passes `IsPlayingOnline` to `SetTrainerAsync` (it used to hard-code `false`,
so an online session persisted `IsOnlineTrainer = false`, `GameInitializer` logged `online=False` and
`WorldContext.IsOnlineTrainer` / `SessionStateBridge` told every consumer the trainer was local).

## Entry login: nothing logs in at boot

Boot never mints a session. Before the player chooses, the token ladder may use a live token or spend
a refresh token, but never runs the anonymous bootstrap; a rejected token before entry returns no token
without latching anything. Boot content sync that cannot authenticate is skipped (floor/local content
is used).

The **entry login** is the deliberate press of **Play Online**, **Continue** (online) or **Link Email**:
it clears any signed-out latch and performs a fresh device login (`/auth/game`), even if a cached token
looks valid. That login signs out whichever other device was playing the account (see
[Auth and Accounts — Devices and one login](?page=backend/06-auth-and-accounts)). After a successful
entry login, `AccountBootstrapper` runs one shared post-entry step: if boot content sync could not
authenticate, content sync re-runs once (status "Syncing content…").

After the entry login the bootstrap rung of `AuthTokenLadder` is closed: a refresh the server rejects
(`400`/`401`) latches "signed out" instead of silently creating a new session. Unreachable server,
`429` and `5xx` are not rejections. Refresh is single-flight (`SingleFlight`), so two failing requests
cannot sign the player's own device out.

## Link Email

A **Link Email** button in the main menu's bottom-left corner (`menu-account`), shown under the same
connectivity rule as Play Online (server unreachable: it explains and does nothing), performs the entry
login and only then opens the `LinkAccount` screen. Once the server has said the account is linked, the
corner shows a "Linked account" caption and the **account id** instead of the button — never the address:
the title screen is what streamers broadcast, and a visible email invites spam. `LinkAccountController`
caches only the fact in the `account_linked` game-data key (`GameConfigurationKeys.AccountLinked`, "1"/"0",
written only on a settled "linked" or "not linked" answer — `LinkedAccountMemo`), and `MainMenuController.Show`
re-reads it with the server-named `account_id` through the pure `MainMenuAccountLine` (`CR.UI.Logic`).
A cache of the server's answer, never the authority: the Link Email screen rewrites it on every `/me`. The screens (`LinkAccount`, `SignedOutDialog`) live in the boot scene
`Assets/CR/Scenes/Core.unity`. The state logic is
the pure `LinkAccountFlow` (`CR.Core.Data.Logic`, with `LinkAccountState` / `LinkAccountView`); the
controller only binds it to UI Toolkit (`CrTheme` tokens, no inline styles).

| State | Shows |
|---|---|
| Enter address | Email field, "Send code" → `POST /account/email/code` |
| Enter code | 6-digit field, "Verify" → `POST /account/email/verify`, "Resend" (disabled until `resendAfterSeconds`, or the `Retry-After` of a `429`, has elapsed), "Use a different address" |
| Linked | The address the server reports (`GET /account/me`), no form |
| Unavailable | "Email linking is unavailable right now." |

Both calls send an `Idempotency-Key`. Opening the screen performs the entry login first. Messages
come from the server's answer:

| Answer | Player sees |
|---|---|
| `attached` / `noop` | "Email linked." Linked state with the server-reported address |
| `switched` | "Signed in. Your characters are here." The client discards its tokens, logs in again with its device id (now the email account), stores the new account id and clears `PlayerStateCache`; character select shows that account's characters |
| `400` (address) | "That doesn't look like an email address." |
| `400` (code) | "That code didn't work. Check it or request a new one." |
| `409` (send code) | "This account can't be linked here." The screen reloads the account (`GET /account/me`) |
| `409` (verify) | "This account can't be linked right now." |
| `429` | "Please wait a moment before trying again." |
| `503` | "Email linking is unavailable right now." |

If the verify answer is lost on the network the screen performs the entry login again and re-reads
the account, so a completed switch is picked up. The displayed address is never client state.

On Steam Deck text entry uses the Steam on-screen keyboard (playtest-verified, not automated).

## Signed out by another device

When a request is answered `401` with
`WWW-Authenticate: Bearer error="invalid_token", error_description="session_superseded"`,
`SimpleWebClient` recognises the marker (`SupersededResponse`), does not retry and does not walk the
token ladder. The signed-out gate (`OnlineSessionGate`) is latched by `SimpleWebClient` and
`GameAuthRepository`; `OnlineSessionGate` raises `SignedOut`, and `SessionSupersededHandler` reacts to
it: it clears `PlayerStateCache` and shows the notice. The notice reads:

> You were signed out because this account started playing on another device.

- At the main menu or character select (no current trainer, or the UI context is PreGame) it shows on
  the menu's status line.
- In the world it is the blocking `SignedOutDialog` (`SignedOutDialogController`) whose only button is
  **Quit Game** — the game has no return-to-title path today.

The device takes the session back only when the player presses Play Online, Continue or Link Email
again, which signs the other device out in turn.

## Connectivity probe

`IConnectivityProbe.IsServerReachableAsync()` is a lightweight, timeboxed reachability check. The default
`ConnectivityProbe` reuses the existing version-check endpoint — `IVersionCheckRepository.CheckAsync`
already returns `null` when the server is unreachable, so a non-null response means reachable. The probe
never throws (failure is reported as "not reachable") and is injected, so it is mockable in tests. It gates
**Play Online** and **Continue-into-online**, closing the prior gap where online was entered optimistically
via a manual flag with no probe.

## Character ↔ mode locking

Characters created offline live in the offline SQLite DB with `IsOnlineTrainer = false`; characters created
online live on the server with `IsOnlineTrainer = true`. Each character-select screen lists only the current
mode's set — enforced naturally by which repository/DB is queried under `IsPlayingOnline`. No extra cross-mode
guard is needed; an offline character is structurally never offered in online mode, and vice versa.

## Deleting a character and online slots

Character Select (`CharacterSelectController`) puts a **Delete** button on every character card and, online, shows
a slots label above the list.

**Delete flow.**

1. Delete disables the card's buttons and opens a `ChoiceDialog` titled "Delete {name}?" with one Delete option
   ("Their creatures, items and progress are gone for good.") and Cancel. Initial focus is on **Cancel**
   (`ChoiceDialog.ShowAsync(..., focusCancel: true)`), so a stray Enter or A press never deletes.
2. Confirm calls `ITrainerDeletionService.DeleteOwnedTrainerAsync(trainerId)`. The client names the character;
   the authority decides (account comes from the session, never from the UI).
3. `TrainerDeletionOnlineOfflineService` routes it:
   - **Online:** `ITrainerRepository.DeleteTrainer` = one HTTP `DELETE /trainer/{id}`. `TrainerOnlineRepository`
     evicts the `TrainerList` and `Trainer` cache entries **even when the server answers 404** (stale local
     copy), then rethrows. `TrainerDeletionServerErrors` maps 404 to `NotFound` and 409 to `Blocked` (code from
     the response, fallback `trainer-delete-refused`); anything else rethrows.
   - **Offline:** cr-api's own `ITrainerDomainService.DeleteOwnedTrainerAsync` over local SQLite. Same rules, no cap
     (`TrainerDomainOptions.Offline`, no deletion guards bound in `LocalDevGameInstaller`).
4. If the deleted character is the session's current trainer (and the outcome is not `Blocked`), the session is
   cleared (`IGameSessionService.ClearTrainerAsync`).
5. `TrainerDeleteUiRule.For(kind)`: `Deleted` and `NotFound` both mean "gone", so the list reloads and focus lands on
   the first card (or Create New). `Blocked` shows the reason in the status label (`cs-status--error`):
   `ErrorText.TryGetServer(code)` first (`trainer-has-open-listings`, `trainer-limit-reached` are keyed in
   `ErrorText`), else the server message. Thrown errors show `PlayerErrorText.For(ex)`.

:::note Online router stays out of the transaction members
`TrainerOnlineRepository` throws `NotSupportedException` for `CountPlayerTrainersInAccountAsync`,
`LockAccountForTrainerCreateAsync` and `DeleteTrainerInTransactionAsync`, by design: the cap and the delete run on
the server, and online there is one HTTP call. `TrainerOnlineOfflineRepository` forwards them to the online or
offline repository by `IsPlayingOnline`, so reaching the online ones is a wiring bug. Only offline
`TrainerDomainService` touches them.
:::

**Slots label.** `ITrainerSlotsService.GetSlotsAsync()` (`TrainerSlotsOnlineOfflineService`): offline returns `null`
(label hidden, no cap); online `GET /trainer/slots` returns `{ used, max }` (`max` null = unlimited). Any failure is a
warning and `null`, and Character Select falls back to the listed count with no max. That is **fail-open**: the
client only decorates, the server still refuses the 4th create. `TrainerSlotPolicy` holds the pure rules
(`ShowsSlots`, `IsFull`, `CanCreate`; `max` null or `<= 0` is unlimited). The label reads "{used} of {max}
characters", or "... delete one to make room." (`cs-slots--full`) when full, and Create New is disabled while full.

**Dev tools.** Raw `ITrainerRepository.DeleteTrainerAsync` is unchanged and stays for GameDataManager and smoke
tests. It skips the domain rule (ownership, guards, inventories). Player UI must go through
`ITrainerDeletionService`.

## Wiring summary

- `IConnectivityProbe` → `ConnectivityProbe` bound `AsSingle()` in `LocalDevGameInstaller`.
- `AccountBootstrapper` (already bound `AsSingle()`) gains `EnsureLocalAccountAsync()` (boot, mode-neutral)
  and a shared `ResolveOfflineAccountIdAsync()` used by both it and `PlayOfflineAsync()`.
- `GameSessionManager.Initialize(...)` injects `AccountBootstrapper` for the boot ensure.

## Not built (intentional)

- No reconcile / merge / push / pull of player progress between offline and online.
- No login gate — online is a guest account; **Link Email** (emailed code, no password) is the optional
  "secure your account" step, never a boot requirement.
- Two devices playing one account at the same moment: by design a new login signs the other out.
- Listing or removing linked devices in game (ops runbook only), changing a linked address.
- The `ContentUpdateRequired` background content sync remains a separate concern (still a TODO), untouched here.

## Auth `salt` column compatibility

The auth `salt` column is declared TEXT (`AsString`) in the migration while `CR.Auth.Model.REST.Account.Salt`
is a `byte[]`. Real binary salts are stored as BLOB and read back unchanged, but an account row that stored an
empty/text salt (e.g. an anonymous account written with `""`) made Dapper throw
`InvalidCastException: Invalid cast from 'System.String' to 'System.Byte[]'` while deserializing the whole
`Account` — which broke boot account resolution. No live code writes an empty-string salt (anonymous
creation passes `null`, which Dapper binds as `NULL`); the `''` rows are **legacy data** from before
`M0006MakeAccountFieldsNullable`. Two-part fix: (1) `ByteArrayTypeHandler` (registered in `DapperBootstrap`
alongside `GuidTypeHandler`) tolerates a string column value as defense; (2) migration `M0008NormalizeEmptySalt`
sets `salt = NULL WHERE salt = ''` so stored data is corrected. Real binary salts are stored/read as BLOB and
are unaffected.

## Inventory-changed notification (merchant → bag)

A merchant purchase writes the item through the repository inside a transaction and never called the
`IItemInventoryService` events that `InventorySync` listens to, so cached inventory views (the battle bag)
stayed stale. `NpcMerchantService.PurchaseItemFromMerchantAsync` now calls
`IItemInventoryService.NotifyBackpackChanged(accountId, trainerId, inventoryId)` **after commit** (best-effort,
never breaking purchase atomicity), which raises `OnBackpackUpdated`; `InventorySync` already subscribes and
refreshes, so every consumer updates — not just the bag. `BattleBagPanelHandler` keeps a refresh-on-open as
belt-and-suspenders for any other direct-repo writer.

## Deferred / follow-ups

- Retiring the legacy `StartupFlowController` / `LoginView` *as a boot gate* (already disabled in the boot
  scene); keep `LoginView`'s login/create-account UI for a future "secure your account" upgrade.
- `IAuthRepository.GetAnonymousAccountIdAsync` (SQL-level no-email filter returning just the id) to replace the
  `GetAccountsPaginatedAsync(0,100)` scan in `AccountBootstrapper.EnsureAnonymousAccountAsync` (offline path only
  since 2026-10-01) — removes the 100-row fragility and avoids full-`Account` deserialization on the boot path.
- A mid-session re-auth that lands on a different server account (`ReAuthenticateAsync` after a server reset) updates
  `AccountIdKey` but not the running session; the player must return to the menu for the session to follow it.
- EditMode tests for boot-ensure, mode setting, Continue, and probe-fail blocking (probe is mockable).
