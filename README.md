# PNG Squeeze — Lossless Screenshot Re-encoder

[![make.fun](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![Rank](https://make.fun/badge/png-squeeze-01-run-20261127/idinlabs-dev/makefun-png-squeeze/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![Reward](https://make.fun/badge/png-squeeze-01-run-20261127/idinlabs-dev/makefun-png-squeeze/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

Entry for the [PNG Squeeze](https://make.fun/bounty/png-squeeze-01-run-20261127) bounty on make.fun.

## The idea

A lossless PNG re-encoder for drawn 1280×720 screenshots, in one
self-contained `main.ts` (Node 22, stdlib only). For each of the 8
instances it:

1. **Decodes** the input PNG to canonical RGBA (every pixel's R, G, B
   and A — including fully transparent pixels' colours — preserved
   exactly).
2. **Reduces the colour type**: ≤256 colours → palette (type 3, 8-bit
   indices, transparent entries first so tRNS stays short); grey →
   type 0 (or type 4 with alpha); a single fully-transparent value
   with no opaque use → type 0/2 with a tRNS key instead of an alpha
   channel; otherwise RGB (type 2) or RGBA (type 6).
3. **Chooses filters per row** from eight candidates — five fixed
   filters, minimum-sum, fewest-distinct-pairs, and brute force (each
   row's five trials weighed by zlib level 4 after the previous 32 KiB)
   — screened at zlib level 1, then level 6 on the top 3.
4. **Compresses** the winner with a zlib sweep (levels 8/9 × memLevels
   8/9 × DEFAULT/FILTERED/RLE), then tries adaptive block splitting
   (2/3/4-way at the largest entropy jumps, dictionary-chained slices
   spliced into one zlib stream) and keeps the smallest.
5. **Self-checks**: every output is decoded back and compared
   pixel-for-pixel before it is written; a mismatch falls back to a
   plain fixed-Paeth RGBA encoding.

The run is fully deterministic — no wall clock, no randomness, no
network — so two executions produce byte-identical outputs. It never
deletes the output directory itself (it only creates `/output/<id>/`
subdirectories).

## Usage

```sh
node main.ts
# or, with explicit directories:
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Layout

- `main.ts` — the whole encoder (decode, analyse, forms, filters,
  deflate sweep, block splitting, PNG writer, self-check)
- `bench.mjs` — not shipped; kept outside the repo for development
