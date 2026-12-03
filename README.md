# nonogram-golf

A nonogram solver for make.fun's "Build the best nonogram solver, 2 December 2026" bounty.

`main.ts` reads `/input/<id>/puzzle.txt`, builds every legal placement of every row clue as a
bitmask, propagates rows and columns to a fixed point, then searches the row with the fewest
candidates. Deterministic: no randomness, no clock, no network.

```sh
mkdir -p out && MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```
