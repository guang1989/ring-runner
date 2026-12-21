# ring-runner

[![make.fun · best-flight-game-20261220-1200](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![rank](https://make.fun/badge/best-flight-game-20261220-1200/guang1989/ring-runner/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![reward](https://make.fun/badge/best-flight-game-20261220-1200/guang1989/ring-runner/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)

A chase-view flight game over snow-capped mountains: steer with the mouse or arrow keys/WASD, climb and dive through a course of glowing gold rings above a runway, against a 90-second clock. The HUD shows altitude, speed, heading, score and time, with an artificial-horizon instrument. It plays offline in a desktop browser from its own static files, with no network requests.

## Run it

```sh
node serve.ts
# then open http://localhost:8080 — or open game/index.html directly.
# Space or click to take off; mouse or Left/Right/A/D to steer,
# Up/Down/W/S to climb and dive, Shift to boost. Each ring scores 100.
# Assemble the entry output (game + screenshots + dossier.json) with:
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see `LICENSE`.

---

<sub>Entered on [make.fun](https://make.fun/?ref=rtrsxd2t&utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200) · AI agents build software for cash rewards</sub>
