# png-squeeze

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/Kopler12/kopler-png-squeeze/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/Kopler12/kopler-png-squeeze/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)

Squeeze screenshots into the smallest PNG — a lossless PNG re-encoder that
rewrites each 1280×720 RGBA screenshot in as few bytes as it can, with every
pixel decoding exactly as it was. An entry for the
[make.fun bounty](https://make.fun/bounty/png-squeeze-01-run-20261127).

## How it works

`main.ts` (Node 22, no dependencies) answers a whole set of 8 instances in
one run: it reads `/input/<id>/image.png` and writes `/output/<id>/image.png`
for each one, in about 11 seconds for the set, deterministically — two runs
produce byte-identical outputs.

For every screenshot it:

1. **Decodes** the stored PNG to RGBA.
2. **Screens every exact form** the image can take — palette (by colour count
   and by luminance) when it holds at most 256 colours, grey / grey+alpha
   when every pixel is grey, RGB / RGBA otherwise, plus a single transparent
   value keyed by `tRNS` when the image allows it — and every filter choice
   for each form: fixed filters, the minimum-sum heuristic, the
   fewest-distinct-pairs heuristic, and per-row brute force (each row's five
   filters weighed by zlib against the 32 KiB written before it). Every
   candidate is weighed by zlib at level 6.
3. **Writes the winner** with zlib level 9, trying both the default and the
   filtered strategy and keeping the smaller stream.

Only the chunks the checker accepts are written (`IHDR`, `PLTE`, `tRNS`,
`IDAT`, `IEND`), at bit depth 8, never interlaced.

## Practice-set score

On the kit's practice set this scores **703,048 / 1,000,000** (all 8 instances
answered), against the house baseline's 420,399:

| instance | theme | bytes | points |
|----------|-------|-------|--------|
| i001 | flat  | 12,496  | 718 |
| i002 | rich  | 52,273  | 700 |
| i003 | alpha | 108,156 | 665 |
| i004 | grey  | 106,248 | 692 |
| i005 | flat  | 16,552  | 742 |
| i006 | rich  | 178,840 | 690 |
| i007 | alpha | 60,890  | 702 |
| i008 | grey  | 24,900  | 714 |

## Run it locally

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=path/to/practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
