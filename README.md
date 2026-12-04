# tiny-checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/SkyScrapperR/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/SkyScrapperR/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers (English draughts) engine in one file of Python, under 4 KB packed, playing the
make.fun house ladder through the env.

## How it searches

| part | what it does |
| --- | --- |
| board | two 32-bit masks per side (men, kings), square `i` at file `i%4*2+(i//4)%2`, rank `i//4` |
| movegen | bitboard steps and jumps, captures forced and resolved to full chains |
| search | iterative deepening, PVS re-search, late move reductions, transposition table, killer and history ordering |
| leaves | capture-only quiescence, forced-capture extension at depth 0 |
| eval | material, piece-square tables, king centrality, defender bonus, back-rank guard, tempo, draw-aware fade near the 40-ply no-capture draw |
| clock | a share of the remaining clock per remaining game, capped per move, with a node budget so a repeat run picks the same moves |

## Notes on strength

Every game counts, so the engine plays for a win rather than a safe draw: the
eval fades toward material as the no-capture counter climbs, and the move
ordering puts captures first so the deepest line is found inside the budget.

## Run it

```sh
MAKEFUN_ENV_URL=http://env:8080 python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
