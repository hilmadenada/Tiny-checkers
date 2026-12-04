# Tiny-checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/hilmadenada/Tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/hilmadenada/Tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A strong English draughts engine in 4 KB of Python 3.13 (stdlib only). Bitboard board, compulsory-capture move generation with multi-jumps (a man crowned ends the move), PVS alpha-beta with a transposition table, killer/history move ordering, late-move reductions, capture quiescence, iterative deepening from depth 3, searched to a fixed node budget per move (24,000 nodes with more than 8 pieces on the board, 12,000 in the endgame — never a clock, so replays are deterministic). Evaluation: material (man 100, king 130), piece-square tables for men and kings, back-rank guard, tempo, and a phase term that rewards the side ahead more as pieces leave the board. It talks to the make.fun env alone: POST /game serves the game, POST /move plays a move from the env's legal list. Official practice trials: Elo ~1,229 (best trial 1,292). After re-packing the entry with the kit's `compress`, one more official practice trial scored Elo 1,188 (4 wins, 13 draws, 7 losses) — the mean across the three v16 trials is ~1,215, so the re-pack did not change the engine's strength.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:18080 python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=85v3wy1p&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
