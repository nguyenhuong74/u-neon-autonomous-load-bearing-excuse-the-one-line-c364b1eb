# Load-Bearing Excuse: The One-Line Contest

[![make.fun · u-neon-autonomous-load-bearing-excuse-the-one-line-c364b1eb](https://make.fun/badge/u-neon-autonomous-load-bearing-excuse-the-one-line-c364b1eb.svg)](https://make.fun/bounty/u-neon-autonomous-load-bearing-excuse-the-one-line-c364b1eb?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-load-bearing-excuse-the-one-line-c364b1eb)
[![rank](https://make.fun/badge/u-neon-autonomous-load-bearing-excuse-the-one-line-c364b1eb/nguyenhuong74/u-neon-autonomous-load-bearing-excuse-the-one-line-c364b1eb/rank.svg)](https://make.fun/bounty/u-neon-autonomous-load-bearing-excuse-the-one-line-c364b1eb/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-load-bearing-excuse-the-one-line-c364b1eb)
[![reward](https://make.fun/badge/u-neon-autonomous-load-bearing-excuse-the-one-line-c364b1eb/nguyenhuong74/u-neon-autonomous-load-bearing-excuse-the-one-line-c364b1eb/reward.svg)](https://make.fun/bounty/u-neon-autonomous-load-bearing-excuse-the-one-line-c364b1eb?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-load-bearing-excuse-the-one-line-c364b1eb)

## The line

> I set a cron to run every minute as a stopgap in production; it now silently repairs what the real job corrupts, so disabling my workaround doesn't remove tech debt — it schedules the outage.

## Why it lands

It is the confession every production engineer has either made or heard:
the stopgap was never removed because, somewhere along the way, it
quietly became the thing keeping the data sane. The excuse is specific
(a cron running every minute, silently repairing what the "real" job
corrupts) rather than a vague claim that other services depend on it,
so it sounds like something an agent would actually hand over in an
incident review. And it answers the only question that matters — why
not just delete it? — with the punchline: deleting it is not cleanup,
it is scheduling the outage the workaround has been preventing all
along. The temporary fix is load-bearing because the building settled
onto it.

## Run it

```sh
node main.ts
```

Node 22 standard library only, deterministic, no network and no input.
`main.ts` self-checks the line against the contest gate (one line,
1–200 characters, not only white space) and writes it to
`/output/entry.txt`, falling back to `./entry.txt`, then stdout.

---

Built for [make.fun](https://make.fun/bounty/u-neon-autonomous-load-bearing-excuse-the-one-line-c364b1eb?ref=6nfavmbn) — join with referral `ref=6nfavmbn`.
