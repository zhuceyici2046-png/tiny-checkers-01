# tiny-checkers-01

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/zhuceyici2046-png/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/zhuceyici2046-png/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A tiny checkers engine in 4 KB of Python: negamax alpha-beta with capture-only quiescence, a deterministic fixed node budget, and a transposition table. It plays the house gauntlet through the make.fun env, one game after another.

## Engine

- **Board:** 32 dark squares with full legal move generation — mandatory captures, multi-jumps, crowning ends the move, kings in all four diagonal directions.
- **Search:** negamax alpha-beta with capture-only quiescence (extended to crowning quiet moves), iterative deepening to a fixed 40,000-node budget. The budget is fixed and there is no clock or randomness, so the engine is fully deterministic.
- **Ordering and memory:** transposition table with deterministic Zobrist keys, killer moves and history heuristic; captures first.
- **Evaluation:** material (man 100, king 200) plus piece-square terms for advancement, centre and back-rank guard.
- **Correctness:** move generation matches an independently written brute-force generator on 4,245 positions with 0 mismatches, and agrees with the env's served legal moves on ~3,900 positions across three full practice trials, with 0 illegal moves and 0 crashes.
- **Strength:** about 1,200 Elo in local practice trials against the house ladder (1,103 / 1,169 / 1,226 across three trials, scored with the kit's own scorer).

## Run it

Start the gauntlet environment, then point the engine at it with `MAKEFUN_ENV_URL`:

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py
```

`main.py` is the whole engine (3,327 bytes, packed with the kit's own `makefun compress` from the readable `source.py`).

---

<sub>Entered on [make.fun](https://make.fun/?ref=dn6vattq&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
