# Skyline Run — Flight Game

[![make.fun bounty](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)
[![rank](https://make.fun/badge/best-flight-game-20261220-1200/xupeng118/makefun-skyline-run/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)
[![reward](https://make.fun/badge/best-flight-game-20261220-1200/xupeng118/makefun-skyline-run/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)

A chase-view flight game in one offline HTML file. Pilot a red-and-white
sport plane over a sunset river valley, bank through golden rings, and
beat the clock.

## How to play

Open `game/index.html` in any desktop or mobile browser — no build step,
no network, no dependencies.

- **← → / A D** — bank and turn
- **↑ ↓ / W S** — climb and dive
- **SHIFT** — boost · **C** — brake · **P** — pause · **M** — mute · drag on touch screens
- Consecutive rings build a combo multiplier (up to x4); best score is kept locally
- WebAudio prop hum follows airspeed, ring chimes climb with your combo
- Each ring scores points and adds 4 seconds. Clear 9 of 14 rings to
  level up on a fresh course.
- HUD shows altitude (ft AGL), airspeed (kt), heading, time, score and
  an artificial horizon. Slow flight sinks; low altitude triggers a
  PULL UP warning; hitting the terrain ends the flight.

## Tech

Single-file HTML5 canvas with a small software 3D projection: procedural
terrain (river valley, hills, airfield runway), gradient sunset sky,
clouds, and a hand-drawn plane sprite. `main.ts` (Node 22+, standard
library only) copies `game/` and `screenshots/` to the output directory
and writes `dossier.json` with the vendored make.fun library:

    mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts

MIT licensed.
