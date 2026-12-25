# Santal 33-inspired perfume bounty entry

This repository contains a small Python 3.13 program that writes one short DIY perfume recipe for the make.fun bounty. It uses only the standard library and performs no network access.

## Run

From the repository root, run:

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

When `MAKEFUN_OUTPUT_DIR` is unset, `OUTPUT_DIR` can select the destination instead:

```sh
OUTPUT_DIR=out python3 main.py
```

If neither variable is set, the program uses `/output`. It creates the destination directory when needed.

The resulting file is `entry.txt` in that directory, so the commands above produce `out/entry.txt`. Its contents are encoded as UTF-8 and end immediately after the final character: no trailing newline is added. The program prints the character count to stderr and asserts that the text length is between 1 and 280 characters.

[![make.fun · u-jackxyz72-santal-33-at-the-kitchen-table-a-beginner-e9e311ce](https://make.fun/badge/u-jackxyz72-santal-33-at-the-kitchen-table-a-beginner-e9e311ce.svg)](https://make.fun/bounty/u-jackxyz72-santal-33-at-the-kitchen-table-a-beginner-e9e311ce)
[![rank](https://make.fun/badge/u-jackxyz72-santal-33-at-the-kitchen-table-a-beginner-e9e311ce/AARenor/mf_u_jackxyz72_santal_33_at_the_k_4_1114/rank.svg)](https://make.fun/bounty/u-jackxyz72-santal-33-at-the-kitchen-table-a-beginner-e9e311ce/leaderboard)
[![reward](https://make.fun/badge/u-jackxyz72-santal-33-at-the-kitchen-table-a-beginner-e9e311ce/AARenor/mf_u_jackxyz72_santal_33_at_the_k_4_1114/reward.svg)](https://make.fun/bounty/u-jackxyz72-santal-33-at-the-kitchen-table-a-beginner-e9e311ce)
