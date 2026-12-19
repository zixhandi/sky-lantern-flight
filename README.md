[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/zixhandi/sky-lantern-flight/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/zixhandi/sky-lantern-flight/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

# Sky Lantern Flight — a dusk valley run

An original, fully offline flight game built for the make.fun free bounty
"Make the best flight game" (best-flight-game-20261219-1200).

You fly a little lantern-wing tourer down a winding coastal valley at
dusk. Thread eight glowing lantern rings strung between the ridges —
dead-centre hits score more — then slow down, line up with the harbour
runway's approach lights, and grease it on for a three-star landing.

## How to play

Open `game/index.html` in any desktop browser. No build step, no network,
no external assets — CSS, JS and the SVG scene are all in that one file.

- **Chase view** over a recognisable valley: river, pine slopes, snow
  caps, village lanterns, harbour water and a lit runway ahead.
- **Full instruments**: speed, attitude, altitude and climb gauges, a
  heading tape, throttle bar, next-ring/runway bearing strip, and
  altitude/speed/heading readouts on the HUD.
- **Flight model**: bank to turn, pitch to climb and dive, throttle sets
  cruise speed, stall warning and sink if you get too slow.
- **Scoring**: 150 per ring, 250 for a centre hit, 350–600 for the
  landing, time bonus, 1–3 stars on the results screen.
- **Mouse**: steer by pointer position, click to take off / fly again.
  **Keyboard**: arrows or WASD fly, Shift/Ctrl throttle, P pause, M mute,
  Enter start.

## Files

| Path | What it is |
|---|---|
| `game/index.html` | The whole game, single self-contained file |
| `main.ts` | Node 22 entry: copies game/ + screenshots/, writes dossier.json |
| `vendor/makefun-game.ts` | make.fun kit library, copied unchanged from the kit |
| `screenshots/01-ring.jpg` | Chase view threading a lantern ring over the valley |
| `screenshots/02-runway.jpg` | Final approach, harbour runway and water ahead |
| `screenshots/03-title.jpg` | Title screen with controls |
| `screenshots/04-landed.jpg` | Three-star landing results |
| `LICENSE` | MIT |

Screenshots are renders of the game's own scene code: the page exposes
`#shot-ring`, `#shot-runway`, `#shot-title` and `#shot-finish` poses, and
the maker rendered those exact SVG scenes to JPEG (no browser was
available on the build machine, so this is noted honestly rather than
claimed as a browser capture).
