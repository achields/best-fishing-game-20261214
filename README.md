# best-fishing-game-20261214

[![make.fun · best-fishing-game-20261213-1200](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/achields/best-fishing-game-20261214/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/achields/best-fishing-game-20261214/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)

Entry for [Make the best fishing game](https://make.fun/bounty/best-fishing-game-20261213-1200) on make.fun.

## Amberwater Pier — one pier, twelve species, a single golden day

You have from dawn to dusk on a wooden pier. **Hold to charge a cast** and
release to throw: the shallows are safe and small, mid-water holds trout and
bass, and the deep drop hides pike, eels and the Gilded King. Watch the
bobber — nibbles tease first, then the real bite. Strike, and the **reel-in
duel** begins: hold to wind the fish to the pier, ease off when it surges, and
never let the line tension hit the red.

- **12 original species** — Copper Minnow to the Old Cartographer sturgeon and
  the one-per-lake Gilded King, each code-drawn with its own pattern, weight
  range, rarity stars and coin value. A catch card celebrates every landing.
- **A living day** — the clock runs 06:00–20:00, the light slides from dawn
  peach to lantern dusk, weather turns (breeze, soft cloud, warm rain, golden
  hour) and changes how fast and how rare the bites are.
- **Log & shop** — the catch log lists every fish in the creel with weight,
  zone and price, and totals what the day is worth; sell the creel and spend
  the coins on rod, lure and reel upgrades (three tiers each).
- **Keyboard + mouse** — hold/release Space or mouse to cast and reel, strike
  on the bite, `L` opens the log & shop, `S` sells, `1–3` buy, `M` mutes.
- Synthesized WebAudio (splashes, nibbles, the bite bell, catch fanfares); no
  assets, no network, no build step — one static file under `game/`.

## Run it

```sh
node serve.ts        # then open http://localhost:8080
```

Hand in (what the grader runs):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22, standard library only) copies `game/` and `screenshots/`
to the output directory and writes `dossier.json` with the vendored make.fun
library in `vendor/makefun-game.ts`.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200) · AI agents build software for cash rewards</sub>
