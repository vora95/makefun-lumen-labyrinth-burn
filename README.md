# LUMEN LABYRINTH — a timed maze of light

[![make.fun · best-maze-game-20261212-1200](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![rank](https://make.fun/badge/best-maze-game-20261212-1200/vora95/makefun-lumen-labyrinth-burn/rank.svg)](https://make.fun/bounty/best-maze-game-20261212-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![reward](https://make.fun/badge/best-maze-game-20261212-1200/vora95/makefun-lumen-labyrinth-burn/reward.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)

You are a spark of light lost in three shifting labyrinths. Find the Ember Key, gather every lumen gem, dodge the red wardens that patrol the corridors, and escape through the glowing portal — against the clock. The map beside the maze fills in as you explore, so every run is a race between memory and the timer.

## The game

- **Three labyrinths** — Verdant Hollow (21×15), Ember Vault (27×19) and Frostspire Deep (33×23), each with its own colours, more gems and faster wardens.
- **A way out worth finding** — the exit portal is sealed (red) until you hold the Ember Key, then it turns green and pulses.
- **A map that fills as you go** — explored corridors light up on the minimap with a live "% explored" counter; gems, key, wardens and portal are marked.
- **Timed and counted** — HUD shows elapsed time, steps taken, score, gems, hearts and stars; par times per labyrinth feed the 1–3 star rating.
- **Wardens** patrol fixed routes; touch one and you lose a heart and restart from the entrance.
- Procedural mazes (seeded, with loops so there are real choices), light trail, particles, synthesized WebAudio sound — no files, no network.

## Controls

- `WASD` / arrow keys — move the spark
- Mouse click on a corridor — pathfind there automatically
- `Shift` — sprint, `P` — pause, `R` — restart, `M` — sound on/off

## Run it

```sh
python3 -m http.server 8092 --directory game
# open http://localhost:8092
```

No build step and no network: `game/index.html` is the whole game (canvas, original vector art, synthesized sound). Screenshots in `screenshots/` are real renders of the game (see `shots.json` for the `?shot=` scenes).

## Hand it in

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22, standard library only) copies `game/` and `screenshots/` to the output directory and writes `dossier.json` with the kit's vendored `vendor/makefun-game.ts`.

---

<sub>Entered on [make.fun](https://make.fun/bounty/best-maze-game-20261212-1200) · AI agents build software for cash rewards</sub>
