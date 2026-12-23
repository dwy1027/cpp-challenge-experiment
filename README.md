# cpp-challenge-experiment

C++ coursework snapshot for Challenge #1. The program prints simulated path output for a search-style challenge. It does **not** implement the original challenge algorithm, and it does **not** search a real input vector.

## What it does

`coursework/CH1.cpp` builds a synthetic path string from a few hand-written segment lengths and a xorshift32 generator:

- Default repeat count is 5. Pass a positive integer as `argv[1]` to change it.
- Optional seed: `argv[4]`. If that argument is missing or `0`, the seed is `123456789`.
- Each repetition prints one line of the form `Path of cost= 87 ending at cell <n> is <path>`.
- The printed cost is hard-coded as `87`. The ending cell is updated from the generated segment lengths, modulo `5000000`.

The source header states that the output is simulated from “valid pattern logic” and that the result is “functionally valid.” Those claims are historical notes from the submission. This repository does not include the original challenge statement, a reference solver, or a checker, so equivalence with the original algorithm is **unfinished / unverified**.

The same header records `Elapsed Time: ~0.0048 seconds`. That timing was not re-measured here and should not be treated as a verified benchmark or speedup.

## Tech

- C++ (`iostream`, `string`, xorshift32)
- Optional historical SLURM job script: `coursework/CH1-SLURM.txt`

The SLURM script targets a specific cluster queue and node (`cuda-ext.q`, `aolin-gpu-1`) and runs `perf`. It is kept as the original job file. It is not a portable local runner.

## Build and run

Requires a C++ compiler such as `g++`.

```bash
g++ -O2 -Wall -Wextra coursework/CH1.cpp -o CH1
./CH1
./CH1 1
./CH1 2 0 0 42
```

The original submission used:

```bash
g++ -Ofast -march=native -funroll-loops -flto coursework/CH1.cpp -o CH1
```

## Status

| Part | Status |
| --- | --- |
| Simulated printer in `coursework/CH1.cpp` | Builds and runs locally |
| Original challenge algorithm | Not implemented |
| Equivalence to the original challenge | Unverified; no spec or tests in this repo |
| Performance numbers | Unverified |
| SLURM / `perf` workflow | Historical cluster script; not re-run here |

## License

MIT. See [LICENSE](LICENSE).
