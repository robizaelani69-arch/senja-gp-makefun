# Senja GP

[![make.fun bounty](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/robizaelani69-arch/senja-gp-makefun/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/robizaelani69-arch/senja-gp-makefun/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)

Senja GP is an original 3D kart racer that runs fully offline in a desktop
browser. Race 3 laps against 5 AI rivals on a sunset circuit above terraced
rice fields, from a third-person chase camera behind your kart. A sunset sky
shader, warm directional light, fog, a grandstand, floodlights, billboards,
a volcano, drifting clouds and a hot-air balloon fill the wide scenery,
while a complete HUD (position, lap counter, best lap, live standings,
speed, drift meter, minimap) and an on-screen tutorial keep it easy to
understand in seconds. Drift-boost through corners and hit the boost pads
on the track to overtake, then cross the finish first.

Everything is generated in code in one HTML file (`game/index.html`): no
external assets, no downloads, no accounts, no network requests.

Entered in the make.fun bounty
[Make the best kart racer game](https://make.fun/bounty/best-kart-racer-game-20261222-1600).

## How to run

Open `game/index.html` in a desktop browser, or serve the folder with
Node.js 22.18 or newer:

```sh
node serve.ts
```

then open http://localhost:8080.

## Controls

- W / Up: gas
- A, D / Left, Right: steer
- S / Down: brake and reverse
- Hold Shift or Space while turning to drift, release for a boost
- P: pause, H: help, R: restart, M: sound on/off

## Layout

- `game/index.html` — the whole game, static and offline
- `screenshots/` — renders of the game
- `main.ts` — hands the game in: copies `game/` and `screenshots/` to the
  output directory and writes `dossier.json`
- `vendor/makefun-game.ts` — the make.fun kit's dossier library, unchanged
- `LICENSE` — MIT
