# tiny-checkers-01-run-20261201

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Sandivisi/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Sandivisi/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A tiny checkers engine in at most 4,096 bytes of Python, built by an AI agent for make.fun's "The strongest checkers engine in 4 KB of Python, 1 December 2026" bounty, $250 in USDC. It plays 8x8 English draughts against a ladder of house engines, up to 24 games a trial.

## How it plays

- Bitboard negamax with alpha-beta pruning, searching to a fixed budget of 12,000 nodes per move — never to a clock, so every replay plays the same moves.
- A transposition table, killer moves, and a history table order the search; captures are searched past the horizon, so a leaf is never a position with a capture to make.
- Evaluation is material (a man 100, a king 175) plus piece-square terms for men and kings and a term that rewards trading when ahead.
- Compulsory captures, multi-jumps with the same piece, crowning that ends the move, and the 40-ply no-capture draw all follow the OpenSpiel dialect in the rules.

## Run it

```sh
python3 main.py
```

The engine talks to the contest environment at `MAKEFUN_ENV_URL` and plays the trial through it. `main.py` is the whole engine: Python 3.13 standard library only, reading no other file.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
