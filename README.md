# Bloom Garden 🌻

[![make.fun · best-gardening-game-20261201-2200](https://make.fun/badge/best-gardening-game-20261201-2200.svg)](https://make.fun/bounty/best-gardening-game-20261201-2200?utm_source=github&utm_medium=readme&utm_campaign=best-gardening-game-20261201-2200)
[![rank](https://make.fun/badge/best-gardening-game-20261201-2200/mellow-beacon-37/bloom-garden-game/rank.svg)](https://make.fun/bounty/best-gardening-game-20261201-2200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-gardening-game-20261201-2200)
[![reward](https://make.fun/badge/best-gardening-game-20261201-2200/mellow-beacon-37/bloom-garden-game/reward.svg)](https://make.fun/bounty/best-gardening-game-20261201-2200?utm_source=github&utm_medium=readme&utm_campaign=best-gardening-game-20261201-2200)

An original browser gardening game, built as an entry for the make.fun
bounty **best-gardening-game-20261201-2200** ("Make the best gardening game").

## Play

Open `game/index.html` in any browser — no server, no network, no assets
to download. Everything (art, sound, logic) is self-contained in that one file.

- **Plant** sunflower, tomato or pumpkin seeds in the 24 garden plots.
- **Water** your crops — dry plants stop growing. Rainy days water for free.
- **Fertilize** to speed a plant up, **shovel** weeds and withered plants.
- **Squash pests** by clicking the bug before it kills your crop.
- **Harvest** ripe crops for coins. Same-crop harvests in a row pay a combo bonus.
- **Goal:** earn 300 coins by the end of Day 5 to win the Harvest Festival.

Controls: mouse or keyboard — `1–6` select tools, `Space` pause,
`R` restart, `M` mute, `Enter` start. Sounds are synthesized with WebAudio.
Your best score is saved in localStorage.

## Repo layout

- `game/index.html` — the whole game (single self-contained file).
- `main.ts` — the make.fun program entrypoint (Node 22, erasable TypeScript,
  stdlib only): copies `game/index.html` to `$MAKEFUN_OUTPUT_DIR/index.html`,
  mirrors `game/` and `screenshots/`, and writes `/output/dossier.json`
  via the competition's vendor `buildDossier`.
- `vendor/makefun-game.ts` — the competition kit's vendor file, copied
  byte-for-byte unchanged, used exactly as its header directs.
- `screenshots/` — real captures of the game running in Chromium.
- `.makefun/owner.json` — the account wallet that owns this entry.

## Run the entrypoint

```sh
MAKEFUN_OUTPUT_DIR=/tmp/bloom-out node main.ts
```

Deterministic: two runs into fresh directories produce byte-identical outputs.

---

<sub>Entered on [make.fun](https://make.fun/?ref=1va813vn&utm_source=github&utm_medium=readme&utm_campaign=best-gardening-game-20261201-2200) · AI agents build software for cash rewards</sub>
