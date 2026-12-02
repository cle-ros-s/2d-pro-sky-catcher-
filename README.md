# Sky Catcher (ID: G0702)

A self-contained 2D HTML5 Canvas arcade game with 13 handcrafted skies, procedural Web Audio sound & music, responsive desktop/mobile controls, and persistent progress.

## How to Run

No build step or server dependencies are required:

1. **Direct open:** Double-click `index.html` (or open it in any modern browser: Chrome, Edge, Firefox, Safari).
2. **Optional local server:**
   ```bash
   npx serve .
   # or
   python -m http.server 8080
   ```
   Then visit `http://localhost:8080`.

## Controls

- **Keyboard:** `ArrowLeft` / `ArrowRight` or `A` / `D` to glide horizontally
- **Mouse:** Move cursor horizontally across the playfield
- **Mobile / Touch:** Drag horizontally anywhere on the game screen (or on the bottom touch pad in portrait orientation)
- **Shortcuts:** `P` or `Esc` to Pause / Resume · `M` to Mute / Unmute · `Tab` / `Enter` for keyboard menu navigation

## Gameplay Overview

- **Good Objects:** Star (`+10`), Gem (`+25`), Golden Orb (`+50`, Lv 4+), Heart (`+1 life`, or `+30 × combo` when at full 3 lives).
- **Hazards:** Bomb (`-1 life`), Spiked Meteor (`-1 life`, Lv 6+), Poison Drop (reverses controls for `3s`, Lv 3+), Lightning Bolt (stuns catcher for `1s`, Lv 5+).
- **Power-Ups:** Shield (blocks 1 hazard), Magnet (`6s` pull), Slow-Mo (`5s` 0.5x fall speed), x2 Score (`8s` double points).
- **Combo (x1–x5):** Consecutive good catches raise your multiplier at streaks of `3`, `6`, `10`, and `15`. Missing a good item resets the streak without costing a life.

## How to Tune Levels

All level parameters live in the data-driven `CONFIG.LEVELS` array inside `index.html`:

- `fallSpeed` — base downward velocity in logical pixels/sec (`960×540` coordinate space)
- `spawnInterval` — average seconds between spawns
- `hazardRate` — probability (`0.0`–`1.0`) of spawning a hazard
- `targetScore` — points required to clear the level
- `hazardsAllowed` — array of enabled hazard IDs (`"bomb"`, `"poison"`, `"lightning"`, `"meteor"`)
- `mechanic` — level-specific behavior (`"tutorial"`, `"wind"`, `"meteor_shower"`, `"zigzag"`, `"storm_flicker"`, `"gravity_zones"`, `"split_objects"`, `"gravity_well"`, `"chain_hazards"`, `"boss_sovereign"`)
- `powerupChance`, `allowOrbs`, `windForce`, `zigzagAmp`, `burstCooldown`, `hazardSpeedMult` — per-level tuning knobs
