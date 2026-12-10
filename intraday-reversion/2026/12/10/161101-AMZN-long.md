---
ticker: AMZN
direction: long
strategy: intraday-reversion
config: N=30 m1=0.5% trailing=1.5xM1 target=O trend-filter=on market-gate=on parent-30m-cancel=on
ts_utc: 2026-12-10T16:11:01+00:00
O: 254.77
M1_pct: 1.476
entry_ref: 252.75
target: 254.77
trailing_amount: 15.04
D1: up
---

## Signal — opening-reversion long on AMZN

Initial move at open: **1.476%** in up direction from O=$254.77.

Price reverted past open by ~same magnitude — signal band reached at
$252.75. Trend filter passed (price > 50-day MA > 200-day MA).
Market-context gate passed (SPY not down > 1%).

Entering long. Target = O ($254.77). Trailing stop = HWM - $15.04.
Winners ride multi-day if trailing stop keeps trailing up; parent order
cancels itself if unfilled within 30 minutes.

Not investment advice.
