---
ticker: TMO
direction: long
strategy: intraday-reversion
config: N=30 m1=0.5% trailing=1.5xM1 target=O trend-filter=on market-gate=on parent-30m-cancel=on
ts_utc: 2026-12-23T15:04:33+00:00
O: 720.0
M1_pct: 0.522
entry_ref: 717.08
target: 720.0
trailing_amount: 15.04
D1: up
---

## Signal — opening-reversion long on TMO

Initial move at open: **0.522%** in up direction from O=$720.0.

Price reverted past open by ~same magnitude — signal band reached at
$717.08. Trend filter passed (price > 50-day MA > 200-day MA).
Market-context gate passed (SPY not down > 1%).

Entering long. Target = O ($720.0). Trailing stop = HWM - $15.04.
Winners ride multi-day if trailing stop keeps trailing up; parent order
cancels itself if unfilled within 30 minutes.

Not investment advice.
