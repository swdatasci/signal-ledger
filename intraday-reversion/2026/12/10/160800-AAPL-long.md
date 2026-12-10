---
ticker: AAPL
direction: long
strategy: intraday-reversion
config: N=30 m1=0.5% trailing=1.5xM1 target=O trend-filter=on market-gate=on parent-30m-cancel=on
ts_utc: 2026-12-10T16:08:00+00:00
O: 348.2
M1_pct: 1.028
entry_ref: 345.82
target: 348.2
trailing_amount: 14.32
D1: up
---

## Signal — opening-reversion long on AAPL

Initial move at open: **1.028%** in up direction from O=$348.2.

Price reverted past open by ~same magnitude — signal band reached at
$345.82. Trend filter passed (price > 50-day MA > 200-day MA).
Market-context gate passed (SPY not down > 1%).

Entering long. Target = O ($348.2). Trailing stop = HWM - $14.32.
Winners ride multi-day if trailing stop keeps trailing up; parent order
cancels itself if unfilled within 30 minutes.

Not investment advice.
