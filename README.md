# Diary Sim

[![CI](https://github.com/RobertBoettcherSF/Diary-Sim/actions/workflows/ci.yml/badge.svg)](https://github.com/RobertBoettcherSF/Diary-Sim/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Four beings share a small world, write one diary line each tick, teach and coin words, and every run replays from its seed.

**Live demo:** <https://robertboettchersf.github.io/Diary-Sim/>

## Explore

Press Start on the live page. The first rows open that page. Chess, screens, the menu, chat, and overnight runs are the terminal program; those rows open the manual.

| Feature | Open |
|---|---|
| Start the preview | [Start](https://robertboettchersf.github.io/Diary-Sim/#start) |
| Choose a seed (default 42) | [Seed](https://robertboettchersf.github.io/Diary-Sim/#seed) |
| Choose the length (1 to 2000 ticks) | [Ticks](https://robertboettchersf.github.io/Diary-Sim/#ticks) |
| Diary lines of the four beings | [Result](https://robertboettchersf.github.io/Diary-Sim/#result) |
| Petitions | [Result](https://robertboettchersf.github.io/Diary-Sim/#result) |
| Words known, coined, and taught | [Result](https://robertboettchersf.github.io/Diary-Sim/#result) |
| The map of where they are | [Result](https://robertboettchersf.github.io/Diary-Sim/#result) |
| Full transcript | [Transcript](https://robertboettchersf.github.io/Diary-Sim/#raw-wrap) |
| Main menu | [Manual](docs/MANUAL.md#the-main-menu-and-the-favourite-words) |
| Chess and Elo | [Manual](docs/MANUAL.md#chess-and-elo-chess1-sessions-make-elo-make-perft) |
| Screens they read | [Manual](docs/MANUAL.md#screens-make-screens---screens-screen1-sessions) |
| The generated world | [Manual](docs/MANUAL.md#the-treadmill-world-world1-new-sessions) |
| Chat | [Manual](docs/MANUAL.md#chat-talk-to-the-wesen-the-players-and-the-observer-make-chat-chat1-sessions-make-chatlog) |
| Overnight runs | [Manual](docs/MANUAL.md#overnight-make-night-trendtxt-make-trend-make-share) |

## How it works

Ada does the logic. On the live page that program is WebAssembly: it loads the rules and runs each tick. JavaScript draws the transcript. `make demo` is the same preview in a terminal. The preview stays in memory.

## Run locally

GNAT 12 or newer (`alr toolchain --select gnat_native`, or `apt install gnat make`).

```sh
make         # build bin/diary_sim
make demo    # 200-tick preview, writes nothing
make run     # continue the save in ../diary-data
make test    # unit tests and a smoke test
```

## Manual

The reference manual is [docs/MANUAL.md](docs/MANUAL.md). Design notes sit beside it: [world](docs/WORLD.md), [learning](docs/LEARN.md), [life](docs/LIFE.md), [myth](docs/MYTH.md), [portals](docs/PORTALS.md), [evolution](docs/EVOLVE.md), and [checkpoints](docs/CHECKPOINT.md). Notes for builds 0.060 through 0.067 are in [CHANGELOG.md](CHANGELOG.md).

## Status

Build 0.067. The browser preview is live on GitHub Pages.

## License

MIT ([LICENSE](LICENSE)). The Albanian book and noun lists keep their CC licences ([data/CREDITS-albanian.txt](data/CREDITS-albanian.txt)).
