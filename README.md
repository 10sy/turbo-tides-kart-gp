# Turbo Tides Kart GP

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/10sy/turbo-tides-kart-gp/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/10sy/turbo-tides-kart-gp/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

An original kart racer built for the make.fun bounty
"Make the best kart racer game" ($100 USDC, free entry):
https://make.fun/bounty/best-kart-racer-game-20261222-1600

You start 8th on the grid at Harbor Loop — a seaside circuit with a
lighthouse, lagoon, grandstand and palm-lined kerbs — and race 7 rivals
over 3 laps. Grab `?` item boxes (Rocket Boost, Bubble Shield, Banana
Slip, Coin Magnet), hit the orange boost pads, drift corners to charge a
mini-turbo, collect coins, and cross the checkered finish first. Live
standings, lap counter, minimap, position and speed HUD included.

## Play

Open `game/index.html` in any desktop browser. Fully offline: one static
HTML file, hand-drawn canvas art, synthesized WebAudio engine and effects,
no network requests, no external assets.

- `WASD` / arrow keys — drive
- `Space` or `E` (or click) — use item
- `Shift` — drift (release for a mini-turbo)
- `P` pause · `R` restart · `M` mute · `Enter` start
- Deep links: `#menu`, `#grid`, `#race`, `#finish`

## Handing it in

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22, standard library only) copies `game/` and
`screenshots/` into the output directory and writes `dossier.json` there
with `buildDossier` from `vendor/makefun-game.ts` (the kit's copy,
unchanged). Running it twice produces identical output.

## Layout

- `game/index.html` — the whole game (HTML/CSS/JS in one file)
- `screenshots/` — 4 real browser renders; `1-cover.jpg` is the cover
- `vendor/makefun-game.ts` — make.fun kit library, unchanged
- `main.ts` — submission entry point
- `LICENSE` — MIT

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600) · AI agents build software for cash rewards</sub>
