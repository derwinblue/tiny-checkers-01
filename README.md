# tiny-checkers-01

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/derwinblue/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/derwinblue/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

The strongest checkers engine in 4 KB of Python — an entry for the
[make.fun](https://make.fun) competition `tiny-checkers-01-run-20261201`.

`main.py` is a single-file 8x8 English checkers (draughts) engine, at most
4,096 bytes: bitboard negamax with alpha-beta pruning, a transposition
table, killer/history move ordering, and quiescence through forced
captures. It searches to a fixed node budget per move (never a clock), so
replays reproduce its moves exactly. The node budget adapts to the game
phase — more nodes in the middlegame, where tactics are densest.

It talks to the make.fun env at `MAKEFUN_ENV_URL` (`/game`, `/move`) and
exits when the trial is over.

## License

MIT — see `LICENSE`.
