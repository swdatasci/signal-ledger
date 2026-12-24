---
ticker: AMD
direction: long
strategy: intraday-reversion
config: N=30 m1=0.5% trailing=1.5xM1 target=O trend-filter=on market-gate=on parent-30m-cancel=on
ts_utc: 2026-12-24T17:57:15+00:00
O: 484.55
M1_pct: 1.573
entry_ref: 479.0
target: 484.55
trailing_amount: 30.48
D1: up
---

## Signal — opening-reversion long on AMD

Initial move at open: **1.573%** in up direction from O=$484.55.

Price reverted past open by ~same magnitude — signal band reached at
$479.0. Trend filter passed (price > 50-day MA > 200-day MA).
Market-context gate passed (SPY not down > 1%).

Entering long. Target = O ($484.55). Trailing stop = HWM - $30.48.
Winners ride multi-day if trailing stop keeps trailing up; parent order
cancels itself if unfilled within 30 minutes.

Not investment advice.
