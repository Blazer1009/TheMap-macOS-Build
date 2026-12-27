# The Map
## Geometry Dash 2.2091 / Geode 6.2.0

This fork adds native macOS support to [The Map (Rated Edition)](https://github.com/xboxgamebar8157-art/TheMap-XboxGD) v2.1.3. The current version, v2.1.5, targets Geode SDK 6.2.0 and has passed all 10 runtime checks on an Apple Silicon MacBook Air (M2) running Geometry Dash 2.2091.

### Build targets

- macOS (Apple Silicon and Intel; Apple Silicon runtime tested, Intel runtime not tested)
- Windows
- Android (32-bit and 64-bit)

The GitHub Actions workflow is manually triggered. It compiles and combines the supported platforms; no public release is created automatically.

**The Map (Rated Odyssey)** is a community fork of [jarvisdevil](https://github.com/thejarvisdevil/TheMap)'s original mod that transforms the locked **The Map** button into a full **8-World story adventure** now revamped with **100% RobTop-rated levels** so you can grind real Stars and Orbs while progressing!

Play through 79 iconic, beginner-friendly rated classics (from Map Packs, Gauntlets, and legendary creators) such as:
- Jax
- Serponge
- Cody
- FunnyGame
- Giron
- IIINePtunEIII
- DanZmeN
- Jeyzor
- Evasium
- Darnoc
- Dorabae
- Mulpan
- Colon
- and many more legendary GD creators!

## What's New in This Fork?
- **100% Rated Levels:** Every single level across all 8 worlds is officially rated by RobTop — no unrated levels, no secret ways, and smooth difficulty progression from **1 star Auto** up to **Advanced Expert**.
- **Strict Sequential Progression & Smart-Skip:** Beat levels in order from start to finish! Any level in the sequence that you've already beaten 100% in the past will automatically skip forward to your next unbeaten challenge.
- **Full-World Clear Unlock:** The arrow to advance to the next World only appears once you have **100% cleared every single level** in your current World.
- **Gauntlet-Style Path:** Added evenly spaced path dots connecting levels, classic Main Level navigation arrows, with support for **GD 2.2091** using Geode 6. 

## The 8 Worlds Progression
- **W1 - Auto Genesis:** Auto (1 Star) — Relax and enjoy the rhythm
- **W2 - Breeze Plains:** Easy (2 Star) — Your first real jumps
- **W3 - Steady Path:** Normal (3 Star) — Building your timing
- **W4 - Rising Hills:** Hard (4/5 Star) — A step up in speed
- **W5 - Fierce Canyon:** Harder (6/7 Star) — Test your reflexes
- **W6 - Storm Fortress:** Insane (8/9 Star) — Fast-paced challenges
- **W7 - Expert Gate:** Expert (10 Star) — Your first expert-level challenges.
- **W8 - Abyssal Core:** Advanced Expert (10 Star) — The final showdown *(featuring MasterGame!)*


### Credits
Huge thanks to **jarvisdevil** and the original 16 creators for building the foundation of **The Map**, and to **Geode SDK** for the modding tools! Thanks to **XboxGameBar8157** for the Rated Edition and **Blazer1009** for the macOS build configuration.

> **Note:** Expert and Advanced Expert are alternative difficulty names used in this README. The original in-game difficulty ratings remain unchanged.

## macOS Testing (v2.1.5)

Tested on a MacBook Air (M2) with Geometry Dash 2.2091 and Geode 6.2.0 on December 27, 2026. **All 10 checks passed.**

- [x] Game launches without crashing.
- [x] Worlds button opens the map.
- [x] Map background music plays.
- [x] Escape returns to the creator menu.
- [x] Escape closes the information popup first.
- [x] Original menu music resumes when leaving Worlds.
- [x] Levels load and play normally.
- [x] Returning from a level restores map music.
- [x] Regular back arrow still works.
- [x] Progress is preserved after restarting Geometry Dash.

## Test Coverage

The above results apply to the tested Apple Silicon configuration. Intel macOS, Windows, Android, and complete progression through all eight worlds have not been verified for v2.1.5.
  
## How to Play
To play The Map, open the creator menu and select "Worlds".  
  
You now get to play a ton of levels from 8 different worlds!
  
## Acknowledgements

Thank you to everyone who supported the original version of The Map!

This fork focuses on providing native macOS support while preserving the existing gameplay and features of the Rated Edition.

Enjoy exploring all 8 worlds!
