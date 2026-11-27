# PNG Squeeze — build transcript

Competition: **png-squeeze-01-run-20261127** ($100, 50 places), deadline
Sun 29 Nov 2026 12:00 WIB.
Concept: Gemini Argon (gemini-4-argon-high) via LMArena — plan summary
only (the arena chat's full code listing was never opened or copied;
every line below is written fresh in this session).

## Round 1 — fresh build (27 Nov 2026)

Built from scratch in this session. The kit's RULES.txt was read first
for the exact contract, then the baseline's CLI shape, the practice set,
the generator's themes and the scale compressor were studied
(read-only); no baseline code was copied.

Files written in this round:

- `main.ts` — the whole encoder, stdlib only (decode, analyse, colour
  forms, filter candidates incl. brute force, zlib sweep, block
  splitting, PNG writer, pixel-exact self-check + Paeth fallback)
- `README.md`, `.makefun/owner.json`, `LICENSE` (MIT)
- `bench.mjs` — dev-only, kept outside the repo: runs the baseline and
  this entry on the 8 practice images, verifies bit-exact RGBA on every
  output, prints per-image baseline vs bot bytes + % saved + wall time

Design notes (from the plan, implemented here):

- Colour-type reduction per theme: flat (≤256 colours) → palette type 3
  at bit depth 8 (the checker rejects any other depth, so the plan's
  1/2/4-bit palette idea was dropped); grey → type 0/4; rich opaque →
  type 2; alpha → type 6 (or type 2/0 + tRNS key when a single fully
  transparent value covers every non-opaque pixel).
- Palette ordering: transparent entries first (tRNS truncates), then by
  count (frequency) or by luminance — both tried, smallest kept.
- Filters: 8 candidates (5 fixed, minsum, fewest-pairs, brute force by
  zlib level 4 with a 32 KiB dictionary), screened at level 1, level 6
  on the top 3, then a 6-way zlib sweep on the winner.
- Tier 2 block splitting: boundaries at the largest jumps of a smoothed
  per-row distinct-byte proxy; slices deflated raw with dictionary
  chaining and spliced (BFINAL cleared on non-final slices) into one
  zlib stream.
- Determinism: no wall clock, no randomness — the plan's per-image
  time deadlines were dropped because RULES.txt forbids clock-based
  decisions (two runs must be byte-identical). Work budgets are fixed
  counts instead.
- Never deletes the output dir itself (Flight Game run_completes
  lesson: /output is a Docker bind-mount in the grader).

## Round 2 — test, debug, fix (27 Nov 2026)

First bench (round 1): mean 479 points, wall 55.7 s — barely above the
house baseline (~420) and dangerously close to the 60 s wall. Two bugs:

1. **Tier 2 block splitting by splicing raw-deflate slices was
   invalid.** A non-final slice's stream ends mid-byte with padding
   bits, so the next slice's block header lands at the wrong bit offset
   and inflate fails with "invalid stored block lengths". The
   pixel-exact self-check caught it on flat images (palette IDAT 12,083
   bytes was valid in isolation but the spliced stream was not) and fell
   back to fixed-Paeth RGBA — which is why flat images scored like the
   baseline. Fix: Tier 2 splicing removed entirely; block splitting is
   redone by the Tier 3 optimal parser's own bit writer (round 3).
2. **Level-1 screening mis-ranked candidates.** On i003 (alpha) it
   dropped the Paeth candidate out of the top 3, so the entry came out
   worse than the fixed-Paeth baseline. Fix: screen every candidate at
   level 6 directly; fixed1/fixed3 restored to the channel list.
   Also: the palette candidate list dropped "pairs"/"brute" but the
   code still indexed them — guarded with `index >= 0` checks.
   (Note: one round-2 cleanup was done with a shell one-liner that cut
   the wrong span and duplicated the file's tail; repaired with the
   edit tool. All shipped lines come from write/edit calls.)

Second bench (Tier 1 only, after fixes): mean **697.5 points**
(score 697,535), total 563,403 bytes vs baseline 708,151 (20.4%
saved), wall **~9.7 s**, all 8 lossless, all deterministic.
Per image: i001 718.4, i002 670.4, i003 665.0, i004 692.4, i005 742.3,
i006 689.9, i007 701.9, i008 700.1. Weak spots are rich (i002) and
alpha (i003) — the Tier 3 optimal parser is the remaining lever.

## Round 3 — Tier 3 optimal-parse deflate: built, measured, DISABLED (27 Nov 2026)

Implemented in full (~450 lines): bit writer, length-limited Huffman
(heap build + canonical codes, fixed-Huffman fallback over 15 bits),
greedy lazy LZ77 with hash chains (cap 32, good-enough early exit),
dynamic/fixed block emission with RLE code-length coding, block
splitting at entropy jumps, zlib wrap. Two real bugs caught while
writing it: the pre-built hash chain had to skip candidates at or
after the current position (a match may only reach backwards), and
distance extra values need 13 bits, not 5 (separate arrays, not
packed). Syntax-checked and run on i001 + i003: outputs were valid
and pixel-exact — but Tier 3 saved 12 bytes on i001 and nothing on
i003, i.e. greedy-lazy only matches zlib level 9, and it cost ~28 s
per RGBA image (profiled: 7.7 s for the greedy pass alone on 3.7 MB).
## Round 4 — final fixes (27 Nov 2026)

Two more measured fixes, then the final bench:

1. **Sweep the top TWO candidates, not one.** Level-6 and level-9
   rankings flip (on i003 brute wins at level 6 but Paeth wins at
   level 9). `pickBest` now runs the sweep on the top 2 by level 6.
2. **memLevel 8 beats memLevel 9 on these screenshots.** Measured:
   i003 Paeth L9/m8 = 107,240 vs L9/m9 = 108,969 — the house baseline
   uses the default memLevel 8, and my sweep had no m8 combo at level
   9. Sweep is now L9/m8, L9/m8 FILTERED, L9/m9, L8/m8.

Final bench (practice set, 2 runs): mean **703.8 points** (score
703,780), total 557,992 bytes vs baseline 708,151 (21.2% saved),
wall **~15.2 s** (limit 60 s), all 8 lossless, all deterministic.
Per image: i001 718.4 (12,496), i002 705.5 (51,852), i003 675.1
(106,527), i004 696.3 (105,605), i005 742.3 (16,552), i006 690.7
(178,606), i007 701.9 (60,890), i008 700.1 (25,464). The entry beats
the house baseline (~420 mean) on every instance. The reference
(~760–790) stays out of reach: its edge is forward-DP optimal-parse
deflate, not feasible in JS inside the wall (see round 3).
