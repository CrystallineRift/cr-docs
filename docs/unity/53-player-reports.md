# Player Reports (game client)

> Status: built 2026-12-11 on `feature/player-reports` (cr-api-unity, with cr-api and cr-admin-web); not merged yet. Server side: [Player Reports](?page=backend/33-player-reports). Studio: [Reports](?page=admin-web/12-reports).

The game lets a player send a bug report, an idea or another note to the team. The client only sends the player's text and its own observations (an intent). The server decides whether the report is accepted and answers with a report code.

## Where the player finds it

**System tab → Feedback card**: a "Report a problem or idea" label with a compact **Report** button. The hint reads: "Tell us about a bug or share an idea. A screenshot and this session's game log can be included." If no `IPlayerReportClient` is bound, the button is disabled and a warning is logged.

The form works in an offline world too, as long as the device has a network connection and an account token: the report is about the client, not about game state.

## What happens when the player opens it

`PlayerReportFlow` runs one report:

1. The menu is hidden so it is not in the picture.
2. The frame is captured (`UnityScreenshotSource`): at end of frame, `ScreenCapture.CaptureScreenshotAsTexture()`, downscaled to fit 1280 px wide and 4096 px high (aspect kept, never upscaled, even width and height, see `ScreenshotFit`), encoded as JPEG quality 80. If that is over 525 KB it tries quality 60, and drops the screenshot if it is still too big. A failed capture is logged and the report goes without a screenshot.
3. The form opens with a thumbnail of the screenshot.
4. The client asks the server for the allowance (`GET /api/v1/feedback/reports/allowance`). If the player is at the open-report limit, or reports are paused, the form says so ("You have {open} of {max} reports still open." or "Reports are paused for now. Please try again later.") and Send is disabled. If the server cannot be asked, Send stays on and the send decides.

## The form

`PlayerReportFormView` is a UI Toolkit modal (layout `Resources/UI/PlayerReportForm`, its own GameObject and UIDocument at scene root on the modal panel, destroyed on close). It uses the `CrTheme` tokens and localized text (`PlayerReportText`, keys `ui.report.*`). It works with a controller: A on a text field opens the Steam keyboard (or the built-in overlay). The first B or Escape leaves a text field; the next cancels. Cancel is disabled while sending.

| Control | Notes |
|---|---|
| Kind | Bug, Idea or Other (Idea is sent as `feature`). Default Bug. |
| Summary | 1 to 120 characters, with a counter |
| Description | 1 to 4000 characters, with a counter |
| Include screenshot | Ticked by default, stacked under the thumbnail. The row is hidden when no screenshot was captured. |
| Include game log | Ticked by default |
| What is sent | Follows the two ticks (four variants, `ui.report.what_is_sent.*`). With both ticked: "Sends your text, the screenshot, this session's game log (personal details removed) and device details (version, graphics card, where you are in the game) to the Crystalline Rift team." |
| Send / Cancel | |

On success the form closes and a toast shows "Report sent — R-XXXXXX". On failure the form stays open with the text kept, and the player can press Send again. A send that finishes after the form was torn down still raises the notice.

| Situation | Message |
|---|---|
| At the open-report limit (409) | "You already have {open} of {max} reports open. Please wait until the team has looked at them." |
| Paused or daily cap reached (503) | "Reports are paused for now. Please try again later." |
| No connection | "Can't reach the server right now. Your text is kept; try Send again when you're connected." |
| Signed out (401 or no token) | "Sign in to send a report." |
| 400 | "The report could not be accepted. Please check the text and try again." |
| 413 | "The report is too large. Try without the screenshot or the game log." |
| 429 | "Too many reports in a short time. Please wait a moment and try again." |
| Anything else | "The report could not be sent. Please try again." |

## The session log

`PlayerReportLogCapture` is bound NonLazy and subscribes in its constructor, so it covers boot. It listens to `Application.logMessageReceivedThreaded` and keeps lines in a `LogRing`: the newest lines up to 256 KB (UTF-8), each formatted `[HH:mm:ss.fff][Level] message`. Errors, exceptions and asserts keep their first 6 stack lines. The ring holds raw text in memory only.

When a report is sent with the log ticked, `PlayerReportLog.Build` runs off the main thread at send time: it scrubs each line with `ReportText.Scrub` and keeps the newest lines that fit in 384 KB.

Scrub rules (`ReportText`):

| Replaced | With |
|---|---|
| API keys (`crk_…`) | `[key]` |
| JSON values and query values of `refresh_token`, `refreshToken`, `access_token`, `accessToken`, `password`, `code` (email codes) | `[secret]` |
| Bearer tokens and JWTs | `[token]` |
| URLs | `[url]` |
| Email addresses | `[email]` |
| User folder names in Windows, macOS and Linux paths | `[user]` |

