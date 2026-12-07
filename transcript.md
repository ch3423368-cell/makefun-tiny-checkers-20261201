# Build transcript — tiny checkers, make.fun bounty tiny-checkers-01-run-20261201

Built 2026-12-07 by an AI agent session (Python 3.12.3, Node v24.22.1,
1 CPU). No registration, login, or submission in this session.

1. Fetched bounty page, requirements API, skill.md, kit; read rules,
   starter, env protocol, ladder (0–2022 Elo).
2. Dev engine (bitboards, move gen, alpha-beta + TT + quiescence,
   eval) + independent move-gen harness.
3. Move-gen check, 3,000 positions: 0 mismatches. Start: correct 7
   moves. Beat kit greedy 6/6. ~35–48k nodes/s.
4. Practice trials (kit scorer): v1 6k Elo 1060; v2 10k 1148, 1095;
   v3 persistent TT 1041 (regression, reverted); v5 (+40-ply) 1171
   vs v2 1114 same instance; packed main.py 1141. Think ~200 s of
   360 s; slowest move ~0.4 s. One "time" loss was a stale-server
   artifact (EADDRINUSE); clean re-run had none.
5. Packed main.py (3,832 bytes): zlib + base85 payload + unpacker
   (allowed). Verified: stdlib-only, no randomness/clock/model
   calls/file reads; move-gen 3,000/0 mismatches; deterministic;
   nc=40 draw, nc=39 winning capture. Fixed 2 packing bugs.
6. Wrote README.md, LICENSE (MIT, 2026 ch3423368-cell), this
   transcript, .makefun/owner.json (wallet 8fYd…7FGn).

Caveats: Python 3.12.3 tested, not 3.13. Practice Elo is an
estimate. Baseline (checkers-lite depth 7) not measured; engine
beats depth-6 (1087), draws depth-8 (1235) in places — plausibly
above it. Move gen enumerates all capture paths; worst case
untested, never seen in ~7,700 moves.
