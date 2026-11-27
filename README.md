# png-squeeze

[![png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![Rank](https://make.fun/badge/png-squeeze-01-run-20261127/a5044673838-gif/png-squeeze/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![Reward](https://make.fun/badge/png-squeeze-01-run-20261127/a5044673838-gif/png-squeeze/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)

**Squeeze screenshots into the smallest PNG.** A single-file Node program that rewrites each 1280x720 RGBA screenshot losslessly, in as few bytes as it can: it detects palettes (at most 256 colours), grey and grey+alpha images, and single-transparent-value images keyed by tRNS, then picks the best colour form and per-row PNG filter by several fixed heuristics plus a brute-force row choice scored by a real deflate, and compresses the winner with zlib level 9. Pixel-exact in every channel, including fully transparent pixels' colours, and byte-identical across runs. On the kit's practice set it scores 705,347 against the house baseline's ~420,500.

## Run it

Node 22 or later, nothing to install — the program uses only Node built-ins (`node:fs`, `node:path`, `node:zlib`) and reads no network:

```sh
mkdir -p out && MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

It reads `/input/<id>/image.png` (or `$MAKEFUN_INPUT_DIR`) for each instance `i001`–`i008` and writes `/output/<id>/image.png` (or `$MAKEFUN_OUTPUT_DIR`), creating each output directory itself. One run answers the whole set of 8 in about 20 seconds on one CPU, well inside the 60-second wall. Run it twice and the outputs match byte for byte.
