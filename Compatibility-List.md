# Compatibility List

> [!WARNING]
> Alpha software. Compatibility shifts commit-to-commit. This page is the
> human-readable summary; the canonical source is the
> [README](https://github.com/Bubbleshum/WPR) on the `main` branch.

The [Update History](Update-History) page has the detailed changelog of
fixes / regressions per game.

---

## Legend

| Status | Meaning |
|---|---|
| ✅ Playable | Boots and runs end-to-end. Minor cosmetic issues OK. |
| ⚠️ Partial | Boots; crashes / glitches / missing features in places. |
| ❌ Broken | Doesn't boot, crashes early, or is missing critical shims. |
| ❔ Untested | Reported playable on legacy WPR; not re-verified on this fork. |

`[SL]` after the title means the game is a Silverlight package rather than
XNA.

---

## Current status (this fork)

Verified against the .NET 8 + Avalonia 11.3.9 fork.

| Game                                  | Status     | Notes                                                                                                                                                                                                            |
|---------------------------------------|------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 3D Brick Breaker                      | ✅ Playable | Working                                                                                                                                                                                                          |
| Angry Birds                           | ✅ Playable | Promoted from Legacy Broken → Playable after first-hand verification on this fork                                                                                                                                |
| Asphalt 5                             | ✅ Playable | Promoted from Broken → Partial → Playable via `StartupMode` enum fix + tap-to-continue fix                                                                                                                       |
| Assassin's Creed: Altaïr's Chronicles | ✅ Playable | End-to-end after deferring synchronous `SignedIn` invoke during the game's ctor                                                                                                                                  |
| Asteroids Deluxe                      | ✅ Playable | Promoted from Broken → Playable after routing `Type2.GetType` through `AssemblyLoadContext.All` to bypass the CLR's cross-ALC collectibility check                                                               |
| Bejeweled Live +                      | ✅ Playable | Working                                                                                                                                                                                                          |
| Brain Challenge                       | ✅ Playable | Working                                                                                                                                                                                                          |
| Bug Village                           | ✅ Playable | Working                                                                                                                                                                                                          |
| Castlevania Puzzle                    | ✅ Playable | Promoted from Partial → Playable after FNA `TitleContainer.OpenStream` was made to rethrow `FileNotFoundException` instead of silently returning `null` — restored the game's localized-asset try/catch fallback |
| Fable Coin Golf                       | ✅ Playable | Plays end-to-end; closes cleanly                                                                                                                                                                                 |
| Final Fantasy                         | ✅ Playable | Working                                                                                                                                                                                                          |
| Fruit Ninja                           | ✅ Playable | No longer blocked on `GamerProfile.GetGamerPicture`                                                                                                                                                              |
| Guitar Hero 5 Mobile                  | ✅ Playable | Promoted from Legacy → Playable after first-hand verification on this fork                                                                                                                                       |
| Hydro Thunder GO                      | ✅ Playable | Runs end-to-end. Steering uses the keyboard accelerometer — see [Controls](Controls). Slow first load is expected.                                                                                               |
| I Dig It                              | ✅ Playable | Promoted from Broken → Playable after routing sibling DLLs (Chipmunk) into the Default ALC + filling out the `LeaderboardReader` property surface                                                                |
| Max and the Magic Marker              | ✅ Playable | Promoted from Legacy → Playable after `Texture` finalizer guard, widening `TouchPanel.LastActiveTouchId` to `long`, and disabling `SDL_HINT_TOUCH_MOUSE_EVENTS`                                                  |
| Mirror's Edge                         | ✅ Playable | Promoted from Broken → Playable after stubbing `GamerServicesDispatcher.WindowHandle` to a no-op auto-property — `NotImplementedException` was escaping the game's `Initialize` try/catch                        |
| Pac-Man                               | ✅ Playable | Promoted from Legacy → Playable after first-hand verification on this fork                                                                                                                                       |
| Plants vs Zombies                     | ✅ Playable | End-to-end after hardcoded `Sexy.Achievements.ACHIEVEMENT_KEYS[]` seed + tolerant `SpriteBatch` Begin/End                                                                                                        |
| Sonic 4 Episode 1                     | ✅ Playable | Confirmed playable after `Game.Activated` deferred-fire + multi-touch fixes                                                                                                                                      |
| Tentacles                             | ✅ Playable | Plays cleanly end-to-end; relaunches correctly after quitting                                                                                                                                                    |
| The Sims Medieval                     | ✅ Playable | Promoted from Legacy → Playable after first-hand verification on this fork                                                                                                                                       |
| Tiki Towers                           | ✅ Playable | Promoted from Legacy → Playable after first-hand verification on this fork                                                                                                                                       |
| Uno                                   | ✅ Playable | Working                                                                                                                                                                                                          |
| Z0MB1ES (on teh ph0ne)                | ✅ Playable | Working                                                                                                                                                                                                          |
| Zuma's Revenge                        | ✅ Playable | Working                                                                                                                                                                                                          |
| Need For Speed Undercover             | ⚠️ Partial | Promoted from Legacy → Partial — Java-midp port; engine bakes a 90° rotation for a landscape-right phone, so text reads sideways on desktop                                                                      |
| Storm in a Teacup                     | ⚠️ Partial | Boots and is playable but suffers from major graphics issues during gameplay                                                                                                                                     |
| Minesweeper `[SL]`                    | ❌ Broken   | Help and Options pages now load; bottom app bar z-order fixed. Core gameplay still under verification.                                                                                                           |
| Penguins Can't Fly                    | ❌ Broken   | `NullReferenceException` in `Penguin.PenguinGame.get_MenuShowing()` — missing shim / initialisation                                                                                                              |
| Acedia: Indie Horror                  | ❌ Broken   | `InvalidOperationException: Sequence contains no elements` during `Activator.CreateInstance`                                                                                                                     |
| Asphalt Pogonya                       | ❌ Broken   | `PlatformNotSupportedException` on `PhoneDirect3DXamlAppInterop.App` (Direct3D XAML hybrid not supported)                                                                                                        |
| Final Fantasy 3                       | ❌ Broken   | Demoted from Legacy → Broken — `syrcusW.dll`'s NDS BG tile loaders (`GXS_LoadBG*Char`/`Scr`/`Pltt`) ship as empty stubs; maps render as black backdrop. Not fixable shim-side.                                   |

---

## Legacy reports (Oct 2023, upstream WPR)

These titles were tested on the upstream WPR before the .NET 8 + Avalonia
migration. They have **not all** been re-verified on this fork — treat as
a baseline of "things that used to work somewhere," not an active
guarantee. Source:
[Thetouchedjoe's list](https://github.com/Bubbleshum/WPR/blob/main/Research/Thetouchedjoe%20-%20WPR.txt).

| Game                          | Legacy status           | Notes                                                           |
|-------------------------------|-------------------------|-----------------------------------------------------------------|
| Civilization Revolution       | ❔ Untested on this fork | Legacy playable                                                 |
| Cro-Mag Rally                 | ❔ Untested on this fork | Legacy playable                                                 |
| Dream Track Nation            | ❔ Untested on this fork | Legacy playable                                                 |
| I Love Katamari               | ❔ Untested on this fork | Legacy playable                                                 |
| ilomilo                       | ❔ Untested on this fork | Legacy playable                                                 |
| Kinectimals                   | ❔ Untested on this fork | Legacy playable                                                 |
| MonstaFish                    | ❔ Untested on this fork | Legacy playable                                                 |
| More Brain Exercise           | ❔ Untested on this fork | Legacy playable                                                 |
| Skulls of the Shogun          | ❔ Untested on this fork | Legacy playable                                                 |
| Star Wars Cantina             | ❔ Untested on this fork | Legacy playable                                                 |
| The Sims 3                    | ❔ Untested on this fork | Legacy playable                                                 |
| Tower Bloxx                   | ❔ Untested on this fork | Legacy playable                                                 |
| DeBlob Revolution             | ⚠️ Legacy partial       | Can't progress past first set of stages — crashes on completion |
| Earthworm Jim                 | ⚠️ Legacy partial       | Crashes intermittently                                          |
| Ragdoll Run                   | ⚠️ Legacy partial       | Buggy                                                           |
| Star Wars: Battle of the Hoth | ❌ Legacy broken         | Menu cannot select anything                                     |
| BBB: App-ocalypse             | ❌ Legacy broken         | Error screen on load                                            |
| Crimson Dragon: Side Story    | ❌ Legacy broken         | Error screen on load                                            |

---

## Runtime types

| Type | Status | Notes |
|---|---|---|
| `XNA` | Working | Main path; runs on FNA via `WPR.XnaCompability` |
| `Silverlight` | Experimental | Boots a small set of XAPs through `WPR.SilverlightCompability` Avalonia re-impl |
| `ModernNative` | Not supported | C++/CX + WinRT apps ship as native PE — out of scope |

---

## Common compatibility blockers

Patterns that repeatedly show up in `[wpr-ex]` log lines when a game
fails to boot or crashes mid-game:

- **Missing API shim.** `MissingMethodException` on a `Microsoft.*` or
  `System.*` member that's referenced by the game but not implemented in
  our shims. Adding the shim is usually a few lines; check
  [Contributing](Contributing) for the shim file layout convention.
- **Silverlight control gap.** `WPR.SilverlightCompability` doesn't have
  every WP7 toolkit control yet — `LongListSelector`, `WrapPanel`,
  `PhoneTextBox`, `PerformanceProgressBar`, `GestureService` /
  `GestureListener` are notable absences.
- **Patcher table miss.** A type reference in the game's IL maps to a
  type that doesn't exist in our shims and isn't in `Patches`. The IL is
  rewritten at install time, so adding a `Patches` entry needs a reinstall
  to take effect — see [Architecture](Architecture).
- **Game-specific assumptions about WP7 hardware.** Accelerometer
  orientation, memory budget, gamer-services availability, etc.

---

## Reporting compatibility

If you test a game and the status changed (either direction), please open
an issue with:

| Information | Example |
|---|---|
| Game name | Hydro Thunder GO |
| WPR commit hash | `c5e988d9` |
| Platform | Windows 11 22H2 |
| Status | Playable / Partial / Broken |
| First error in `wpr_game_debug.log` | (paste) |
| Notes | Steering didn't work until I bound A/D on the Controls page |

The log lives at
`%LocalAppData%\WPR\Apps\<ProductId>\wpr_game_debug.log` — see
[Troubleshooting](Troubleshooting).

Open issues at <https://github.com/Bubbleshum/WPR/issues>.
