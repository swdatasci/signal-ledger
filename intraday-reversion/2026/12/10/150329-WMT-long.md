---
ticker: WMT
direction: long
strategy: intraday-reversion
config: N=30 m1=0.5% trailing=1.5xM1 target=O trend-filter=on market-gate=on parent-30m-cancel=on
ts_utc: 2026-12-10T15:03:29+00:00
O: 124.91
M1_pct: 0.624
entry_ref: 123.97
target: 124.91
trailing_amount: 3.12
D1: up
---

## Signal — opening-reversion long on WMT

Initial move at open: **0.624%** in up direction from O=$124.91.

Price reverted past open by ~same magnitude — signal band reached at
$123.97. Trend filter passed (price > 50-day MA > 200-day MA).
Market-context gate passed (SPY not down > 1%).

Entering long. Target = O ($124.91). Trailing stop = HWM - $3.12.
Winners ride multi-day if trailing stop keeps trailing up; parent order
cancels itself if unfilled within 30 minutes.

Not investment advice.
