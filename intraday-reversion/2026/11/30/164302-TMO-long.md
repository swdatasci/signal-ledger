---
ticker: TMO
direction: long
strategy: intraday-reversion
config: N=30 m1=0.5% trailing=1.5xM1 target=O trend-filter=on market-gate=on parent-30m-cancel=on
ts_utc: 2026-11-30T16:43:02+00:00
O: 687.51
M1_pct: 0.697
entry_ref: 683.27
target: 687.51
trailing_amount: 19.16
D1: up
---

## Signal — opening-reversion long on TMO

Initial move at open: **0.697%** in up direction from O=$687.51.

Price reverted past open by ~same magnitude — signal band reached at
$683.27. Trend filter passed (price > 50-day MA > 200-day MA).
Market-context gate passed (SPY not down > 1%).

Entering long. Target = O ($687.51). Trailing stop = HWM - $19.16.
Winners ride multi-day if trailing stop keeps trailing up; parent order
cancels itself if unfilled within 30 minutes.

Not investment advice.
