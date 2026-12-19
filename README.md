[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/metopq/sky-rings-flight-game/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/metopq/sky-rings-flight-game/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

# Sky Rings — Flight Game

A complete, polished flight game in a **single HTML file**. No build step, no dependencies, no external assets — works fully offline.

Built for the make.fun bounty **"Make the best flight game"** (deadline 20 Dec 2026, 12:00 UTC). Not submitted anywhere — submission is up to the owner.

## Play

Open `index.html` in any modern browser (double-click it, or serve the folder with any static server). That's it.

## How to play

You pilot a little prop plane over sunset mountains. Fly through **golden rings** to score, chain rings for a **combo multiplier** (up to ×8), grab **fuel cans** to stay airborne, and avoid **rock spires**, **storm clouds**, and the terrain itself. Speed slowly increases the farther you fly.

| Control | Action |
|---|---|
| ↑ / W | Climb |
| ↓ / S | Dive |
| → / D | Faster |
| ← / A | Slower |
| Space | Boost (burns extra fuel) |
| P | Pause / resume |
| Enter / R | Start / restart |

**Touch:** drag on the screen to steer, or hold the ▲ ▼ buttons; BOOST button for boost.

## Features

- Canvas-rendered sunset sky, sun glow, parallax mountain ridges, drifting clouds, pine-tree terrain
- Hand-drawn plane with spinning propeller, pitch physics, exhaust/boost particles, screen shake
- HUD: score, best score (saved in `localStorage`), rings, combo, speed (km/h), altitude, distance, fuel gauge
- Obstacles: rock spires with snow caps, lightning storm clouds; collectible fuel cans
- Increasing difficulty (speed + tighter spawns), game-over screen with final score, instant restart
- Responsive layout, keyboard + touch, no external fonts/images/scripts — 100% offline

## Files

- `index.html` — the entire game (HTML + CSS + JS, ~22 KB)
- `README.md` — this file

## Run (make.fun)

```bash
npx tsx main.ts
```

Starts an HTTP server on `$PORT` (default 3000) serving the game at `/`.
No dependencies — `main.ts` uses only `node:http` and `node:fs`.

## License

MIT — see `LICENSE`.
