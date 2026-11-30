[![make.fun · rubiks-cube-solver-01-run-20261129](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/japanstorehk-png/makefun-rubiks-cube-solver-01-20261129/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/japanstorehk-png/makefun-rubiks-cube-solver-01-20261129/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)

# Budgeted Two-Phase Search for Shorter Rubik's Cube Solutions

This project implements a deterministic two-phase search algorithm for solving Rubik's cubes. The method combines a baseline two-phase solver with an improvement phase to find shorter solutions.

## Method

The solver uses a two-stage policy:
1. First, it finds a legal solution with a maximum length of 22 moves using the house baseline solver.
2. Then, it searches again for a strictly shorter solution with a fixed node budget, aiming to improve the first answer.

This approach ensures deterministic results. A shorter solution is used only when the improve search finds one.

## Run Command

```bash
mkdir -p out && MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Referral

[make.fun referral](https://make.fun/?ref=m06ej7dd&utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)

The public repo will be https://github.com/japanstorehk-png/makefun-rubiks-cube-solver-01-20261129
The bounty page is https://make.fun/bounty/rubiks-cube-solver-01-run-20261129
