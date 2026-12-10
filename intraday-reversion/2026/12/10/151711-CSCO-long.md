---
ticker: CSCO
direction: long
strategy: intraday-reversion
config: N=30 m1=0.5% trailing=1.5xM1 target=O trend-filter=on market-gate=on parent-30m-cancel=on
ts_utc: 2026-12-10T15:17:11+00:00
O: 119.79
M1_pct: 1.21
entry_ref: 118.73
target: 119.79
trailing_amount: 5.8
D1: up
---

## Signal — opening-reversion long on CSCO

Initial move at open: **1.21%** in up direction from O=$119.79.

Price reverted past open by ~same magnitude — signal band reached at
$118.73. Trend filter passed (price > 50-day MA > 200-day MA).
Market-context gate passed (SPY not down > 1%).

Entering long. Target = O ($119.79). Trailing stop = HWM - $5.8.
Winners ride multi-day if trailing stop keeps trailing up; parent order
cancels itself if unfilled within 30 minutes.

Not investment advice.
