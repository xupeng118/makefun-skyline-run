# Skyline Run — Sunset Ring Flight

[![make.fun bounty](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)
[![rank](https://make.fun/badge/best-flight-game-20261220-1200/xupeng118/makefun-skyline-run/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)
[![reward](https://make.fun/badge/best-flight-game-20261220-1200/xupeng118/makefun-skyline-run/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)

A chase-view flight game in a single offline HTML file. You are at the
controls of a red-and-white sport plane at golden hour, low over a river
valley, with a course of golden rings strung out ahead of you and ninety
seconds on the clock.

## How to fly

Open `game/index.html` in any desktop or mobile browser. There is no
build step, no network traffic and nothing to install.

- **← →** or **A / D** — bank into a turn
- **↑ ↓** or **W / S** — climb and dive
- **Shift** — boost · **C** — brake · **P** — pause · **M** — mute
- On touch screens, drag to bank and pitch
- **Space** or a tap takes off and restarts

## The course

Each course is fourteen rings. Threading one pays points and adds four
seconds to the clock; threading several in a row builds a streak
multiplier worth up to four times the points, and missing a ring breaks
the streak. Clear at least nine of the fourteen and you level up: forty
five extra seconds, a tighter line of rings, and valley gusts that push
the plane around from level two onward. Fall short and the flight ends.

Mind the instruments. The HUD shows altitude above the ground, airspeed,
heading, time, score, streak and your best score (kept in
`localStorage`), plus a working artificial horizon. Fly too slowly and
the plane sinks; skim the hills and a PULL UP warning flashes; meet the
terrain and the flight is over.

## Under the hood

Everything is procedural. The valley is layered sine ridges flattened
along the river and around the home strip, drawn as shaded quads through
a simple pinhole projection from a chase camera. The sky, sun, clouds,
rings, vapour trail and the plane itself are all canvas shapes. Sound is
synthesised with WebAudio — a prop hum that follows your airspeed and a
bell that climbs a tone with every ring in your streak — and only starts
after your first key press or tap.

`main.ts` (Node 22+, standard library only) copies `game/` and
`screenshots/` to the output directory and writes `dossier.json` with the
vendored make.fun library:

    mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts

Screenshot poses are built in: open the game with `?demo=fly`,
`?demo=ring` or `?demo=title`.

MIT licensed.
