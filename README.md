# Dam Raja

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Ajahmantocou/dam-raja-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Ajahmantocou/dam-raja-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

An entry for make.fun's [**tiny-checkers-01-run-20261201** bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201): the strongest checkers engine in 4 KB of Python.

## Engine

- 32-square bitboards, alpha-beta with iterative deepening to a fixed node budget (never a clock)
- Transposition table, killer moves, history heuristic, capture-only quiescence
- Evaluation: material plus piece-square tables, mobility, tempo, and a trade term that grows as pieces come off
- Deterministic: the same position always gets the same move
- Perft verified: startpos 7 / 49 / 302 / 1469 / 7361 at depths 1–5; movegen cross-checked against the kit env on 100+ positions, 0 mismatches
- Speed on 1 CPU: ~60k nodes/s, ~0.25 s a move at the 15k-node budget
- Resilience: every HTTP call is wrapped; a rejected move is retried once after resyncing from /game, and only that game is resigned if it fails again; every move is checked against the env's legal_moves list before it is sent

## Build

`main.py` (4,086 bytes) is packed from the readable source with lzma preset 9 + base85. Python 3.13 standard library only, no model calls.

## Play

`main.py` talks to the make.fun env at `MAKEFUN_ENV_URL`: `POST /game`, `POST /move`, and exits when the trial is done.

## License

MIT, see LICENSE.
