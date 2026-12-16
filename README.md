# Echo Atlas — Spot the Difference

[![make.fun bounty](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/c/best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/jacksonlu188/echo-atlas/rank.svg)](https://make.fun/c/best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/jacksonlu188/echo-atlas/reward.svg)](https://make.fun/c/best-spot-the-difference-game-20261216-0400)

Eight painted worlds, each with a dishonest twin.

**Echo Atlas** is a spot-the-difference game where every scene is painted
live on canvas — layered gradients, silhouettes, glow and drifting petals,
snow or bubbles. No image assets, no network, no build step: one HTML file
holds the art engine, 30+ object painters, eight worlds and the full game.

## Worlds (10 differences each)

1. **Kyoto in Bloom** — torii gate, pagoda, bridge cat
2. **Venice at Dusk** — gondolas, cafe sign, a missing moon
3. **Coral Kingdom** — a whale that turns around, shy shells
4. **The Observatory** — ringed planet, rocket, a lying clock
5. **Paris Cafe Morning** — stolen umbrella, growing coffee cup
6. **Aurora Village** — green fire in the sky, snowman scarf
7. **The Autumn Library** — towers of books, one smug cat
8. **Desert Oasis** — palms, a caravan boat, a shrinking sun

## Modes & systems

- **Classic** — beat the clock, build combos, earn grades D–S and stars
- **⚡ Blitz** — 90 seconds across endless worlds; finds add time, clears add 500
- **🍃 Zen** — no penalties, just looking
- **📅 Daily Echo** — a seeded world + difference set, same for everyone each day
- **Difficulty** — Easy (6 differences, 5 hints), Normal (10, 3 hints),
  Hard (10, 1 hint, tighter radius, 1.5× score)
- Combos, hints that pulse around a hiding difference, magnifier lens,
  particle bursts, synthesised music & sound effects (WebAudio)
- 10 achievements, local leaderboard with name entry, per-world stars/best
  scores, settings (music/SFX volume, particles, lens, high-contrast rings,
  reduced motion) — all persisted in `localStorage`
- Full keyboard play (arrows + Tab + Enter), touch friendly, responsive

## Run it

```sh
node serve.ts        # then open http://localhost:8080
```

Or open `game/index.html` through any static file server.
`node main.ts` is the make.fun hand-in: it copies `game/` and
`screenshots/` to the output directory and writes `dossier.json`.

MIT licensed.
