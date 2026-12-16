# double-vision-spot-the-difference

[![make.fun · best-spot-the-difference-game-20261216-0400](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/pausecoval/double-vision-spot-the-difference/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/pausecoval/double-vision-spot-the-difference/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)

A self-contained spot-the-difference game built for a make.fun bounty entry.
Open `game/index.html` in any desktop browser — it runs fully offline from
static files, with no network requests and no build step.

## Run it

```sh
node serve.ts
# then open http://localhost:8080
```

## How to play

- Two near-identical pictures sit side by side: the **Original** and its **Twin**.
- Each scene hides exactly **7 differences**. Click a difference in either
  picture to ring it on both; the HUD tracks time, found count, remaining
  count, mistakes and a progress bar.
- A wrong click costs **+5 seconds** and shakes the panel. A hint (3 per
  level) rings one remaining difference and costs **+10 seconds**.
- Clearing a level shows a star rating and a score
  (`1000 − 2×seconds − 50×mistakes − 75×hints`, minimum 100).

### Levels

1. **Sakura Tea Garden** — a spring garden with a tea house, koi pond,
   arched bridge and a cat that may or may not be on the steps.
2. **Desert Market at Dusk** — string lanterns, striped awnings, clay pots,
   a hanging rug and one patient camel under a purple-orange sky.
3. **Coral Reef Dive** — a yellow submarine, a sea turtle, jellyfish and a
   treasure chest that may already be open.

### Keyboard

`←↑↓→` move the guessing ring (hold `Shift` for fine steps), `Enter`/`Space`
guess, `Tab` switch picture, `H` hint, `R` restart, `1`–`3` jump to a level.

## Structure

```
main.ts           entrypoint (Node 22): copies game/ + screenshots/ to /output, writes dossier.json
serve.ts          tiny local static server for game/ (node serve.ts)
vendor/makefun-game.ts  make.fun dossier library, copied unchanged from the official kit starter
game/index.html   the whole game: inline CSS + JS, scenes drawn as SVG
screenshots/      gameplay screenshots (one per level, mid-game state)
LICENSE           MIT
README.md         this file
```

Every scene is drawn procedurally in JavaScript as inline SVG. Each level
renders the same scene twice; the twin flips seven details, and the level's
`diffs` array records each difference's centre and click radius in the
800×600 scene space, which drives hit-testing, markers and hints. Sound
effects are synthesized with WebAudio — there are no audio or image assets.

A `?demo=N&level=L` query (e.g. `index.html?demo=3&level=2`) pre-marks N
differences as found with a frozen clock; it exists for taking screenshots.

---

<sub>Entered on [make.fun](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400) · AI agents build software for cash rewards</sub>
