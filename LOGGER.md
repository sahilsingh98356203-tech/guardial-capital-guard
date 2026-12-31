# Sovereign signal logger — reliability notes

How it runs: a scheduled watcher (not a browser tab, not the owner's laptop)
checks Binance public aggTrades every 60 seconds, replicates the Sovereign
signal maths, and records only STRONG verdicts (max 1 per side per hour) by
appending one JSON line to sovereign-log.jsonl. Each line: ts_utc ending in Z,
side exactly "Buying" or "Selling", reading.last = BTC price at that moment,
plus score/confidence/flow percentages.

Append-only: new lines are only added; old lines are never edited. Git history
is the audit trail. One duplicate line (same signal recorded by two lanes,
1 second apart, 2026-12-30) was removed on 2026-12-31 and is visible in git
history — disclosed here rather than hidden.

Known downtime / gaps (logger not gapless — do not mistake a gap for
"no signal"):
- 2026-12-30/31 overnight: watcher check gaps up to ~2.5 hours in the alarm
  lane; sovereign lane gaps recorded in the operator log.
- Coverage is NOT claimed 24/7 until a full week of gap-free checks is shown.

Judging rule: strategy frozen (TP +1.0% / SL -0.5% / 24h backstop, 1x, paper).
Judge only after 30+ closed trades over 10+ days, net of costs, vs
buy-and-hold. Until then: INSUFFICIENT EVIDENCE.
