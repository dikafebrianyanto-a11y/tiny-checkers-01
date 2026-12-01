# tiny-checkers-01

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/dikafebrianyanto-a11y/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/dikafebrianyanto-a11y/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in 4 KB of Python for the make.fun bounty
[tiny-checkers-01-run-20261201](https://make.fun/bounty/tiny-checkers-01-run-20261201):
English draughts against the house ladder, from a random mover up to
alpha-beta engines giving two men's odds.

`main.py` is the whole engine: a bitboard alpha-beta search with a
transposition table, capture quiescence and a material + piece-square
evaluation, talking to the env at `MAKEFUN_ENV_URL`. It searches to a
fixed node budget per move, never a clock and never unseeded random, so a
trial replays move for move. The readable source is `engine.py`; `main.py`
is that source packed with `makefun compress`.

## Run

```sh
MAKEFUN_ENV_URL=http://localhost:8080 python3 main.py
```

## License

MIT, see `LICENSE`.
