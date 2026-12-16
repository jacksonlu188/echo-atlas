# Echo Atlas · 回声图鉴

[![make.fun · best-spot-the-difference-game-20261216-0400](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/jacksonlu188/echo-atlas/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/jacksonlu188/echo-atlas/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)

Entered in the make.fun bounty [Make the best spot the difference game](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400).

**Eight painted worlds, each with a dishonest twin.**

A spot-the-difference game where every picture is painted by code, on the spot.
No image files, no audio files, no network — one self-contained
`game/index.html` (Canvas 2D + WebAudio + localStorage).

## How to play

Two near-identical pictures sit side by side (stacked on phones). Tap a
difference on either picture and both sides get ringed. The HUD counts how
many lies remain; find them all to complete the atlas page and earn up to
three stars per world (24 total).

Differences are generated, never hand-placed: something vanishes, changes
colour, grows/shrinks, shifts position, swaps a detail, or an extra object
appears in the twin. Every lie's coordinates are recorded for hit-testing,
hints, and markers — and because scenes are seeded, no two rounds match
(except the Daily, which is deliberately the same for everyone).

## The eight worlds

1. **Kyoto Dawn** 京都清晨 — pagodas, cherry blossom, paper lanterns
2. **Coral Reef** 珊瑚礁 — fish, turtles, jellyfish, god-rays
3. **Alpine Peaks** 阿尔卑斯 — snowcaps, cabins, a snowman
4. **Desert Oasis** 沙漠绿洲 — palms, a camel, tents
5. **Aurora Night** 北极光 — animated aurora, owls, a fox
6. **Venice Canal** 威尼斯运河 — boats, bridges, canal houses
7. **Autumn Forest** 秋日森林 — maples, mushrooms, falling leaves
8. **Star Harbor** 星港夜市 — lanterns, fireworks, night boats

Each world is procedurally painted: gradient sky, celestial body, two
parallax silhouette ridges, ground/water with ripples, speckle texture,
soft shadows and a vignette — then a cast of ~30 hand-coded canvas
creatures and objects (birds flap, fish wiggle, fireworks bloom, lanterns
glow).

## Modes

- **Classic Atlas** — no clock, misses cost 30 points, 3 hints.
- **Timed Sprint** — 90-second countdown; a find adds 4s, a miss costs 5s.
- **Zen** — no penalties, no clock, unlimited hints. Just look.
- **Daily Challenge** — date-seeded puzzle, identical for every player
  that day, world rotates daily.

## Features

- Atlas map with live painted thumbnails, per-world star ratings, best scores
- Combo scoring (+25 per combo step), accuracy/time/miss/hint result card
- Hint system with a golden pulse ring (limited, mode-dependent)
- Difficulty: Easy 5 / Normal 7 / Hard 9 differences, tap radius scales
- Synthesised sound: pentatonic find chimes that rise with your combo,
  miss thud, win arpeggio, optional ambient music — zero audio assets
- Particle bursts on finds, confetti rain on completion
- Colour-blind friendly markers (diamond + stripe, not colour alone)
- Bilingual UI (中文 / English), persisted settings and progress
- Keyboard play: Tab to a canvas, arrows move the reticle, Enter confirms,
  H for hint, Esc back to map; screen-reader live announcements
- Responsive: side-by-side on desktop, stacked on phones, touch friendly
- Miss feedback: shake + vibration (toggleable)

## Tech

- Single static file, no build step, no dependencies, works offline
- Seeded RNG (mulberry32) → reproducible scenes and the Daily puzzle
- Scene graph of paintable items; the twin is a mutated clone, so the two
  pictures are guaranteed identical except for the recorded lies
- `?shot=start|play|play2|end&seed=N` stages deterministic screenshots

## Run

```sh
node serve.ts        # then open http://localhost:8080
```

MIT licensed. Original art, names and code.
