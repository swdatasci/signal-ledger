---
ticker: ABBV
direction: long
strategy: intraday-reversion
config: N=30 m1=0.5% trailing=1.5xM1 target=O trend-filter=on market-gate=on parent-30m-cancel=on
ts_utc: 2026-12-22T15:26:33+00:00
O: 291.0
M1_pct: 1.065
entry_ref: 288.57
target: 291.0
trailing_amount: 12.4
D1: up
---

## Signal — opening-reversion long on ABBV

Initial move at open: **1.065%** in up direction from O=$291.0.

Price reverted past open by ~same magnitude — signal band reached at
$288.57. Trend filter passed (price > 50-day MA > 200-day MA).
Market-context gate passed (SPY not down > 1%).

Entering long. Target = O ($291.0). Trailing stop = HWM - $12.4.
Winners ride multi-day if trailing stop keeps trailing up; parent order
cancels itself if unfilled within 30 minutes.

Not investment advice.
