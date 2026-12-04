# tiny-checkers-01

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