Every pattern has a 50 ms match timeout; a line that still runs out of time is replaced whole by `[unscrubbable line]`. GUIDs are kept on purpose: content ids are what make a log useful. This differs from the analytics `TelemetryText` rules, which remove GUIDs.

## Diagnostics

`GamePlayerReportDiagnostics` gathers these, each only when known. A fact that cannot be read is skipped, never thrown.

| Key | Source |
|---|---|
| `buildSha` | Build stamp commit (`-dirty` appended for a dirty build) |
| `os`, `deviceModel`, `gpu` | `SystemInfo` |
| `resolution` | Screen width x height |
| `language` | `Application.systemLanguage` |
| `scene` | Active scene name |
| `area` | Current location key |
| `position` | The trainer's world position, `x,y,z` with one decimal |
| `trackedQuest` | Tracked quest id |

`clientVersion`, `platform`, `playMode` (`online` / `offline`) and `trainerId` go in their own fields. The server keeps `trainerId` only if the account owns that trainer. `PlayerReportPayload` caps each diagnostic value at 200 characters and drops the last entries until the map fits in 8 KB; a screenshot over 525 KB is dropped and a log over 384 KB is trimmed from the oldest line.

## Classes

| Class | Folder | Role |
|---|---|---|
| `IPlayerReportClient`, `PlayerReportClientUnityHttp` | `Core/Reports` | Allowance read and the send. The send is a single `PostOnce` (no retries). Never throws to the caller. |
| `IPlayerReportDiagnostics`, `GamePlayerReportDiagnostics` | `Core/Reports` | Diagnostics above |
| `PlayerReportLogCapture`, `LogTypeReportExtensions` | `Core/Reports` | Session log ring feed |
| `LogRing`, `PlayerReportLog`, `ReportText` | `Core/Data/Logic/Reports` | Ring, log building, scrubbing |
| `PlayerReportPayload`, `PlayerReportValidation`, `PlayerReportLimits`, `ScreenshotFit` | `Core/Data/Logic/Reports` | Request building, form checks, limits mirrored from the server, screenshot size |
| `PlayerReportFailureMapping`, `PlayerReportSendResult`, `PlayerReportAllowance`, `PlayerReportRequest` | `Core/Data/Logic/Reports` | Wire types and the status-to-message mapping |
| `PlayerReportFormLogic`, `PlayerReportText` | `UI/Logic` | Form state and player-facing text |
| `PlayerReportFlow`, `PlayerReportFormView`, `PlayerReportMenuEntry`, `UnityScreenshotSource` | `UI/Reports` | The flow, the modal, the System-tab button, the capture |

## DI

`PlayerReportBindingsExtensions.BindPlayerReports()` is called from `LocalDevGameInstaller`:

```csharp
container.BindInterfacesAndSelfTo<PlayerReportLogCapture>().AsSingle().NonLazy();
container.Bind<IPlayerReportDiagnostics>().To<GamePlayerReportDiagnostics>().AsSingle();
container.Bind<IPlayerReportClient>().To<PlayerReportClientUnityHttp>().AsSingle();
```

The client needs `ICRLogger`, `IGameConfiguration` and `ITokenManager`. The diagnostics dependencies are all optional.

## Verified

Checked in Editor Play mode on 2026-12-11 in an offline world: the System-tab row, the form, the capture without the menu, a failed send keeping the text, and Cancel returning to the System tab. Not yet verified: a successful send end to end, and the controller / Steam Deck keyboard.

## How to test

EditMode fixtures:

| Fixture | Covers |
|---|---|
| `Assets/CR/Core/Data/Logic/Tests/PlayerReportLogicTests.cs` | Log ring, scrub, log fitting, validation, payload limits, screenshot size, failure mapping |
| `Assets/CR/UI/Logic/Tests/PlayerReportFormLogicTests.cs` | Form state, allowance, result messages, text keys |
| `Assets/CR/Tests/Editor/PlayerReportUiTests.cs` | The flow against a fake form and client |
| `Assets/CR/Tests/Editor/PlayerReportBindingsTests.cs` | `BindPlayerReports` resolves |

Run them with `ci/run-editmode-tests.sh` (filter on `PlayerReport`). For an end-to-end check, run the AIO server with `Feedback:Storage=disk` (see [Try it locally](?page=backend/33-player-reports#try-it-locally)), send a report from the System tab and open it in Studio.
