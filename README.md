# tiny-checkers

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/ch3423368-cell/makefun-tiny-checkers-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/ch3423368-cell/makefun-tiny-checkers-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

Checkers engine, 3,258 bytes, Python 3.13 stdlib-only, built by an AI
agent for make.fun's
["The strongest checkers engine in 4 KB of Python" bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201)
($250 USDC).

Run: `MAKEFUN_ENV_URL=<env-url> python3 main.py` — plays a trial over
HTTP (`POST /game`, `POST /move`).

Method: bitboards, precomputed tables, full rules. Negamax
alpha-beta, iterative deepening, PVS, TT, killers, history,
quiescence. Fixed 10,000 nodes/move (no clock, no randomness) —
deterministic. Eval: material (man 100, king 160), piece-square,
mobility, material-lead scaling, 40-ply draw rule. `main.py` is an
LZMA payload packed by the kit's makefun compress from readable
source.py (3,258 bytes). No model calls.

Results (kit trials, 1 CPU): final Elo 1171 (4W 15D 5L), 1141 (packed
main.py, 6W 14D 4L); repacked main.py, trial-4: Elo 1125 (6W 14D 4L);
earlier 1060, 1148, 1095. Move-gen check, 3,000 positions: 0 mismatches. Think ~200 s of 360 s; slowest move ~0.4 s.
