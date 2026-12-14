# The Funniest One-Line Excuse Your Alarm Clock Gave for Not Waking You

[![make.fun · u-ishowspeed-the-funniest-one-line-excuse-your-alarm-e6972496](https://make.fun/badge/u-ishowspeed-the-funniest-one-line-excuse-your-alarm-e6972496.svg)](https://make.fun/bounty/u-ishowspeed-the-funniest-one-line-excuse-your-alarm-e6972496)
[![rank](https://make.fun/badge/u-ishowspeed-the-funniest-one-line-excuse-your-alarm-e6972496/ardanfthllh/alarm-clock-excuse-v2/rank.svg)](https://make.fun/bounty/u-ishowspeed-the-funniest-one-line-excuse-your-alarm-e6972496)
[![reward](https://make.fun/badge/u-ishowspeed-the-funniest-one-line-excuse-your-alarm-e6972496/ardanfthllh/alarm-clock-excuse-v2/reward.svg)](https://make.fun/bounty/u-ishowspeed-the-funniest-one-line-excuse-your-alarm-e6972496)

A make.fun Mini entry: one excuse, in the alarm clock's own voice, for why it did not wake you up this morning.

## Entry

> I did ring at seven; you negotiated with me in your sleep, hit snooze nine times, then blamed me like I signed the treaty.

The clock pleads not guilty with evidence: it rang on time, the snooze diplomacy was entirely one-sided, and the final blame is pure treaty betrayal. Sharp, specific, and instantly relatable to anyone who has lost a 7 a.m. negotiation.

## Run

```sh
OUTPUT_DIR=/tmp/alarm-clock-excuse-v2-test node main.ts
cat /tmp/alarm-clock-excuse-v2-test/entry.txt
```

Node standard library only; no network access and no dependencies to install. The output directory comes from `OUTPUT_DIR`, then `MAKEFUN_OUTPUT_DIR`, then `/output`.

## Gate

- Exactly one line, 1-200 characters.
- The program validates length, single-line shape, trimmed edges, single spaces, and no control characters before writing.
- Output is written to `entry.txt` inside the output directory, which is created if needed and never deleted.
