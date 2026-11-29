[![bounty](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/kongkong070/rubiks-cube-solver-01-run-20261129/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/kongkong070/rubiks-cube-solver-01-run-20261129/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129)

# Rubik's Cube Solver

A fast two-phase Rubik's cube solver written from scratch in a single
`main.ts` (Node 22, no dependencies, no network, no clock reads).

## Method

Kociemba's two-phase algorithm, implemented from the cubie model up:

- **Coordinates**: corner twist (2187), edge flip (2048), middle-slice
  positions (495) for phase 1; corner permutation (40320), UD-edge
  permutation (40320) and slice permutation (24) for phase 2.
- **Pruning tables**: all three phase-1 pairs (slice×twist, slice×flip,
  twist×flip) and both phase-2 pairs (corner-perm×slice-perm,
  edge-perm×slice-perm), built at startup by breadth-first search from the
  solved cube.
- **Search**: iterative deepening over total length. A first solution is
  found at length 21 (else 22), then shorter lengths are tried downward
  until the first length that fails within its node budget. Every bound is
  a deterministic node count, never the wall clock, so two runs write
  byte-identical answers.
- **Guard**: every solution is replayed on its cube (`validate()`) before
  it is written; a failed validation triggers one retry at a larger budget.

## Results (practice set, kit scorer)

- **Score 686,322 / 1,000,000** (house baseline two-phase 1.0.0: 564,967)
- All 10 instances answered; solution lengths 16, 20, 19, 20, 18, 19, 20,
  19, 19, 20 moves (par 14–16)
- Runtime ~33s for the whole set (limit 60s); two runs byte-identical

## Run

```sh
node main.ts            # reads /input/<id>/cube.txt, writes /output/<id>/solution.txt
```
