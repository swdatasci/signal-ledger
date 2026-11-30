---
ticker: DIS
direction: long
strategy: intraday-reversion
config: N=30 m1=0.5% trailing=1.5xM1 target=O trend-filter=on market-gate=on parent-30m-cancel=on
ts_utc: 2026-11-30T15:12:58+00:00
O: 127.3
M1_pct: 0.573
entry_ref: 126.79
target: 127.3
trailing_amount: 2.92
D1: up
---

## Signal — opening-reversion long on DIS

Initial move at open: **0.573%** in up direction from O=$127.3.

Price reverted past open by ~same magnitude — signal band reached at
$126.79. Trend filter passed (price > 50-day MA > 200-day MA).
Market-context gate passed (SPY not down > 1%).

Entering long. Target = O ($127.3). Trailing stop = HWM - $2.92.
Winners ride multi-day if trailing stop keeps trailing up; parent order
cancels itself if unfilled within 30 minutes.

Not investment advice.
