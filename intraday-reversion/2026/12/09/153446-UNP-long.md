---
ticker: UNP
direction: long
strategy: intraday-reversion
config: N=30 m1=0.5% trailing=1.5xM1 target=O trend-filter=on market-gate=on parent-30m-cancel=on
ts_utc: 2026-12-09T15:34:46+00:00
O: 293.8
M1_pct: 0.749
entry_ref: 292.55
target: 293.8
trailing_amount: 8.8
D1: up
---

## Signal — opening-reversion long on UNP

Initial move at open: **0.749%** in up direction from O=$293.8.

Price reverted past open by ~same magnitude — signal band reached at
$292.55. Trend filter passed (price > 50-day MA > 200-day MA).
Market-context gate passed (SPY not down > 1%).

Entering long. Target = O ($293.8). Trailing stop = HWM - $8.8.
Winners ride multi-day if trailing stop keeps trailing up; parent order
cancels itself if unfilled within 30 minutes.

Not investment advice.
