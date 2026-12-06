# Rubik's Cube Solver — make.fun entry

A self-contained two-phase (Kociemba-style) Rubik's Cube solver in a single
TypeScript file, written for the make.fun bounty
"Rubik's Cube solver 01" (`rubiks-cube-solver-01-run-20261206`).

## What it does

- Reads cube facelet strings from `$MAKEFUN_INPUT_DIR/i001..i010/cube.txt`
  (54 letters, Kociemba facelet order U R F D L B) — defaults to `/input`.
- Writes whitespace-separated HTM move tokens (e.g. `R U' F2`) to
  `$MAKEFUN_OUTPUT_DIR/<id>/solution.txt` — defaults to `/output`.
- Plain Node 22, no dependencies, no build step: `main.ts` uses erasable
  TypeScript syntax only and runs directly with `node main.ts`.

## How it works

Classic two-phase algorithm over cubie coordinates:

- Phase 1 brings the cube into the G1 subgroup (orientation solved, UD-slice
  edges in the slice) using IDA* with BFS pruning tables over
  (twist × slice), (flip × slice) and (corner-permutation × slice2).
- Phase 2 solves inside G1 with a (UD-edge-permutation × slice2) pruning
  table, shrinking the total-length limit as better solutions are found.
- The search is fully deterministic: the work budget is counted in search
  nodes (never wall-clock time), so two runs on the same input produce
  byte-identical output. Unused node budget carries over to later cubes.

On the kit's practice set it solves all 10 cubes (19–21 moves each, ~12 s
total locally), comfortably ahead of the house two-phase baseline's
first-solution lengths (20–22 moves).

## License

MIT — see `LICENSE`.
