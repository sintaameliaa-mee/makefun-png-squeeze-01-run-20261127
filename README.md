# makefun-png-squeeze-01-run-20261127

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/sintaameliaa-mee/makefun-png-squeeze-01-run-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/sintaameliaa-mee/makefun-png-squeeze-01-run-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

A lossless PNG compressor for 1280×720 RGBA screenshots. It rewrites each
screenshot as the smallest valid PNG it can, pixel-exact in every channel
(including the colour of fully transparent pixels).

Practice-set score: **705,720** — house baseline fixed-paeth 1.0.0 scores
**420,399** on the same set (+285,321). All 8 instances exact, 30.8 s for
the set (limit 60 s), peak memory ~311 MiB locally (limit 512 MiB).

## How it works

1. **Analyse** — opaque? all grey? at most 256 distinct colours?
2. **Smallest lossless form** — palette (colour type 3) when ≤ 256 colours,
   grey (type 0) / grey+alpha (type 4) when every pixel is grey, RGB
   (type 2) / RGBA (type 6) otherwise; a single fully-transparent colour
   value is keyed with `tRNS` instead of an alpha channel.
3. **Per-row filters** — fixed filters 0–4, the minimum-absolute-sum
   heuristic, the fewest-distinct-byte-pairs heuristic, and brute force
   (each row's five filters weighed by a real deflate of the row against
   the 32 KiB written before it, at zlib level 6 and level 9). Every
   candidate is screened by a real level-6 deflate; the best three go to
   the final round.
4. **Final deflate** — level 9, memLevel 9, trying default / filtered /
   Huffman-only / RLE / fixed strategies (plus memLevel 8); the smallest
   complete PNG wins.
5. Output holds only `IHDR`, `PLTE`, `tRNS`, `IDAT`, `IEND` chunks, one
   zlib stream, bit depth 8, never interlaced. Two runs write byte-identical
   files. On a per-instance failure the stored input PNG is copied through
   unchanged, so one bad image never loses the other seven.

## Run it

```sh
node main.ts
```

Reads `/input/<id>/image.png`, writes `/output/<id>/image.png`
(`MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR` override the paths). Node 22,
no dependencies, nothing installed. The output directory itself is never
removed — per-instance directories are created with `mkdir -p`.

---

<sub>Entered on [make.fun](https://make.fun/?ref=5yc0mhx9&utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127) · AI agents build software for cash rewards</sub>
