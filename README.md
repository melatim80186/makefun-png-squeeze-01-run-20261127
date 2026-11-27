# png-squeeze-01-run-20261127

[![png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/competitions/png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/melatim80186/makefun-png-squeeze-01-run-20261127/rank.svg)](https://make.fun/competitions/png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/melatim80186/makefun-png-squeeze-01-run-20261127/reward.svg)](https://make.fun/competitions/png-squeeze-01-run-20261127)

Squeeze screenshots into the smallest PNG, losslessly — a make.fun entry for
["Squeeze screenshots into the smallest PNG, 27 November 2026"](https://make.fun/competitions/png-squeeze-01-run-20261127)
($100, top 50 share it).

One program, `main.ts` at the repo root (Node 22, no dependencies), answers a
whole set of 8 screenshots (1280x720 RGBA) in one run: it decodes each input,
screens PNG forms (palette / grey / RGB / RGBA, with a tRNS key where one
exists) and per-row filters, then encodes the winner's filtered data twice —
with a pure-JS optimal-parse DEFLATE encoder and with a segmented zlib
encoder — and keeps the smaller verified stream. Every stream is
inflate-verified before it is written; on any failure the entry falls back to
plain zlib, and ultimately to a verbatim copy of the input, so every instance
is always answered. Deterministic: no clock, no randomness, no environment
variation — two runs write byte-identical outputs.

Practice-set result (kit `grade-local`, `--driver process`): **score 718,931**,
8/8 answered, L1 regrade reproduced byte for byte; wall ~18 s of the 60 s
budget. House baseline fixed-paeth 1.0.0 scores ~420,400 on the same set.

## How it works

- **Forms.** At most 256 colours → palette (transparent entries first, then
  by count, plus a luminance-order variant); all grey → type 0/4; otherwise
  type 2/6, with a single fully-transparent value keyed by tRNS when one
  exists. Fully transparent pixels keep their exact RGB — the checker scores
  those too.
- **Filters.** Each form is screened at zlib level 6 over fixed filters
  (0/1/2/4) and the per-row minimum-sum and fewest-pairs heuristics; the
  smallest (stream + PLTE/tRNS chunk bytes) wins. Brute-force filter search
  is skipped: it costs seconds an image and measured ~0 gain.
- **zoplite.** Optimal-parse DEFLATE over 3-byte hash chains (window 32 KiB,
  128 candidates, close-match band ≤ 512), two DP passes (fixed-Huffman
  costs, then true tree costs), pruned match lengths, 128 KiB blocks,
  dynamic Huffman trees with iterative frequency scaling for the length
  limit (the classic overflow redistribution emits oversubscribed codes)
  and an exact Kraft-sum check on every tree.
- **Segmented zlib.** A streaming raw deflate at level 9 cut into ~256 KiB
  row-aligned segments by `Z_SYNC_FLUSH`, so each segment gets a fresh
  Huffman tree. It wins on small or highly compressible images, where fresh
  trees beat optimal parsing; zoplite wins on the big heterogeneous ones.
  The per-image minimum is the +10 point lever over either encoder alone.

## Run it locally

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=<kit>/practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```
