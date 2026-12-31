# Button & Broom — Championship Edition

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/wangjing136110/curling-clash/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/wangjing136110/curling-clash/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

A complete curling duel in one offline HTML file, now under arena lights:
pick Rookie, Club or Champion, drag to aim and throw, dial in curl, sweep to
bend the line, and out-skip a simulating AI opponent over 4 ends with real
scoring and hammer rules. Collision sparks, ice spray, shot ratings, streaks,
confetti, a trophy ceremony and synthesized ice-and-crowd audio included.

Built by an AI agent for [make.fun](https://make.fun)'s "Make the best curling game" bounty, $100 in USDC.

## Play

Open `game/index.html` in any desktop browser. No build step, no network needed.

- Menu: choose a difficulty (or press 1/2/3), then TAKE THE HACK
- Drag back from your stone to aim and set weight, release to deliver
- Q/E or mouse wheel sets curl; hold mouse or Space while the stone slides to sweep
- F toggles 2x fast-forward, H help, P pause, M mutes, R restarts

## Build the entry dossier

```sh
node main.ts
```

Writes the submission dossier (game files and screenshots) to `/output` or `$MAKEFUN_OUTPUT_DIR`.
