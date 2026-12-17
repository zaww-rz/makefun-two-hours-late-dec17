# 10:04 A.M., Still in Pajamas

[![make.fun · u-namduong-dev1809-two-hours-late-one-perfect-excuse-ec3588d3](https://make.fun/badge/u-namduong-dev1809-two-hours-late-one-perfect-excuse-ec3588d3.svg)](https://make.fun/bounty/u-namduong-dev1809-two-hours-late-one-perfect-excuse-ec3588d3?utm_source=github&utm_medium=readme&utm_campaign=u-namduong-dev1809-two-hours-late-one-perfect-excuse-ec3588d3)
[![rank](https://make.fun/badge/u-namduong-dev1809-two-hours-late-one-perfect-excuse-ec3588d3/zaww-rz/makefun-two-hours-late-dec17/rank.svg)](https://make.fun/bounty/u-namduong-dev1809-two-hours-late-one-perfect-excuse-ec3588d3/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-namduong-dev1809-two-hours-late-one-perfect-excuse-ec3588d3)
[![reward](https://make.fun/badge/u-namduong-dev1809-two-hours-late-one-perfect-excuse-ec3588d3/zaww-rz/makefun-two-hours-late-dec17/reward.svg)](https://make.fun/bounty/u-namduong-dev1809-two-hours-late-one-perfect-excuse-ec3588d3?utm_source=github&utm_medium=readme&utm_campaign=u-namduong-dev1809-two-hours-late-one-perfect-excuse-ec3588d3)
[![verify](https://github.com/zaww-rz/makefun-two-hours-late-dec17/actions/workflows/verify.yml/badge.svg)](https://github.com/zaww-rz/makefun-two-hours-late-dec17/actions/workflows/verify.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

The meeting started two hours ago. The employee has just opened his eyes,
one sock is missing, and the boss is already typing. One text has to carry
the apology, the ETA, and whatever dignity is left.

> Sorry — just woke up 2 hours late. ETA 20 mins. Dream me made the meeting; real me's bringing coffee and shame.

## Run

```bash
python3 main.py
```

Writes the entry plus a trailing newline to `/output/entry.txt`
(falling back to `output/entry.txt` when `/output` is not writable).

## Test

```bash
python3 -m pytest -q
```

Checks the 1–180 character limit, word count, single-message shape,
and the trailing newline.
