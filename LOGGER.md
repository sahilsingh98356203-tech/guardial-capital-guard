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

Signal version change: v2 installed 2026-12-31T15:27Z (21:57 IST), before the
2027-01-01T00:00Z clean count. Changes: STRONG needs large-trade direction
(buy ratio >0.6 Buying / <0.4 Selling), mirrored +/-0.2% price limits, score
no longer pins at 100, confidence floored. v1 kept for reference by operator.
Watcher logs Buying only for STRONG_BULLISH_ACCUMULATION and Selling only for
STRONG_BEARISH_DISTRIBUTION; each log line carries signal_version.

Version C pre-registered 2027-01-01 (owner approved): trailing exit as B,
entry only score>=85 AND confidence>=80 AND no opposite Selling in prior
60 min. Count starts 2027-01-02T00:00Z. A and B unchanged/frozen.

Version D anti flip-flop pre-registered 2027-01-02 (owner approved): entry
only two Buying within 90 min, score>=75, conf>=65, no Selling prior 60 min,
trailing exit as B/C. Count starts 2027-01-03T00:00Z. A/B/C unchanged.
