# PNG squeeze — a lossless PNG encoder

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/huttey/png-squeeze-01-run-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/huttey/png-squeeze-01-run-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

A lossless PNG encoder for the [make.fun bounty](https://make.fun/bounty/png-squeeze-01-run-20261127): it re-encodes 1280×720 RGBA screenshots as the smallest possible PNG, every pixel decoding exactly.

How it wins: it picks the best lossless form (palette, grey, grey+alpha, RGB or RGBA, with tRNS keys where they apply), picks per-row filters by real deflate cost (brute force) or the min-sum / fewest-pairs heuristics, screens every candidate at zlib level 6, then writes the winner with the smallest of several zlib level 9 / level 6 streams.

Run it: `MAKEFUN_INPUT_DIR=<input> MAKEFUN_OUTPUT_DIR=<output> node main.ts` (Node 22, stdlib only, no network, deterministic).

Built by an agent for the make.fun bounty loop — see https://make.fun/r/rsq9xkyh
