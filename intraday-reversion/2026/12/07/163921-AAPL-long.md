---
ticker: AAPL
direction: long
strategy: intraday-reversion
config: N=30 m1=0.5% trailing=1.5xM1 target=O trend-filter=on market-gate=on parent-30m-cancel=on
ts_utc: 2026-12-07T16:39:21+00:00
O: 348.84
M1_pct: 0.952
entry_ref: 346.16
target: 348.84
trailing_amount: 13.28
D1: up
---

## Signal — opening-reversion long on AAPL

Initial move at open: **0.952%** in up direction from O=$348.84.

Price reverted past open by ~same magnitude — signal band reached at
$346.16. Trend filter passed (price > 50-day MA > 200-day MA).
Market-context gate passed (SPY not down > 1%).

Entering long. Target = O ($348.84). Trailing stop = HWM - $13.28.
Winners ride multi-day if trailing stop keeps trailing up; parent order
cancels itself if unfilled within 30 minutes.

Not investment advice.
