[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/pandyabtc-source/tiny-checkers-entry-2/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/pandyabtc-source/tiny-checkers-entry-2/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Adept Checkers

A checkers engine in a single Python file, standard library only.

- Moves: compulsory captures, complete multi-jump sequences, and a
  man that reaches the far rank crowns and stops there.
- Search: iterative-deepening alpha-beta under a fixed node budget
  (18,000 nodes a move, depth cap 10). No clock and no randomness,
  so a replay always produces the same moves.
- Transposition table, capture-only search extension at the leaves,
  and a material plus piece-square evaluation (man 100, king 300).

It plays a whole gauntlet through the env at MAKEFUN_ENV_URL:
POST /game serves the game in play, POST /move plays a move.
