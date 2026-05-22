# Compatibility List

> [!WARNING]
> WPR is currently in early alpha development.
>
> Compatibility can change frequently between commits and branches.

---

# Compatibility Legend

| Status | Meaning |
|---|---|
| ✅ Playable | Boots and runs end-to-end with only minor issues |
| ⚠️ Partial | Boots but has crashes, glitches, or missing functionality |
| ❌ Broken | Fails to boot or has major blocking issues |
| ❔ Untested | Worked on older WPR forks but not verified on this fork |

---

# Current Compatibility Status

These titles have been tested on the current .NET 8 + Avalonia fork of WPR.

| Game | Status | Notes |
|---|---|---|
| 3D Brick Breaker | ✅ Playable | Working |
| Asphalt 5 | ✅ Playable | Working |
| Bejeweled Live + | ✅ Playable | Working |
| Brain Challenge | ✅ Playable | Working |
| Bug Village | ✅ Playable | Working |
| Castlevania Puzzle | ⚠️ Partial | Loads but unable to start arcade or story mode |
| Final Fantasy | ✅ Playable | Working |
| Fruit Ninja | ✅ Playable | Working |
| Hydro Thunder GO | ✅ Playable | Runs end-to-end |
| Plants vs Zombies | ✅ Playable | End-to-end after SpriteBatch fixes |
| Sonic 4 Episode 1 | ✅ Playable | Multi-touch and activation fixes implemented |
| Tentacles | ✅ Playable | End-to-end after content loading fixes |
| Uno | ✅ Playable | Working |
| Zuma's Revenge | ✅ Playable | Working |
| Minesweeper `[SL]` | ❌ Broken | Gameplay still under verification |
| Penguins Can't Fly | ❌ Broken | Missing shim / initialisation issue |
| Acedia: Indie Horror | ❌ Broken | Crashes during object creation |
| Asphalt Pogonya | ❌ Broken | Direct3D XAML hybrid unsupported |
| Dig It | ❌ Broken | Missing leaderboard API shim |
| Mirror's Edge | ❌ Broken | Crashes on launch |

---

# Legacy Compatibility Reports

These games were reported working on older WPR forks before the .NET 8 + Avalonia migration.

> [!NOTE]
> These titles may or may not currently work on this fork.

| Game | Legacy Status | Notes |
|---|---|---|
| Civilization Revolution | ❔ Untested | Legacy playable |
| Cro-Mag Rally | ❔ Untested | Legacy playable |
| Dream Track Nation | ❔ Untested | Legacy playable |
| Final Fantasy 3 | ❔ Untested | Legacy playable |
| I Love Katamari | ❔ Untested | Legacy playable |
| ilomilo | ❔ Untested | Legacy playable |
| Kinectimals | ❔ Untested | Legacy playable |
| Max and the Magic Marker | ❔ Untested | Legacy playable |
| MonstaFish | ❔ Untested | Legacy playable |
| More Brain Exercise | ❔ Untested | Legacy playable |
| NFS Undercover | ❔ Untested | Legacy playable |
| Pac-Man | ❔ Untested | Legacy playable |
| Skulls of the Shogun | ❔ Untested | Legacy playable |
| Star Wars Cantina | ❔ Untested | Legacy playable |
| The Sims 3 | ❔ Untested | Legacy playable |
| The Sims Medieval | ❔ Untested | Legacy playable |
| Tiki Towers | ❔ Untested | Legacy playable |
| Tower Bloxx | ❔ Untested | Legacy playable |
| Assassin's Creed: Altaïr's Chronicles | ⚠️ Partial | Graphics issues on some devices |
| DeBlob Revolution | ⚠️ Partial | Crashes after early stages |
| Earthworm Jim | ⚠️ Partial | Intermittent crashes |
| Guitar Hero 5 Mobile | ⚠️ Partial | Crashes before music starts |
| Ragdoll Run | ⚠️ Partial | Buggy |
| Star Wars: Battle of the Hoth | ❌ Broken | Menu input broken |
| Angry Birds | ❌ Broken | Crashes on launch |
| BBB: App-ocalypse | ❌ Broken | Error screen on load |
| Crimson Dragon: Side Story | ❌ Broken | Error screen on load |

---

# Runtime Support

| Runtime Type | Status | Notes |
|---|---|---|
| XNA | ✅ Working | Main compatibility path |
| Silverlight | ⚠️ Experimental | Limited support currently |
| ModernNative | ❌ Unsupported | Native WinRT apps unsupported |

---

# Known Issues

Current common compatibility blockers include:

- Missing API shims
- Silverlight control implementation gaps
- Graphics rendering edge cases
- Touch input quirks
- Game-specific assumptions about WP7 hardware
- Audio timing differences
- Unimplemented GamerServices APIs

---

# Reporting Compatibility

If you test a game:

1. Include the game name
2. Include the WPR commit hash or branch
3. Include platform information
4. Include logs if possible
5. Include screenshots if useful

Please report findings through:
- [Issues](https://github.com/Bubbleshum/WPR/issues)

---

# Screenshots

| Game | Screenshot |
|---|---|
| Plants vs Zombies | ![](Images/sshot01.png) |

---

# Notes

- Compatibility may vary between Windows and Android
- Some games require touch input
- Some titles rely on unsupported Silverlight APIs
- Performance can vary heavily depending on hardware

---

# Last Updated

22/05/2026
````0