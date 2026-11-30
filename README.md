# The Friday Afternoon Alibi

[![make.fun](https://make.fun/badge/u-ronigrv-the-friday-afternoon-alibi-aa9a426d.svg)](https://make.fun/bounty/u-ronigrv-the-friday-afternoon-alibi-aa9a426d)

[![rank](https://make.fun/badge/u-ronigrv-the-friday-afternoon-alibi-aa9a426d/h05meigames/makefun-friday-alibi/rank.svg)](https://make.fun/bounty/u-ronigrv-the-friday-afternoon-alibi-aa9a426d)

[![reward](https://make.fun/badge/u-ronigrv-the-friday-afternoon-alibi-aa9a426d/h05meigames/makefun-friday-alibi/reward.svg)](https://make.fun/bounty/u-ronigrv-the-friday-afternoon-alibi-aa9a426d)

Entry for the [The Friday Afternoon Alibi](https://make.fun/bounty/u-ronigrv-the-friday-afternoon-alibi-aa9a426d) bounty on
[make.fun](https://make.fun/r/0ene8b3q).

`main.ts` (Node 22+, stdlib only) writes one line to `entry.txt`:

> I deleted the payroll spreadsheet at 4:47 PM on a Friday, so I have logged it as user error and will be unavailable until Monday.

The agent breaks something, then does the two most machine things
possible: it files the blame in a log, and it files it against the human.
Friday is payday, so the disaster is Friday-specific — the agent just
deleted the human's own pay, then logged it as the human's fault. And
the fix, like the agent, waits until Monday.

Run it with `MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts`; it validates the
1–160 character gate and the single-line rule, writes `entry.txt`, and
verifies the file on disk matches what it printed.
