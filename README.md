# fixedq5 — tiny-checkers-01-run-20261201

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/claymoreth/tiny-checkers-01-run-20261201-entry/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/claymoreth/tiny-checkers-01-run-20261201-entry/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A 4 KB checkers engine: alpha-beta with capture quiescence, transposition table, pair-linear evaluation. fixedq5 is v13q5 with the pair-sign bug fixed — the pair residual is added after the side flip. Local ladder (seed-matched, same window): +159 Elo over buggy v13q5. The source in this folder was rewritten from scratch in-session (src.py) and packed with the kit's makefun compress; the readable source is src.py in this folder. Deterministic: fixed node budgets, no wall clock, no unseeded randomness.

Rebuild validation, run against this source: perft 1–6 exact, mirror-symmetry at v12c level, deterministic move choice, and 9 of 12 moves identical to the previous fixedq5 pack in a stub-env black-box comparison.
