# Signal Ledger — @research_signal

Append-only. Every row is one event, most-recent-first.
Timestamps in UTC. All entries are **paper trades** unless explicitly flagged `[REAL CAPITAL]`.

Format: `YYYY-MM-DD HH:MM UTC | [strategy] | [action] | ticker | notes`

## Events

2026-12-24 17:57 UTC | intraday-reversion | BUY      | AMD    | O=484.55 entry=479.0 target=484.55 trail=$30.48
2026-12-23 15:04 UTC | intraday-reversion | BUY      | TMO    | O=720.0 entry=717.08 target=720.0 trail=$15.04
2026-12-23 14:31 UTC | live-signal      | LONG-B   | SOXL   | DO: LONG-B SOXL | conf=high exp=+2.77% hit=60% t=+6.2
2026-12-22 15:26 UTC | intraday-reversion | BUY      | ABBV   | O=291.0 entry=288.57 target=291.0 trail=$12.4
2026-12-22 14:31 UTC | live-signal      | LONG-B   | INTC   | DO: LONG-B INTC | conf=high exp=+2.77% hit=60% t=+6.2
2026-12-22 14:31 UTC | live-signal      | LONG-B   | NVDA   | DO: LONG-B NVDA | conf=high exp=+2.77% hit=60% t=+6.2
2026-12-22 14:31 UTC | live-signal      | LONG-B   | SOXL   | DO: LONG-B SOXL | conf=high exp=+3.55% hit=59% t=+4.3
2026-12-22 14:31 UTC | live-signal      | LONG-B   | AMD    | DO: LONG-B AMD | conf=high exp=+3.55% hit=59% t=+4.3
2026-12-22 14:31 UTC | live-signal      | LONG-B   | TECL   | DO: LONG-B TECL | conf=high exp=+3.55% hit=59% t=+4.3
2026-12-22 14:31 UTC | live-signal      | LONG-B   | TQQQ   | DO: LONG-B TQQQ | conf=high exp=+2.77% hit=60% t=+6.2
2026-12-22 14:31 UTC | live-signal      | LONG-B   | AVGO   | DO: LONG-B AVGO | conf=high exp=+2.77% hit=60% t=+6.2
2026-12-22 14:31 UTC | live-signal      | LONG-B   | TXN    | DO: LONG-B TXN | conf=high exp=+2.77% hit=60% t=+6.2
2026-12-21 14:31 UTC | live-signal      | LONG-B   | ORCL   | DO: LONG-B ORCL | conf=high exp=+3.15% hit=61% t=+7.2
2026-12-21 14:31 UTC | live-signal      | LONG-B   | GOOGL  | DO: LONG-B GOOGL | conf=high exp=+3.15% hit=61% t=+7.2
2026-12-21 14:01 UTC | live-signal      | LONG-B   | POST-OPEXxBULL | DO: BUY SPY at open, SELL at close. Expected ~+0.46%. Strong signal, act on it. | conf=high exp=+0.46% hit=63% t=+8.7
2026-12-21 14:01 UTC | live-signal      | LONG-B   | MONDAYxBULL | DO: BUY SPY at open (favor a gap-down open — the ideal setup), SELL at close. Expected ~+0.22%. | conf=high exp=+0.22% hit=56% t=+8.7
2026-12-18 14:31 UTC | live-signal      | LONG-B   | SOXL   | DO: LONG-B SOXL | conf=high exp=+3.55% hit=59% t=+4.3
2026-12-17 14:31 UTC | live-signal      | LONG-B   | NVDA   | DO: LONG-B NVDA | conf=high exp=+3.35% hit=59% t=+4.3
2026-12-17 14:31 UTC | live-signal      | LONG-B   | AMD    | DO: LONG-B AMD | conf=high exp=+3.15% hit=61% t=+7.2
2026-12-17 14:31 UTC | live-signal      | LONG-B   | SOXL   | DO: LONG-B SOXL | conf=high exp=+3.35% hit=59% t=+4.3
2026-12-17 14:31 UTC | live-signal      | LONG-B   | ORCL   | DO: LONG-B ORCL | conf=high exp=+3.15% hit=61% t=+7.2
2026-12-17 14:31 UTC | live-signal      | LONG-B   | TQQQ   | DO: LONG-B TQQQ | conf=high exp=+3.35% hit=59% t=+4.3
2026-12-17 14:31 UTC | live-signal      | LONG-B   | QCOM   | DO: LONG-B QCOM | conf=high exp=+3.15% hit=61% t=+7.2
2026-12-17 14:31 UTC | live-signal      | LONG-B   | TECL   | DO: LONG-B TECL | conf=high exp=+3.35% hit=59% t=+4.3
2026-12-16 14:31 UTC | live-signal      | LONG-B   | TQQQ   | DO: LONG-B TQQQ | conf=high exp=+3.15% hit=61% t=+7.2
2026-12-16 14:31 UTC | live-signal      | LONG-B   | ORCL   | DO: LONG-B ORCL | conf=high exp=+3.15% hit=61% t=+7.2
2026-12-16 14:31 UTC | live-signal      | LONG-B   | QCOM   | DO: LONG-B QCOM | conf=high exp=+3.15% hit=61% t=+7.2
2026-12-16 14:31 UTC | live-signal      | LONG-B   | CAT    | DO: LONG-B CAT | conf=high exp=+3.15% hit=61% t=+7.2
2026-12-16 14:31 UTC | live-signal      | LONG-B   | TECL   | DO: LONG-B TECL | conf=high exp=+3.35% hit=59% t=+4.3
2026-12-16 14:31 UTC | live-signal      | LONG-B   | SOXL   | DO: LONG-B SOXL | conf=high exp=+3.35% hit=59% t=+4.3
2026-12-16 14:31 UTC | live-signal      | LONG-B   | AVGO   | DO: LONG-B AVGO | conf=high exp=+3.15% hit=61% t=+7.2
2026-12-16 14:31 UTC | live-signal      | LONG-B   | AMD    | DO: LONG-B AMD | conf=high exp=+3.35% hit=59% t=+4.3
2026-12-16 14:31 UTC | live-signal      | LONG-B   | INTC   | DO: LONG-B INTC | conf=high exp=+3.35% hit=59% t=+4.3
2026-12-16 14:31 UTC | live-signal      | LONG-B   | TXN    | DO: LONG-B TXN | conf=high exp=+3.15% hit=61% t=+7.2
2026-12-16 14:31 UTC | live-signal      | LONG-B   | UNH    | DO: LONG-B UNH | conf=high exp=+2.77% hit=60% t=+6.2
2026-12-15 14:31 UTC | live-signal      | LONG-B   | ORCL   | DO: LONG-B ORCL | conf=high exp=+3.15% hit=61% t=+7.2
2026-12-15 14:31 UTC | live-signal      | LONG-B   | TSLA   | DO: LONG-B TSLA | conf=high exp=+3.15% hit=61% t=+7.2
2026-12-14 14:31 UTC | live-signal      | LONG-B   | BA     | DO: LONG-B BA | conf=high exp=+2.77% hit=60% t=+6.2
2026-12-14 14:00 UTC | live-signal      | LONG-B   | MONDAYxBULL | DO: BUY SPY at open (favor a gap-down open — the ideal setup), SELL at close. Expected ~+0.22%. | conf=high exp=+0.22% hit=56% t=+8.7
2026-12-11 14:31 UTC | live-signal      | LONG-B   | SOXL   | DO: LONG-B SOXL | conf=high exp=+3.15% hit=61% t=+7.2
2026-12-11 14:31 UTC | live-signal      | LONG-B   | CVX    | DO: LONG-B CVX | conf=high exp=+2.77% hit=60% t=+6.2
2026-12-11 14:31 UTC | live-signal      | LONG-B   | ERX    | DO: LONG-B ERX | conf=high exp=+3.55% hit=59% t=+4.3
2026-12-11 14:31 UTC | live-signal      | LONG-B   | XOM    | DO: LONG-B XOM | conf=high exp=+2.77% hit=60% t=+6.2
2026-12-11 14:00 UTC | live-signal      | LONG-B   | FRIDAYxBULL | DO: BUY SPY at open, SELL at close. Expected ~+0.31%. | conf=high exp=+0.31% hit=59% t=+9.6
2026-12-10 16:11 UTC | intraday-reversion | BUY      | AMZN   | O=254.77 entry=252.75 target=254.77 trail=$15.04
2026-12-10 16:08 UTC | intraday-reversion | BUY      | AAPL   | O=348.2 entry=345.82 target=348.2 trail=$14.32
2026-12-10 15:17 UTC | intraday-reversion | BUY      | CSCO   | O=119.79 entry=118.73 target=119.79 trail=$5.8
2026-12-10 15:03 UTC | intraday-reversion | BUY      | WMT    | O=124.91 entry=123.97 target=124.91 trail=$3.12
2026-12-10 14:31 UTC | live-signal      | LONG-B   | ADBE   | DO: LONG-B ADBE | conf=high exp=+2.77% hit=60% t=+6.2
2026-12-10 14:31 UTC | live-signal      | LONG-B   | TECL   | DO: LONG-B TECL | conf=high exp=+3.55% hit=59% t=+4.3
2026-12-10 14:31 UTC | live-signal      | LONG-B   | TGT    | DO: LONG-B TGT | conf=high exp=+2.77% hit=60% t=+6.2
2026-12-10 14:31 UTC | live-signal      | LONG-B   | FAS    | DO: LONG-B FAS | conf=high exp=+2.77% hit=60% t=+6.2
2026-12-10 14:31 UTC | live-signal      | LONG-B   | SOXL   | DO: LONG-B SOXL | conf=high exp=+2.77% hit=60% t=+6.2
2026-12-10 14:31 UTC | live-signal      | LONG-B   | TQQQ   | DO: LONG-B TQQQ | conf=high exp=+2.77% hit=60% t=+6.2
2026-12-10 14:31 UTC | live-signal      | LONG-B   | INTC   | DO: LONG-B INTC | conf=high exp=+2.77% hit=60% t=+6.2
2026-12-10 14:31 UTC | live-signal      | LONG-B   | CAT    | DO: LONG-B CAT | conf=high exp=+2.77% hit=60% t=+6.2
2026-12-09 15:34 UTC | intraday-reversion | BUY      | UNP    | O=293.8 entry=292.55 target=293.8 trail=$8.8
2026-12-08 14:31 UTC | live-signal      | LONG-B   | CMCSA  | DO: LONG-B CMCSA | conf=high exp=+3.15% hit=61% t=+7.2
2026-12-08 14:31 UTC | live-signal      | LONG-B   | T      | DO: LONG-B T | conf=high exp=+2.77% hit=60% t=+6.2
2026-12-07 16:39 UTC | intraday-reversion | BUY      | AAPL   | O=348.84 entry=346.16 target=348.84 trail=$13.28
2026-12-07 14:31 UTC | live-signal      | LONG-B   | ORCL   | DO: LONG-B ORCL | conf=high exp=+2.77% hit=60% t=+6.2
2026-12-07 14:31 UTC | live-signal      | LONG-B   | AVGO   | DO: LONG-B AVGO | conf=high exp=+2.77% hit=60% t=+6.2
2026-12-07 14:31 UTC | live-signal      | LONG-B   | NVDA   | DO: LONG-B NVDA | conf=high exp=+3.55% hit=59% t=+4.3
2026-12-07 14:31 UTC | live-signal      | LONG-B   | TECL   | DO: LONG-B TECL | conf=high exp=+3.55% hit=59% t=+4.3
2026-12-07 14:31 UTC | live-signal      | LONG-B   | TSLA   | DO: LONG-B TSLA | conf=high exp=+3.55% hit=59% t=+4.3
2026-12-07 14:31 UTC | live-signal      | LONG-B   | INTC   | DO: LONG-B INTC | conf=high exp=+2.77% hit=60% t=+6.2
2026-12-07 14:31 UTC | live-signal      | LONG-B   | SOXL   | DO: LONG-B SOXL | conf=high exp=+3.55% hit=59% t=+4.3
2026-12-07 14:31 UTC | live-signal      | LONG-B   | TQQQ   | DO: LONG-B TQQQ | conf=high exp=+2.77% hit=60% t=+6.2
2026-12-07 14:31 UTC | live-signal      | LONG-B   | AMD    | DO: LONG-B AMD | conf=high exp=+3.55% hit=59% t=+4.3
2026-12-07 14:31 UTC | live-signal      | LONG-B   | CAT    | DO: LONG-B CAT | conf=high exp=+2.77% hit=60% t=+6.2
2026-12-07 14:01 UTC | live-signal      | LONG-B   | MONDAYxBULL | DO: BUY SPY at open (favor a gap-down open — the ideal setup), SELL at close. Expected ~+0.22%. | conf=high exp=+0.22% hit=56% t=+8.7
2026-12-04 17:38 UTC | intraday-reversion | BUY      | PG     | O=176.94 entry=176.05 target=176.94 trail=$5.2
2026-12-04 14:31 UTC | live-signal      | LONG-B   | SOXL   | DO: LONG-B SOXL | conf=high exp=+3.55% hit=59% t=+4.3
2026-12-04 14:31 UTC | live-signal      | LONG-B   | NVDA   | DO: LONG-B NVDA | conf=high exp=+3.55% hit=59% t=+4.3
2026-12-04 14:31 UTC | live-signal      | LONG-B   | ORCL   | DO: LONG-B ORCL | conf=high exp=+3.55% hit=59% t=+4.3
2026-12-04 14:31 UTC | live-signal      | LONG-B   | TQQQ   | DO: LONG-B TQQQ | conf=high exp=+3.55% hit=59% t=+4.3
2026-12-04 14:31 UTC | live-signal      | LONG-B   | AMD    | DO: LONG-B AMD | conf=high exp=+3.55% hit=59% t=+4.3
2026-12-04 14:31 UTC | live-signal      | LONG-B   | QCOM   | DO: LONG-B QCOM | conf=high exp=+2.77% hit=60% t=+6.2
2026-12-04 14:31 UTC | live-signal      | LONG-B   | INTC   | DO: LONG-B INTC | conf=high exp=+3.55% hit=59% t=+4.3
2026-12-04 14:31 UTC | live-signal      | LONG-B   | TECL   | DO: LONG-B TECL | conf=high exp=+3.55% hit=59% t=+4.3
2026-12-04 14:31 UTC | live-signal      | LONG-B   | AVGO   | DO: LONG-B AVGO | conf=high exp=+2.77% hit=60% t=+6.2
2026-12-04 14:12 UTC | live-signal      | LONG-B   | FRIDAYxBULL | DO: BUY SPY at open, SELL at close. Expected ~+0.31%. | conf=high exp=+0.31% hit=59% t=+9.6
2026-12-03 14:30 UTC | live-signal      | LONG-B   | SOXL   | DO: LONG-B SOXL | conf=high exp=+3.55% hit=59% t=+4.3
2026-12-03 14:29 UTC | live-signal      | LONG-B   | SOXL   | DO: LONG-B SOXL | conf=high exp=+3.55% hit=59% t=+4.3
2026-12-02 15:12 UTC | intraday-reversion | BUY      | AMZN   | O=264.99 entry=263.21 target=264.99 trail=$8.04
2026-12-02 14:31 UTC | live-signal      | LONG-B   | SOXL   | DO: LONG-B SOXL | conf=high exp=+3.55% hit=59% t=+4.3
2026-12-01 14:31 UTC | live-signal      | LONG-B   | SOXL   | DO: LONG-B SOXL | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-30 16:43 UTC | intraday-reversion | BUY      | TMO    | O=687.51 entry=683.27 target=687.51 trail=$19.16
2026-11-30 15:13 UTC | intraday-reversion | BUY      | DIS    | O=127.3 entry=126.79 target=127.3 trail=$2.92
2026-11-30 14:31 UTC | live-signal      | LONG-B   | TSLA   | DO: LONG-B TSLA | conf=high exp=+3.15% hit=61% t=+7.2
2026-11-30 14:31 UTC | live-signal      | LONG-B   | AVGO   | DO: LONG-B AVGO | conf=high exp=+3.15% hit=61% t=+7.2
2026-11-30 14:31 UTC | live-signal      | LONG-B   | SOXL   | DO: LONG-B SOXL | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-30 14:11 UTC | live-signal      | LONG-B   | MONDAYxBULL | DO: BUY SPY at open (favor a gap-down open — the ideal setup), SELL at close. Expected ~+0.22%. | conf=high exp=+0.22% hit=56% t=+8.7
2026-11-30 14:11 UTC | live-signal      | LONG-B   | H12-MONTHEND-LIFT | DO: BUY SPY at open, SELL at close. Universal effect — works in any regime. | conf=medium exp=+0.23% hit=55% t=+7.2
2026-11-27 14:31 UTC | live-signal      | LONG-B   | INTC   | DO: LONG-B INTC | conf=high exp=+3.15% hit=61% t=+7.2
2026-11-27 14:31 UTC | live-signal      | LONG-B   | AMD    | DO: LONG-B AMD | conf=high exp=+3.15% hit=61% t=+7.2
2026-11-27 14:31 UTC | live-signal      | LONG-B   | TQQQ   | DO: LONG-B TQQQ | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-27 14:31 UTC | live-signal      | LONG-B   | META   | DO: LONG-B META | conf=high exp=+3.15% hit=61% t=+7.2
2026-11-27 14:31 UTC | live-signal      | LONG-B   | SOXL   | DO: LONG-B SOXL | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-27 14:31 UTC | live-signal      | LONG-B   | TECL   | DO: LONG-B TECL | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-27 14:31 UTC | live-signal      | LONG-B   | CAT    | DO: LONG-B CAT | conf=high exp=+3.15% hit=61% t=+7.2
2026-11-27 14:02 UTC | live-signal      | LONG-B   | T-1xBULL | DO: BUY SPY at open, SELL at close. Expected ~+0.18% (smaller than bear-regime version). | conf=low exp=+0.18% hit=57% t=+3.1
2026-11-27 14:02 UTC | live-signal      | LONG-B   | FRIDAYxBULL | DO: BUY SPY at open, SELL at close. Expected ~+0.31%. | conf=high exp=+0.31% hit=59% t=+9.6
2026-11-27 14:02 UTC | live-signal      | LONG-B   | H12-MONTHEND-LIFT | DO: BUY SPY at open, SELL at close. Universal effect — works in any regime. | conf=medium exp=+0.23% hit=55% t=+7.2
2026-11-26 14:31 UTC | live-signal      | LONG-B   | QCOM   | DO: LONG-B QCOM | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-26 14:31 UTC | live-signal      | LONG-B   | AMD    | DO: LONG-B AMD | conf=high exp=+3.55% hit=59% t=+4.3
2026-11-26 14:31 UTC | live-signal      | LONG-B   | AMZN   | DO: LONG-B AMZN | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-26 14:31 UTC | live-signal      | LONG-B   | CAT    | DO: LONG-B CAT | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-26 14:31 UTC | live-signal      | LONG-B   | TSLA   | DO: LONG-B TSLA | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-26 14:31 UTC | live-signal      | LONG-B   | AVGO   | DO: LONG-B AVGO | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-26 14:31 UTC | live-signal      | LONG-B   | TMF    | DO: LONG-B TMF | conf=high exp=+3.15% hit=61% t=+7.2
2026-11-26 14:31 UTC | live-signal      | LONG-B   | AMZY   | DO: LONG-B AMZY | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-26 14:31 UTC | live-signal      | LONG-B   | GOOGL  | DO: LONG-B GOOGL | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-26 14:31 UTC | live-signal      | LONG-B   | GS     | DO: LONG-B GS | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-26 14:31 UTC | live-signal      | LONG-B   | NVDA   | DO: LONG-B NVDA | conf=high exp=+3.55% hit=59% t=+4.3
2026-11-26 14:31 UTC | live-signal      | LONG-B   | ORCL   | DO: LONG-B ORCL | conf=high exp=+3.55% hit=59% t=+4.3
2026-11-26 14:31 UTC | live-signal      | LONG-B   | SOXL   | DO: LONG-B SOXL | conf=high exp=+3.55% hit=59% t=+4.3
2026-11-26 14:31 UTC | live-signal      | LONG-B   | TECL   | DO: LONG-B TECL | conf=high exp=+3.55% hit=59% t=+4.3
2026-11-26 14:31 UTC | live-signal      | LONG-B   | TQQQ   | DO: LONG-B TQQQ | conf=high exp=+3.55% hit=59% t=+4.3
2026-11-26 14:31 UTC | live-signal      | LONG-B   | FAS    | DO: LONG-B FAS | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-26 14:31 UTC | live-signal      | LONG-B   | INTC   | DO: LONG-B INTC | conf=high exp=+3.55% hit=59% t=+4.3
2026-11-26 14:31 UTC | live-signal      | LONG-B   | TXN    | DO: LONG-B TXN | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-25 14:31 UTC | live-signal      | LONG-B   | NVDA   | DO: LONG-B NVDA | conf=high exp=+3.55% hit=59% t=+4.3
2026-11-25 14:31 UTC | live-signal      | LONG-B   | GOOGL  | DO: LONG-B GOOGL | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-25 14:31 UTC | live-signal      | LONG-B   | ORCL   | DO: LONG-B ORCL | conf=high exp=+3.55% hit=59% t=+4.3
2026-11-25 14:31 UTC | live-signal      | LONG-B   | INTC   | DO: LONG-B INTC | conf=high exp=+3.55% hit=59% t=+4.3
2026-11-25 14:31 UTC | live-signal      | LONG-B   | QCOM   | DO: LONG-B QCOM | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-25 14:31 UTC | live-signal      | LONG-B   | TMF    | DO: LONG-B TMF | conf=high exp=+3.15% hit=61% t=+7.2
2026-11-25 14:31 UTC | live-signal      | LONG-B   | TSLA   | DO: LONG-B TSLA | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-25 14:31 UTC | live-signal      | LONG-B   | FAS    | DO: LONG-B FAS | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-25 14:31 UTC | live-signal      | LONG-B   | GS     | DO: LONG-B GS | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-25 14:31 UTC | live-signal      | LONG-B   | AVGO   | DO: LONG-B AVGO | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-25 14:31 UTC | live-signal      | LONG-B   | CAT    | DO: LONG-B CAT | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-25 14:31 UTC | live-signal      | LONG-B   | TECL   | DO: LONG-B TECL | conf=high exp=+3.55% hit=59% t=+4.3
2026-11-25 14:31 UTC | live-signal      | LONG-B   | TQQQ   | DO: LONG-B TQQQ | conf=high exp=+3.55% hit=59% t=+4.3
2026-11-25 14:31 UTC | live-signal      | LONG-B   | AMD    | DO: LONG-B AMD | conf=high exp=+3.55% hit=59% t=+4.3
2026-11-25 14:31 UTC | live-signal      | LONG-B   | SOXL   | DO: LONG-B SOXL | conf=high exp=+3.55% hit=59% t=+4.3
2026-11-25 14:31 UTC | live-signal      | LONG-B   | AMZN   | DO: LONG-B AMZN | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-25 14:31 UTC | live-signal      | LONG-B   | AMZY   | DO: LONG-B AMZY | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-25 14:31 UTC | live-signal      | LONG-B   | TXN    | DO: LONG-B TXN | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-24 14:31 UTC | live-signal      | LONG-B   | NVDA   | DO: LONG-B NVDA | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-24 14:31 UTC | live-signal      | LONG-B   | TECL   | DO: LONG-B TECL | conf=high exp=+3.55% hit=59% t=+4.3
2026-11-24 14:31 UTC | live-signal      | LONG-B   | AVGO   | DO: LONG-B AVGO | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-24 14:31 UTC | live-signal      | LONG-B   | TQQQ   | DO: LONG-B TQQQ | conf=high exp=+3.55% hit=59% t=+4.3
2026-11-24 14:31 UTC | live-signal      | LONG-B   | AMD    | DO: LONG-B AMD | conf=high exp=+3.55% hit=59% t=+4.3
2026-11-24 14:31 UTC | live-signal      | LONG-B   | INTC   | DO: LONG-B INTC | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-24 14:31 UTC | live-signal      | LONG-B   | SOXL   | DO: LONG-B SOXL | conf=high exp=+3.55% hit=59% t=+4.3
2026-11-24 14:31 UTC | live-signal      | LONG-B   | TXN    | DO: LONG-B TXN | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-23 15:27 UTC | intraday-reversion | BUY      | COST   | O=1090.52 entry=1086.39 target=1090.52 trail=$29.88
2026-11-23 15:05 UTC | intraday-reversion | BUY      | MO     | O=73.81 entry=73.17 target=73.81 trail=$2.2
2026-11-23 14:31 UTC | live-signal      | LONG-B   | AMZN   | DO: LONG-B AMZN | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-23 14:31 UTC | live-signal      | LONG-B   | HON    | DO: LONG-B HON | conf=high exp=+3.15% hit=61% t=+7.2
2026-11-23 14:31 UTC | live-signal      | LONG-B   | META   | DO: LONG-B META | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-23 14:31 UTC | live-signal      | LONG-B   | BLK    | DO: LONG-B BLK | conf=high exp=+3.15% hit=61% t=+7.2
2026-11-23 14:31 UTC | live-signal      | LONG-B   | GOOGL  | DO: LONG-B GOOGL | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-23 14:31 UTC | live-signal      | LONG-B   | FAS    | DO: LONG-B FAS | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-23 14:31 UTC | live-signal      | LONG-B   | GE     | DO: LONG-B GE | conf=high exp=+3.15% hit=61% t=+7.2
2026-11-23 14:31 UTC | live-signal      | LONG-B   | CSCO   | DO: LONG-B CSCO | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-23 14:31 UTC | live-signal      | LONG-B   | INTC   | DO: LONG-B INTC | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-23 14:31 UTC | live-signal      | LONG-B   | MSFT   | DO: LONG-B MSFT | conf=high exp=+3.15% hit=61% t=+7.2
2026-11-23 14:31 UTC | live-signal      | LONG-B   | QCOM   | DO: LONG-B QCOM | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-23 14:31 UTC | live-signal      | LONG-B   | AMD    | DO: LONG-B AMD | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-23 14:31 UTC | live-signal      | LONG-B   | CAT    | DO: LONG-B CAT | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-23 14:31 UTC | live-signal      | LONG-B   | MS     | DO: LONG-B MS | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-23 14:31 UTC | live-signal      | LONG-B   | NFLX   | DO: LONG-B NFLX | conf=high exp=+3.15% hit=61% t=+7.2
2026-11-23 14:31 UTC | live-signal      | LONG-B   | ORCL   | DO: LONG-B ORCL | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-23 14:31 UTC | live-signal      | LONG-B   | AVGO   | DO: LONG-B AVGO | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-23 14:31 UTC | live-signal      | LONG-B   | TQQQ   | DO: LONG-B TQQQ | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-23 14:31 UTC | live-signal      | LONG-B   | TSLA   | DO: LONG-B TSLA | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-23 14:31 UTC | live-signal      | LONG-B   | GS     | DO: LONG-B GS | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-23 14:31 UTC | live-signal      | LONG-B   | SOXL   | DO: LONG-B SOXL | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-23 14:31 UTC | live-signal      | LONG-B   | TECL   | DO: LONG-B TECL | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-23 14:31 UTC | live-signal      | LONG-B   | TMO    | DO: LONG-B TMO | conf=high exp=+3.15% hit=61% t=+7.2
2026-11-23 14:31 UTC | live-signal      | LONG-B   | AMZY   | DO: LONG-B AMZY | conf=high exp=+3.15% hit=61% t=+7.2
2026-11-23 14:31 UTC | live-signal      | LONG-B   | NVDA   | DO: LONG-B NVDA | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-23 14:31 UTC | live-signal      | LONG-B   | UNH    | DO: LONG-B UNH | conf=high exp=+3.55% hit=59% t=+4.3
2026-11-23 14:31 UTC | live-signal      | LONG-B   | WFC    | DO: LONG-B WFC | conf=high exp=+3.15% hit=61% t=+7.2
2026-11-23 14:31 UTC | live-signal      | LONG-B   | TXN    | DO: LONG-B TXN | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-23 14:04 UTC | live-signal      | LONG-B   | POST-OPEXxBULL | DO: BUY SPY at open, SELL at close. Expected ~+0.46%. Strong signal, act on it. | conf=high exp=+0.46% hit=63% t=+8.7
2026-11-23 14:04 UTC | live-signal      | LONG-B   | MONDAYxBULL | DO: BUY SPY at open (favor a gap-down open — the ideal setup), SELL at close. Expected ~+0.22%. | conf=high exp=+0.22% hit=56% t=+8.7
2026-11-20 14:31 UTC | live-signal      | LONG-B   | AMD    | DO: LONG-B AMD | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-20 14:31 UTC | live-signal      | LONG-B   | TECL   | DO: LONG-B TECL | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-20 14:31 UTC | live-signal      | LONG-B   | SOXL   | DO: LONG-B SOXL | conf=high exp=+3.55% hit=59% t=+4.3
2026-11-20 14:31 UTC | live-signal      | LONG-B   | TQQQ   | DO: LONG-B TQQQ | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-19 16:40 UTC | intraday-reversion | BUY      | MSFT   | O=519.5 entry=514.51 target=519.5 trail=$27.96
2026-11-19 15:06 UTC | intraday-reversion | BUY      | MA     | O=637.05 entry=634.95 target=637.05 trail=$16.04
2026-11-19 14:31 UTC | live-signal      | LONG-B   | INTC   | DO: LONG-B INTC | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-19 14:31 UTC | live-signal      | LONG-B   | SOXL   | DO: LONG-B SOXL | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-19 14:31 UTC | live-signal      | LONG-B   | TECL   | DO: LONG-B TECL | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-19 14:31 UTC | live-signal      | LONG-B   | GOOGL  | DO: LONG-B GOOGL | conf=high exp=+3.15% hit=61% t=+7.2
2026-11-19 14:31 UTC | live-signal      | LONG-B   | TQQQ   | DO: LONG-B TQQQ | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-18 15:24 UTC | intraday-reversion | BUY      | ABBV   | O=290.0 entry=288.61 target=290.0 trail=$10.2
2026-11-18 15:08 UTC | intraday-reversion | BUY      | MA     | O=643.1 entry=638.44 target=643.1 trail=$16.16
2026-11-18 15:04 UTC | intraday-reversion | BUY      | MO     | O=76.94 entry=76.63 target=76.94 trail=$1.76
2026-11-18 14:31 UTC | live-signal      | LONG-B   | SOXL   | DO: LONG-B SOXL | conf=high exp=+3.15% hit=61% t=+7.2
2026-11-17 17:59 UTC | intraday-reversion | BUY      | CVX    | O=217.58 entry=216.04 target=217.58 trail=$7.8
2026-11-17 16:00 UTC | intraday-reversion | BUY      | BLK    | O=1195.0 entry=1180.73 target=1195.0 trail=$47.84
2026-11-17 16:00 UTC | intraday-reversion | BUY      | AMZN   | O=257.27 entry=255.97 target=257.27 trail=$7.68
2026-11-17 15:05 UTC | intraday-reversion | BUY      | UNP    | O=301.18 entry=298.58 target=301.18 trail=$8.48
2026-11-17 14:31 UTC | live-signal      | LONG-B   | NKE    | DO: LONG-B NKE | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-17 14:31 UTC | live-signal      | LONG-B   | HD     | DO: LONG-B HD | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-17 14:31 UTC | live-signal      | LONG-B   | SOXL   | DO: LONG-B SOXL | conf=high exp=+3.15% hit=61% t=+7.2
2026-11-17 14:31 UTC | live-signal      | LONG-B   | UNH    | DO: LONG-B UNH | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-16 20:09 UTC | llm-trader      | BUY      | ARM    | conf=5 entry=176.59 target=192.0 init_stop=171.76 (min(atr=15.435×2.5=38.59, 0.33×upside=5.09) | rescaled x1.00153 from fill 176.86 vs ref 176.59)
2026-11-16 20:09 UTC | llm-trader      | BUY      | NVDA   | conf=6 entry=155.82 target=175.0 init_stop=149.65 (min(atr=10.128×2.5=25.32, 0.33×upside=6.33) | rescaled x1.00109 from fill 155.99 vs ref 155.82)
2026-11-16 19:07 UTC | llm-trader      | BUY      | ARM    | conf=5 entry=176.5 target=192.0 init_stop=171.78 (min(atr=15.435×2.5=38.59, 0.33×upside=5.12) | rescaled x1.00235 from fill 176.91 vs ref 176.50)
2026-11-16 19:07 UTC | llm-trader      | BUY      | NVDA   | conf=6 entry=156.0 target=172.0 init_stop=150.73 (min(atr=10.128×2.5=25.32, 0.33×upside=5.28) | rescaled x1.00006 from fill 156.01 vs ref 156.00)
2026-11-16 18:06 UTC | llm-trader      | BUY      | NVDA   | conf=6 entry=155.93 target=172.0 init_stop=150.74 (min(atr=10.068×2.5=25.17, 0.33×upside=5.30) | rescaled x1.00071 from fill 156.04 vs ref 155.93)
2026-11-16 17:04 UTC | llm-trader      | BUY      | NVDA   | conf=6 entry=158.79 target=168.0 init_stop=155.49 (min(atr=9.907×2.5=24.77, 0.33×upside=3.04) | rescaled x0.99830 from fill 158.52 vs ref 158.79)
2026-11-16 16:34 UTC | intraday-reversion | BUY      | MRK    | O=147.9 entry=146.99 target=147.9 trail=$5.32
2026-11-16 16:34 UTC | intraday-reversion | BUY      | KO     | O=99.94 entry=99.55 target=99.94 trail=$2.48
2026-11-16 16:03 UTC | llm-trader      | BUY      | ABBV   | conf=5 entry=298.17 target=315.0 init_stop=292.68 (min(atr=6.927×2.5=17.32, 0.33×upside=5.55) | rescaled x1.00020 from fill 298.23 vs ref 298.17)
2026-11-16 16:02 UTC | llm-trader      | BUY      | NVDA   | conf=6 entry=158.92 target=175.0 init_stop=153.79 (min(atr=9.907×2.5=24.77, 0.33×upside=5.31) | rescaled x1.00120 from fill 159.11 vs ref 158.92)
2026-11-16 15:17 UTC | intraday-reversion | BUY      | BLK    | O=1212.05 entry=1206.45 target=1212.05 trail=$29.56
2026-11-16 14:31 UTC | live-signal      | LONG-B   | AMD    | DO: LONG-B AMD | conf=high exp=+3.55% hit=59% t=+4.3
2026-11-16 14:31 UTC | live-signal      | LONG-B   | TECL   | DO: LONG-B TECL | conf=high exp=+3.55% hit=59% t=+4.3
2026-11-16 14:31 UTC | live-signal      | LONG-B   | TQQQ   | DO: LONG-B TQQQ | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-16 14:31 UTC | live-signal      | LONG-B   | INTC   | DO: LONG-B INTC | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-16 14:31 UTC | live-signal      | LONG-B   | SOXL   | DO: LONG-B SOXL | conf=high exp=+3.55% hit=59% t=+4.3
2026-11-16 14:31 UTC | live-signal      | LONG-B   | AVGO   | DO: LONG-B AVGO | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-16 14:31 UTC | live-signal      | LONG-B   | TXN    | DO: LONG-B TXN | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-16 14:00 UTC | live-signal      | LONG-B   | MONDAYxBULL | DO: BUY SPY at open (favor a gap-down open — the ideal setup), SELL at close. Expected ~+0.22%. | conf=high exp=+0.22% hit=56% t=+8.7
2026-11-13 16:55 UTC | llm-trader      | BUY      | ARM    | conf=5 entry=186.14 target=205.0 init_stop=178.27 (min(atr=15.060×2.5=37.65, 0.33×upside=6.22) | rescaled x0.99081 from fill 184.43 vs ref 186.14)
2026-11-13 14:52 UTC | llm-trader      | BUY      | COF    | conf=6 entry=195.78 target=208.5 init_stop=192.33 (min(atr=6.317×2.5=15.79, 0.33×upside=4.20) | rescaled x1.00391 from fill 196.54 vs ref 195.78)
2026-11-13 14:31 UTC | live-signal      | LONG-B   | TECL   | DO: LONG-B TECL | conf=high exp=+3.55% hit=59% t=+4.3
2026-11-13 14:31 UTC | live-signal      | LONG-B   | SOXL   | DO: LONG-B SOXL | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-13 14:31 UTC | live-signal      | LONG-B   | AVGO   | DO: LONG-B AVGO | conf=high exp=+3.15% hit=61% t=+7.2
2026-11-13 14:00 UTC | live-signal      | LONG-B   | FRIDAYxBULL | DO: BUY SPY at open, SELL at close. Expected ~+0.31%. | conf=high exp=+0.31% hit=59% t=+9.6
2026-11-12 20:50 UTC | llm-trader      | BUY      | ARM    | conf=5 entry=199.46 target=215.0 init_stop=194.38 (min(atr=14.655×2.5=36.64, 0.33×upside=5.13) | rescaled x1.00025 from fill 199.51 vs ref 199.46)
2026-11-12 20:49 UTC | llm-trader      | BUY      | NVDA   | conf=6 entry=164.78 target=175.0 init_stop=161.44 (min(atr=9.937×2.5=24.84, 0.33×upside=3.37) | rescaled x1.00018 from fill 164.81 vs ref 164.78)
2026-11-12 19:47 UTC | llm-trader      | BUY      | AVGO   | conf=6 entry=347.35 target=372.0 init_stop=355.79 (min(atr=17.290×2.5=43.23, 0.33×upside=8.13) | rescaled x1.04886 from fill 364.32 vs ref 347.35)
2026-11-12 19:47 UTC | llm-trader      | BUY      | NVDA   | conf=7 entry=163.97 target=178.0 init_stop=159.08 (min(atr=9.937×2.5=24.84, 0.33×upside=4.63) | rescaled x0.99835 from fill 163.70 vs ref 163.97)
2026-11-12 18:45 UTC | llm-trader      | BUY      | NVDA   | conf=6 entry=165.03 target=178.0 init_stop=160.78 (min(atr=9.937×2.5=24.84, 0.33×upside=4.28) | rescaled x1.00020 from fill 165.06 vs ref 165.03)
2026-11-12 17:07 UTC | intraday-reversion | BUY      | DIS    | O=119.53 entry=118.95 target=119.53 trail=$3.64
2026-11-12 16:43 UTC | llm-trader      | BUY      | AAPL   | conf=5 entry=357.62 target=372.0 init_stop=352.63 (min(atr=8.340×2.5=20.85, 0.33×upside=4.75) | rescaled x0.99933 from fill 357.38 vs ref 357.62)
2026-11-12 16:42 UTC | llm-trader      | BUY      | NVDA   | conf=6 entry=164.89 target=178.0 init_stop=160.11 (min(atr=9.937×2.5=24.84, 0.33×upside=4.33) | rescaled x0.99717 from fill 164.42 vs ref 164.89)
2026-11-12 16:09 UTC | intraday-reversion | BUY      | PG     | O=169.04 entry=168.38 target=169.04 trail=$3.64
2026-11-12 14:39 UTC | llm-trader      | BUY      | ARM    | conf=6 entry=198.44 target=215.0 init_stop=195.79 (min(atr=14.555×2.5=36.39, 0.33×upside=5.46) | rescaled x1.01456 from fill 201.33 vs ref 198.44)
2026-11-12 14:31 UTC | live-signal      | LONG-B   | TQQQ   | DO: LONG-B TQQQ | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-12 14:31 UTC | live-signal      | LONG-B   | AVGO   | DO: LONG-B AVGO | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-12 14:31 UTC | live-signal      | LONG-B   | INTC   | DO: LONG-B INTC | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-12 14:31 UTC | live-signal      | LONG-B   | TECL   | DO: LONG-B TECL | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-12 14:31 UTC | live-signal      | LONG-B   | SOXL   | DO: LONG-B SOXL | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-12 14:31 UTC | live-signal      | LONG-B   | ORCL   | DO: LONG-B ORCL | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-12 14:31 UTC | live-signal      | LONG-B   | AMD    | DO: LONG-B AMD | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-12 14:31 UTC | live-signal      | LONG-B   | TXN    | DO: LONG-B TXN | conf=high exp=+3.15% hit=61% t=+7.2
2026-11-11 20:35 UTC | llm-trader      | BUY      | TTD    | conf=4 entry=15.995 target=17.5 init_stop=15.5 (min(atr=0.814×2.5=2.04, 0.33×upside=0.50) | rescaled x0.99969 from fill 15.99 vs ref 15.99)
2026-11-11 20:35 UTC | llm-trader      | BUY      | NVDA   | conf=5 entry=174.6284 target=195.0 init_stop=167.85 (min(atr=8.722×2.5=21.81, 0.33×upside=6.72) | rescaled x0.99964 from fill 174.56 vs ref 174.63)
2026-11-11 20:34 UTC | llm-trader      | BUY      | ARM    | conf=6 entry=203.12 target=218.5 init_stop=198.44 (min(atr=14.899×2.5=37.25, 0.33×upside=5.08) | rescaled x1.00202 from fill 203.53 vs ref 203.12)
2026-11-11 19:32 UTC | llm-trader      | BUY      | AAPL   | conf=6 entry=354.98 target=372.0 init_stop=349.46 (min(atr=8.580×2.5=21.45, 0.33×upside=5.62) | rescaled x1.00028 from fill 355.08 vs ref 354.98)
2026-11-11 19:32 UTC | llm-trader      | BUY      | TSLA   | conf=7 entry=392.59 target=425.0 init_stop=381.95 (min(atr=17.774×2.5=44.43, 0.33×upside=10.70) | rescaled x1.00015 from fill 392.65 vs ref 392.59)
2026-11-11 17:25 UTC | llm-trader      | BUY      | NVDA   | conf=6 entry=176.29 target=195.0 init_stop=169.99 (min(atr=8.669×2.5=21.67, 0.33×upside=6.17) | rescaled x0.99926 from fill 176.16 vs ref 176.29)
2026-11-11 16:23 UTC | llm-trader      | BUY      | CHTR   | conf=6 entry=132.56 target=142.0 init_stop=129.8 (min(atr=6.522×2.5=16.30, 0.33×upside=3.12) | rescaled x1.00279 from fill 132.93 vs ref 132.56)
2026-11-11 16:23 UTC | llm-trader      | BUY      | ARM    | conf=5 entry=203.26 target=220.0 init_stop=197.51 (min(atr=14.609×2.5=36.52, 0.33×upside=5.52) | rescaled x0.99882 from fill 203.02 vs ref 203.26)
2026-11-11 16:22 UTC | llm-trader      | BUY      | TTD    | conf=6 entry=15.985 target=17.6 init_stop=15.38 (min(atr=0.814×2.5=2.04, 0.33×upside=0.53) | rescaled x0.99567 from fill 15.92 vs ref 15.98)
2026-11-11 15:21 UTC | llm-trader      | BUY      | AMD    | conf=6 entry=537.56 target=565.0 init_stop=529.27 (min(atr=39.264×2.5=98.16, 0.33×upside=9.06) | rescaled x1.00145 from fill 538.34 vs ref 537.56)
2026-11-11 15:21 UTC | llm-trader      | BUY      | AAPL   | conf=6 entry=353.74 target=368.0 init_stop=348.78 (min(atr=8.516×2.5=21.29, 0.33×upside=4.71) | rescaled x0.99929 from fill 353.49 vs ref 353.74)
2026-11-11 15:20 UTC | llm-trader      | BUY      | NVDA   | conf=7 entry=172.53 target=184.0 init_stop=168.96 (min(atr=8.550×2.5=21.38, 0.33×upside=3.79) | rescaled x1.00133 from fill 172.76 vs ref 172.53)
2026-11-11 14:31 UTC | live-signal      | LONG-B   | TMF    | DO: LONG-B TMF | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-11 14:31 UTC | live-signal      | LONG-B   | SOXL   | DO: LONG-B SOXL | conf=high exp=+3.55% hit=59% t=+4.3
2026-11-11 14:31 UTC | live-signal      | LONG-B   | ERX    | DO: LONG-B ERX | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-11 14:31 UTC | live-signal      | LONG-B   | CAT    | DO: LONG-B CAT | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-11 14:31 UTC | live-signal      | LONG-B   | TECL   | DO: LONG-B TECL | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-09 20:15 UTC | llm-trader      | BUY      | NVDA   | conf=8 entry=177.56 target=205.0 init_stop=168.69 (min(atr=8.635×2.5=21.59, 0.33×upside=9.06) | rescaled x1.00115 from fill 177.76 vs ref 177.56)
2026-11-09 19:12 UTC | llm-trader      | BUY      | NVDA   | conf=6 entry=176.6 target=188.0 init_stop=172.31 (min(atr=8.635×2.5=21.59, 0.33×upside=3.76) | rescaled x0.99694 from fill 176.06 vs ref 176.60)
2026-11-09 18:10 UTC | llm-trader      | BUY      | NVDA   | conf=6 entry=176.55 target=184.0 init_stop=174.21 (min(atr=8.635×2.5=21.59, 0.33×upside=2.46) | rescaled x1.00068 from fill 176.67 vs ref 176.55)
2026-11-09 17:07 UTC | llm-trader      | BUY      | NVDA   | conf=6 entry=177.05 target=192.0 init_stop=172.14 (min(atr=8.635×2.5=21.59, 0.33×upside=4.93) | rescaled x1.00014 from fill 177.07 vs ref 177.05)
2026-11-09 16:03 UTC | llm-trader      | BUY      | NVDA   | conf=6 entry=179.09 target=186.5 init_stop=176.07 (min(atr=8.635×2.5=21.59, 0.33×upside=2.45) | rescaled x0.99676 from fill 178.51 vs ref 179.09)
2026-11-09 15:00 UTC | llm-trader      | BUY      | ABNB   | conf=7 entry=194.305 target=208.0 init_stop=190.17 (min(atr=6.793×2.5=16.98, 0.33×upside=4.52) | rescaled x1.00198 from fill 194.69 vs ref 194.31)
2026-11-09 14:31 UTC | live-signal      | LONG-B   | AMD    | DO: LONG-B AMD | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-09 14:31 UTC | live-signal      | LONG-B   | TECL   | DO: LONG-B TECL | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-09 14:31 UTC | live-signal      | LONG-B   | TQQQ   | DO: LONG-B TQQQ | conf=high exp=+3.15% hit=61% t=+7.2
2026-11-09 14:31 UTC | live-signal      | LONG-B   | CAT    | DO: LONG-B CAT | conf=high exp=+3.15% hit=61% t=+7.2
2026-11-09 14:31 UTC | live-signal      | LONG-B   | ADBE   | DO: LONG-B ADBE | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-09 14:31 UTC | live-signal      | LONG-B   | AVGO   | DO: LONG-B AVGO | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-09 14:31 UTC | live-signal      | LONG-B   | FAS    | DO: LONG-B FAS | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-09 14:31 UTC | live-signal      | LONG-B   | INTC   | DO: LONG-B INTC | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-09 14:31 UTC | live-signal      | LONG-B   | ORCL   | DO: LONG-B ORCL | conf=high exp=+3.15% hit=61% t=+7.2
2026-11-09 14:31 UTC | live-signal      | LONG-B   | NKE    | DO: LONG-B NKE | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-09 14:31 UTC | live-signal      | LONG-B   | NVDA   | DO: LONG-B NVDA | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-09 14:31 UTC | live-signal      | LONG-B   | SOXL   | DO: LONG-B SOXL | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-09 14:00 UTC | live-signal      | LONG-B   | MONDAYxBULL | DO: BUY SPY at open (favor a gap-down open — the ideal setup), SELL at close. Expected ~+0.22%. | conf=high exp=+0.22% hit=56% t=+8.7
2026-11-06 19:56 UTC | llm-trader      | BUY      | ABNB   | conf=6 entry=191.13 target=205.0 init_stop=187.07 (min(atr=6.663×2.5=16.66, 0.33×upside=4.58) | rescaled x1.00280 from fill 191.66 vs ref 191.13)
2026-11-06 18:54 UTC | llm-trader      | BUY      | ABNB   | conf=7 entry=190.0 target=205.0 init_stop=185.25 (min(atr=6.663×2.5=16.66, 0.33×upside=4.95) | rescaled x1.00111 from fill 190.21 vs ref 190.00)
2026-11-06 17:53 UTC | llm-trader      | BUY      | ARM    | conf=7 entry=170.2 target=182.0 init_stop=166.38 (min(atr=14.928×2.5=37.32, 0.33×upside=3.89) | rescaled x1.00041 from fill 170.27 vs ref 170.20)
2026-11-06 14:31 UTC | live-signal      | LONG-B   | QCOM   | DO: LONG-B QCOM | conf=high exp=+3.55% hit=59% t=+4.3
2026-11-06 14:31 UTC | live-signal      | LONG-B   | AMD    | DO: LONG-B AMD | conf=high exp=+3.55% hit=59% t=+4.3
2026-11-06 14:31 UTC | live-signal      | LONG-B   | FAS    | DO: LONG-B FAS | conf=high exp=+3.15% hit=61% t=+7.2
2026-11-06 14:31 UTC | live-signal      | LONG-B   | SOXL   | DO: LONG-B SOXL | conf=high exp=+3.55% hit=59% t=+4.3
2026-11-06 14:31 UTC | live-signal      | LONG-B   | TQQQ   | DO: LONG-B TQQQ | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-06 14:31 UTC | live-signal      | LONG-B   | AVGO   | DO: LONG-B AVGO | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-06 14:31 UTC | live-signal      | LONG-B   | TECL   | DO: LONG-B TECL | conf=high exp=+3.55% hit=59% t=+4.3
2026-11-06 14:31 UTC | live-signal      | LONG-B   | INTC   | DO: LONG-B INTC | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-06 14:31 UTC | live-signal      | LONG-B   | CSCO   | DO: LONG-B CSCO | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-06 14:31 UTC | live-signal      | LONG-B   | TXN    | DO: LONG-B TXN | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-06 14:00 UTC | live-signal      | LONG-B   | FRIDAYxBULL | DO: BUY SPY at open, SELL at close. Expected ~+0.31%. | conf=high exp=+0.31% hit=59% t=+9.6
2026-11-05 20:45 UTC | llm-trader      | BUY      | COST   | conf=7 entry=1065.61 target=1120.0 init_stop=1047.73 (min(atr=20.770×2.5=51.93, 0.33×upside=17.95) | rescaled x1.00007 from fill 1065.68 vs ref 1065.61)
2026-11-05 18:42 UTC | llm-trader      | BUY      | COST   | conf=7 entry=1066.86 target=1120.0 init_stop=1048.59 (min(atr=20.770×2.5=51.93, 0.33×upside=17.54) | rescaled x0.99931 from fill 1066.12 vs ref 1066.86)
2026-11-05 17:40 UTC | llm-trader      | BUY      | AMD    | conf=5 entry=417.2 target=460.0 init_stop=401.46 (min(atr=36.729×2.5=91.82, 0.33×upside=14.12) | rescaled x0.99597 from fill 415.52 vs ref 417.20)
2026-11-05 16:39 UTC | llm-trader      | BUY      | NVDA   | conf=6 entry=187.12 target=204.5 init_stop=181.21 (min(atr=7.489×2.5=18.72, 0.33×upside=5.74) | rescaled x0.99906 from fill 186.94 vs ref 187.12)
2026-11-05 14:36 UTC | llm-trader      | BUY      | JPM    | conf=7 entry=343.39 target=358.0 init_stop=338.57 [parent placed, awaiting fill]
2026-11-05 14:31 UTC | live-signal      | LONG-B   | HD     | DO: LONG-B HD | conf=high exp=+3.15% hit=61% t=+7.2
2026-11-05 14:31 UTC | live-signal      | LONG-B   | INTC   | DO: LONG-B INTC | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-05 14:31 UTC | live-signal      | LONG-B   | AMZN   | DO: LONG-B AMZN | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-05 14:31 UTC | live-signal      | LONG-B   | CRM    | DO: LONG-B CRM | conf=high exp=+3.15% hit=61% t=+7.2
2026-11-05 14:31 UTC | live-signal      | LONG-B   | META   | DO: LONG-B META | conf=high exp=+3.15% hit=61% t=+7.2
2026-11-05 14:31 UTC | live-signal      | LONG-B   | SOXL   | DO: LONG-B SOXL | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-05 14:31 UTC | live-signal      | LONG-B   | ORCL   | DO: LONG-B ORCL | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-05 14:31 UTC | live-signal      | LONG-B   | TSLA   | DO: LONG-B TSLA | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-05 14:31 UTC | live-signal      | LONG-B   | BAC    | DO: LONG-B BAC | conf=high exp=+3.15% hit=61% t=+7.2
2026-11-05 14:31 UTC | live-signal      | LONG-B   | FAS    | DO: LONG-B FAS | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-05 14:31 UTC | live-signal      | LONG-B   | MSFT   | DO: LONG-B MSFT | conf=high exp=+3.15% hit=61% t=+7.2
2026-11-04 20:34 UTC | llm-trader      | BUY      | JPM    | conf=7 entry=343.32 target=365.0 init_stop=344.08 (min(atr=6.897×2.5=17.24, 0.33×upside=7.15) | rescaled x1.02353 from fill 351.40 vs ref 343.32)
2026-11-04 19:32 UTC | llm-trader      | BUY      | AAPL   | conf=6 entry=353.06 target=385.0 init_stop=342.33 (min(atr=8.562×2.5=21.40, 0.33×upside=10.54) | rescaled x0.99943 from fill 352.86 vs ref 353.06)
2026-11-04 19:32 UTC | llm-trader      | BUY      | MSFT   | conf=7 entry=555.33 target=610.0 init_stop=536.72 (min(atr=14.658×2.5=36.64, 0.33×upside=18.04) | rescaled x0.99894 from fill 554.74 vs ref 555.33)
2026-11-04 18:30 UTC | llm-trader      | BUY      | JPM    | conf=6 entry=343.31 target=358.0 init_stop=346.0 (min(atr=6.897×2.5=17.24, 0.33×upside=4.85) | rescaled x1.02228 from fill 350.96 vs ref 343.31)
2026-11-04 17:26 UTC | llm-trader      | BUY      | MSFT   | conf=8 entry=556.12 target=590.0 init_stop=544.55 (min(atr=14.658×2.5=36.64, 0.33×upside=11.18) | rescaled x0.99928 from fill 555.72 vs ref 556.12)
2026-11-04 17:25 UTC | llm-trader      | BUY      | AAPL   | conf=6 entry=353.48 target=375.0 init_stop=346.31 (min(atr=8.562×2.5=21.40, 0.33×upside=7.10) | rescaled x0.99980 from fill 353.41 vs ref 353.48)
2026-11-04 16:24 UTC | llm-trader      | BUY      | BKNG   | conf=7 entry=171.49 target=185.0 init_stop=166.56 (min(atr=6.190×2.5=15.48, 0.33×upside=4.46) | rescaled x0.99717 from fill 171.00 vs ref 171.49)
2026-11-04 14:31 UTC | live-signal      | LONG-B   | SOXL   | DO: LONG-B SOXL | conf=high exp=+3.35% hit=59% t=+4.3
2026-11-04 14:31 UTC | live-signal      | LONG-B   | AAPL   | DO: LONG-B AAPL | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-03 20:21 UTC | llm-trader      | BUY      | INTC   | conf=7 entry=60.225 target=72.0 init_stop=56.36 (min(atr=6.555×2.5=16.39, 0.33×upside=3.89) | rescaled x1.00042 from fill 60.25 vs ref 60.23)
2026-11-03 20:20 UTC | llm-trader      | BUY      | AAPL   | conf=6 entry=331.24 target=348.0 init_stop=325.82 (min(atr=7.445×2.5=18.61, 0.33×upside=5.53) | rescaled x1.00033 from fill 331.35 vs ref 331.24)
2026-11-03 19:18 UTC | llm-trader      | BUY      | AAPL   | conf=6 entry=325.58 target=345.0 init_stop=325.61 (min(atr=7.445×2.5=18.61, 0.33×upside=6.41) | rescaled x1.02018 from fill 332.15 vs ref 325.58)
2026-11-03 18:16 UTC | llm-trader      | BUY      | AAPL   | conf=6 entry=329.77 target=340.0 init_stop=328.58 (min(atr=7.445×2.5=18.61, 0.33×upside=3.38) | rescaled x1.00670 from fill 331.98 vs ref 329.77)
2026-11-03 17:13 UTC | llm-trader      | BUY      | AAPL   | conf=6 entry=331.72 target=348.0 init_stop=326.12 (min(atr=7.445×2.5=18.61, 0.33×upside=5.37) | rescaled x0.99931 from fill 331.49 vs ref 331.72)
2026-11-03 16:12 UTC | llm-trader      | BUY      | AAPL   | conf=6 entry=329.77 target=345.0 init_stop=325.2 (min(atr=7.445×2.5=18.61, 0.33×upside=5.03) | rescaled x1.00143 from fill 330.24 vs ref 329.77)
2026-11-03 16:02 UTC | intraday-reversion | BUY      | PFE    | O=30.68 entry=30.3 target=30.68 trail=$1.52
2026-11-03 15:10 UTC | llm-trader      | BUY      | PLTR   | conf=7 entry=170.06 target=183.8 init_stop=165.33 (min(atr=9.594×2.5=23.98, 0.33×upside=4.53) | rescaled x0.99879 from fill 169.85 vs ref 170.06)
2026-11-03 14:31 UTC | live-signal      | LONG-B   | ORCL   | DO: LONG-B ORCL | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-03 14:31 UTC | live-signal      | LONG-B   | ERX    | DO: LONG-B ERX | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-03 14:31 UTC | live-signal      | LONG-B   | SOXL   | DO: LONG-B SOXL | conf=high exp=+3.15% hit=61% t=+7.2
2026-11-02 18:06 UTC | llm-trader      | BUY      | ABNB   | conf=6 entry=168.82 target=179.0 init_stop=168.6 (min(atr=4.374×2.5=10.94, 0.33×upside=3.36) | rescaled x1.01896 from fill 172.02 vs ref 168.82)
2026-11-02 17:11 UTC | intraday-reversion | BUY      | MSFT   | O=523.9 entry=521.09 target=523.9 trail=$18.32
2026-11-02 15:06 UTC | intraday-reversion | BUY      | MRK    | O=148.82 entry=147.88 target=148.82 trail=$5.8
2026-11-02 15:05 UTC | intraday-reversion | BUY      | PFE    | O=30.45 entry=30.26 target=30.45 trail=$0.76
2026-11-02 14:31 UTC | live-signal      | LONG-B   | LLY    | DO: LONG-B LLY | conf=high exp=+3.15% hit=61% t=+7.2
2026-11-02 14:31 UTC | live-signal      | LONG-B   | CAT    | DO: LONG-B CAT | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-02 14:31 UTC | live-signal      | LONG-B   | SOXL   | DO: LONG-B SOXL | conf=high exp=+3.55% hit=59% t=+4.3
2026-11-02 14:31 UTC | live-signal      | LONG-B   | TQQQ   | DO: LONG-B TQQQ | conf=high exp=+3.55% hit=59% t=+4.3
2026-11-02 14:31 UTC | live-signal      | LONG-B   | ORCL   | DO: LONG-B ORCL | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-02 14:31 UTC | live-signal      | LONG-B   | INTC   | DO: LONG-B INTC | conf=high exp=+3.55% hit=59% t=+4.3
2026-11-02 14:31 UTC | live-signal      | LONG-B   | AMD    | DO: LONG-B AMD | conf=high exp=+3.55% hit=59% t=+4.3
2026-11-02 14:31 UTC | live-signal      | LONG-B   | AVGO   | DO: LONG-B AVGO | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-02 14:31 UTC | live-signal      | LONG-B   | QCOM   | DO: LONG-B QCOM | conf=high exp=+3.55% hit=59% t=+4.3
2026-11-02 14:31 UTC | live-signal      | LONG-B   | TECL   | DO: LONG-B TECL | conf=high exp=+3.55% hit=59% t=+4.3
2026-11-02 14:31 UTC | live-signal      | LONG-B   | AMZN   | DO: LONG-B AMZN | conf=high exp=+2.77% hit=60% t=+6.2
2026-11-02 14:01 UTC | live-signal      | LONG-B   | MONDAYxBULL | DO: BUY SPY at open (favor a gap-down open — the ideal setup), SELL at close. Expected ~+0.22%. | conf=high exp=+0.22% hit=56% t=+8.7
2026-10-30 18:58 UTC | llm-trader      | BUY      | ILMN   | conf=7 entry=244.9 target=260.0 init_stop=230.34 (min(atr=18.023×2.5=45.06, 0.33×upside=4.98) | rescaled x0.96007 from fill 235.12 vs ref 244.90)
2026-10-30 17:56 UTC | llm-trader      | BUY      | AMZN   | conf=5 entry=238.845 target=265.0 init_stop=230.51 (min(atr=7.546×2.5=18.86, 0.33×upside=8.63) | rescaled x1.00132 from fill 239.16 vs ref 238.84)
2026-10-30 14:52 UTC | llm-trader      | BUY      | GOOGL  | conf=6 entry=281.4368 target=305.0 init_stop=273.16 (min(atr=10.111×2.5=25.28, 0.33×upside=7.78) | rescaled x0.99816 from fill 280.92 vs ref 281.44)
2026-10-30 14:51 UTC | llm-trader      | BUY      | INTC   | conf=7 entry=67.235 target=78.5 init_stop=63.1 (min(atr=6.791×2.5=16.98, 0.33×upside=3.72) | rescaled x0.99338 from fill 66.79 vs ref 67.23)
2026-10-30 14:31 UTC | intraday-reversion | BUY      | MRK    | O=149.55 entry=147.91 target=149.55 trail=$7.2
2026-10-30 14:08 UTC | intraday-reversion | BUY      | PM     | O=212.67 entry=210.71 target=212.67 trail=$6.72
2026-10-30 14:07 UTC | intraday-reversion | BUY      | KO     | O=94.52 entry=94.25 target=94.52 trail=$2.24
2026-10-30 14:03 UTC | intraday-reversion | BUY      | JNJ    | O=280.0 entry=278.38 target=280.0 trail=$8.08
2026-10-30 13:50 UTC | llm-trader      | BUY      | JPM    | conf=6 entry=344.11 target=375.0 init_stop=327.52 (min(atr=6.212×2.5=15.53, 0.33×upside=10.19) | rescaled x0.98082 from fill 337.51 vs ref 344.11)
2026-10-30 13:31 UTC | live-signal      | LONG-B   | TQQQ   | DO: LONG-B TQQQ | conf=high exp=+2.77% hit=60% t=+6.2
2026-10-30 13:31 UTC | live-signal      | LONG-B   | CAT    | DO: LONG-B CAT | conf=high exp=+3.55% hit=59% t=+4.3
2026-10-30 13:31 UTC | live-signal      | LONG-B   | CRM    | DO: LONG-B CRM | conf=high exp=+2.77% hit=60% t=+6.2
2026-10-30 13:31 UTC | live-signal      | LONG-B   | GOOGL  | DO: LONG-B GOOGL | conf=high exp=+3.55% hit=59% t=+4.3
2026-10-30 13:31 UTC | live-signal      | LONG-B   | LLY    | DO: LONG-B LLY | conf=high exp=+3.15% hit=61% t=+7.2
2026-10-30 13:31 UTC | live-signal      | LONG-B   | TECL   | DO: LONG-B TECL | conf=high exp=+2.77% hit=60% t=+6.2
2026-10-30 13:31 UTC | live-signal      | LONG-B   | AMZN   | DO: LONG-B AMZN | conf=high exp=+2.77% hit=60% t=+6.2
2026-10-30 13:31 UTC | live-signal      | LONG-B   | FAS    | DO: LONG-B FAS | conf=high exp=+3.15% hit=61% t=+7.2
2026-10-30 13:31 UTC | live-signal      | LONG-B   | SOXL   | DO: LONG-B SOXL | conf=high exp=+3.55% hit=59% t=+4.3
2026-10-30 13:03 UTC | live-signal      | LONG-B   | FRIDAYxBULL | DO: BUY SPY at open, SELL at close. Expected ~+0.31%. | conf=high exp=+0.31% hit=59% t=+9.6
2026-10-29 18:43 UTC | llm-trader      | BUY      | LULU   | conf=6 entry=105.03 target=114.6 init_stop=106.42 (min(atr=3.847×2.5=9.62, 0.33×upside=3.16) | rescaled x1.04465 from fill 109.72 vs ref 105.03)
2026-10-29 14:31 UTC | llm-trader      | BUY      | VRTX   | conf=6 entry=520.83 target=560.0 init_stop=529.77 (min(atr=14.653×2.5=36.63, 0.33×upside=12.93) | rescaled x1.04307 from fill 543.26 vs ref 520.83)
2026-10-29 14:31 UTC | intraday-reversion | BUY      | PFE    | O=29.93 entry=29.78 target=29.93 trail=$1.0
2026-10-22 19:58 UTC | llm-trader      | BUY      | CSX    | conf=8 entry=51.685 target=57.5 init_stop=49.8 (min(atr=0.933×2.5=2.33, 0.33×upside=1.92) | rescaled x1.00055 from fill 51.71 vs ref 51.69)
2026-10-22 18:55 UTC | llm-trader      | BUY      | META   | conf=6 entry=650.0 target=695.0 init_stop=626.65 (min(atr=25.302×2.5=63.26, 0.33×upside=14.85) | rescaled x0.98662 from fill 641.30 vs ref 650.00)
2026-10-22 18:55 UTC | llm-trader      | BUY      | CSX    | conf=7 entry=50.1 target=53.2 init_stop=50.49 (min(atr=0.924×2.5=2.31, 0.33×upside=1.02) | rescaled x1.02874 from fill 51.54 vs ref 50.10)
2026-10-22 15:45 UTC | llm-trader      | BUY      | META   | conf=7 entry=658.23 target=710.0 init_stop=641.71 (min(atr=24.766×2.5=61.92, 0.33×upside=17.08) | rescaled x1.00088 from fill 658.81 vs ref 658.23)
2026-10-22 14:42 UTC | llm-trader      | BUY      | META   | conf=7 entry=655.66 target=720.0 init_stop=631.35 (min(atr=24.766×2.5=61.92, 0.33×upside=21.23) | rescaled x0.99515 from fill 652.48 vs ref 655.66)
2026-10-22 14:33 UTC | intraday-reversion | BUY      | AAPL   | O=344.88 entry=342.7 target=344.88 trail=$9.6
2026-10-22 14:12 UTC | intraday-reversion | BUY      | TMO    | O=691.7 entry=684.25 target=691.7 trail=$46.0
2026-10-22 13:31 UTC | live-signal      | LONG-B   | INTC   | DO: LONG-B INTC | conf=high exp=+3.55% hit=59% t=+4.3
2026-10-22 13:31 UTC | live-signal      | LONG-B   | TSLA   | DO: LONG-B TSLA | conf=high exp=+2.77% hit=60% t=+6.2
2026-10-21 18:37 UTC | llm-trader      | BUY      | FAST   | conf=6 entry=50.19 target=53.25 init_stop=51.76 (min(atr=1.294×2.5=3.23, 0.33×upside=1.01) | rescaled x1.05240 from fill 52.82 vs ref 50.19)
2026-10-21 17:35 UTC | llm-trader      | BUY      | COF    | conf=6 entry=209.49 target=235.0 init_stop=200.9 (min(atr=4.880×2.5=12.20, 0.33×upside=8.42) | rescaled x0.99914 from fill 209.31 vs ref 209.49)
2026-10-21 15:32 UTC | llm-trader      | BUY      | NFLX   | conf=5 entry=65.34 target=71.5 init_stop=63.36 (min(atr=1.936×2.5=4.84, 0.33×upside=2.03) | rescaled x1.00077 from fill 65.39 vs ref 65.34)
2026-10-21 15:32 UTC | llm-trader      | BUY      | COF    | conf=7 entry=210.58 target=224.0 init_stop=206.13 (min(atr=4.880×2.5=12.20, 0.33×upside=4.43) | rescaled x0.99991 from fill 210.56 vs ref 210.58)
2026-10-21 14:30 UTC | llm-trader      | BUY      | GOOG   | conf=6 entry=343.95 target=358.0 init_stop=323.28 (min(atr=8.191×2.5=20.48, 0.33×upside=4.64) | rescaled x0.95275 from fill 327.70 vs ref 343.95)
2026-10-21 14:29 UTC | llm-trader      | BUY      | COF    | conf=7 entry=207.51 target=216.8 init_stop=207.82 (min(atr=4.831×2.5=12.08, 0.33×upside=3.07) | rescaled x1.01653 from fill 210.94 vs ref 207.51)
2026-10-21 13:31 UTC | live-signal      | LONG-B   | T      | DO: LONG-B T | conf=high exp=+3.55% hit=59% t=+4.3
2026-10-20 19:28 UTC | llm-trader      | BUY      | IBM    | conf=7 entry=230.95 target=248.0 init_stop=235.58 (min(atr=6.015×2.5=15.04, 0.33×upside=5.63) | rescaled x1.04555 from fill 241.47 vs ref 230.95)
2026-10-20 18:26 UTC | llm-trader      | BUY      | IBM    | conf=5 entry=230.93 target=241.0 init_stop=237.25 (min(atr=5.973×2.5=14.93, 0.33×upside=3.32) | rescaled x1.04235 from fill 240.71 vs ref 230.93)
2026-10-20 18:25 UTC | llm-trader      | BUY      | META   | conf=6 entry=689.65 target=720.0 init_stop=679.67 (min(atr=24.048×2.5=60.12, 0.33×upside=10.02) | rescaled x1.00006 from fill 689.69 vs ref 689.65)
2026-10-20 14:08 UTC | intraday-reversion | BUY      | PM     | O=201.86 entry=200.53 target=201.86 trail=$4.68
2026-10-20 13:31 UTC | live-signal      | LONG-B   | AVGO   | DO: LONG-B AVGO | conf=high exp=+3.15% hit=61% t=+7.2
2026-10-20 13:31 UTC | live-signal      | LONG-B   | INTC   | DO: LONG-B INTC | conf=high exp=+3.35% hit=59% t=+4.3
2026-10-19 19:16 UTC | llm-trader      | BUY      | TSLA   | conf=5 entry=368.89 target=395.0 init_stop=360.26 (min(atr=11.723×2.5=29.31, 0.33×upside=8.62) | rescaled x0.99997 from fill 368.88 vs ref 368.89)
2026-10-19 19:16 UTC | llm-trader      | BUY      | ARM    | conf=7 entry=230.91 target=248.0 init_stop=225.52 (min(atr=16.809×2.5=42.02, 0.33×upside=5.64) | rescaled x1.00113 from fill 231.17 vs ref 230.91)
2026-10-19 18:14 UTC | llm-trader      | BUY      | CCEP   | conf=7 entry=112.24 target=120.0 init_stop=109.72 (min(atr=2.068×2.5=5.17, 0.33×upside=2.56) | rescaled x1.00036 from fill 112.28 vs ref 112.24)
2026-10-19 17:09 UTC | llm-trader      | BUY      | LMT    | conf=6 entry=546.87 target=585.0 init_stop=539.61 (min(atr=10.925×2.5=27.31, 0.33×upside=12.58) | rescaled x1.00997 from fill 552.32 vs ref 546.87)
2026-10-19 17:09 UTC | llm-trader      | BUY      | MNST   | conf=6 entry=45.26 target=49.5 init_stop=45.52 (min(atr=1.094×2.5=2.74, 0.33×upside=1.40) | rescaled x1.03778 from fill 46.97 vs ref 45.26)
2026-10-19 16:07 UTC | llm-trader      | BUY      | BAC    | conf=5 entry=50.64 target=57.5 init_stop=48.33 (min(atr=1.187×2.5=2.97, 0.33×upside=2.26) | rescaled x0.99901 from fill 50.59 vs ref 50.64)
2026-10-19 16:07 UTC | llm-trader      | BUY      | PANW   | conf=5 entry=349.82 target=375.0 init_stop=341.88 (min(atr=18.051×2.5=45.13, 0.33×upside=8.31) | rescaled x1.00109 from fill 350.20 vs ref 349.82)
2026-10-19 15:05 UTC | llm-trader      | BUY      | CRWD   | conf=6 entry=229.43 target=255.0 init_stop=221.38 (min(atr=11.413×2.5=28.53, 0.33×upside=8.44) | rescaled x1.00174 from fill 229.83 vs ref 229.43)
2026-10-19 15:05 UTC | llm-trader      | BUY      | SCHW   | conf=7 entry=90.27 target=98.5 init_stop=87.57 (min(atr=2.111×2.5=5.28, 0.33×upside=2.72) | rescaled x1.00022 from fill 90.29 vs ref 90.27)
2026-10-19 14:03 UTC | llm-trader      | BUY      | AMD    | conf=6 entry=527.03 target=560.0 init_stop=530.99 (min(atr=26.202×2.5=65.51, 0.33×upside=10.88) | rescaled x1.02875 from fill 542.18 vs ref 527.03)
2026-10-19 13:31 UTC | live-signal      | LONG-B   | AMD    | DO: LONG-B AMD | conf=high exp=+3.15% hit=61% t=+7.2
2026-10-19 13:31 UTC | live-signal      | LONG-B   | NFLX   | DO: LONG-B NFLX | conf=high exp=+2.77% hit=60% t=+6.2
2026-10-19 13:00 UTC | live-signal      | LONG-B   | POST-OPEXxBULL | DO: BUY SPY at open, SELL at close. Expected ~+0.46%. Strong signal, act on it. | conf=high exp=+0.46% hit=63% t=+8.7
2026-10-19 13:00 UTC | live-signal      | LONG-B   | MONDAYxBULL | DO: BUY SPY at open (favor a gap-down open — the ideal setup), SELL at close. Expected ~+0.22%. | conf=high exp=+0.22% hit=56% t=+8.7
2026-10-16 20:01 UTC | llm-trader      | BUY      | BLK    | conf=5 entry=1102.46 target=1175.0 init_stop=1078.52 [parent placed, awaiting fill]
2026-10-16 20:01 UTC | llm-trader      | BUY      | IDXX   | conf=6 entry=544.27 target=610.0 init_stop=522.58 [parent placed, awaiting fill]
2026-10-16 16:56 UTC | llm-trader      | BUY      | CRWD   | conf=5 entry=227.08 target=265.0 init_stop=215.03 (min(atr=11.497×2.5=28.74, 0.33×upside=12.51) | rescaled x1.00216 from fill 227.57 vs ref 227.08)
2026-10-16 16:55 UTC | llm-trader      | BUY      | IDXX   | conf=6 entry=563.11 target=620.0 init_stop=545.2 (min(atr=12.933×2.5=32.33, 0.33×upside=18.77) | rescaled x1.00158 from fill 564.00 vs ref 563.11)
2026-10-16 16:06 UTC | intraday-reversion | BUY      | MA     | O=619.36 entry=617.41 target=619.36 trail=$12.52
2026-10-16 15:54 UTC | llm-trader      | BUY      | CRWD   | conf=7 entry=226.65 target=245.0 init_stop=220.64 (min(atr=11.497×2.5=28.74, 0.33×upside=6.06) | rescaled x1.00024 from fill 226.71 vs ref 226.65)
2026-10-16 15:18 UTC | intraday-reversion | BUY      | TMO    | O=692.26 entry=687.86 target=692.26 trail=$27.76
2026-10-16 14:52 UTC | llm-trader      | BUY      | IDXX   | conf=6 entry=544.1 target=590.0 init_stop=544.55 (min(atr=12.851×2.5=32.13, 0.33×upside=15.15) | rescaled x1.02950 from fill 560.15 vs ref 544.10)
2026-10-16 14:52 UTC | llm-trader      | BUY      | AMD    | conf=6 entry=547.6 target=595.0 init_stop=529.97 (min(atr=25.148×2.5=62.87, 0.33×upside=15.64) | rescaled x0.99626 from fill 545.55 vs ref 547.60)
2026-10-16 13:50 UTC | llm-trader      | BUY      | LLY    | conf=5 entry=1260.17 target=1380.0 init_stop=1221.08 (min(atr=36.685×2.5=91.71, 0.33×upside=39.54) | rescaled x1.00037 from fill 1260.63 vs ref 1260.17)
2026-10-16 13:50 UTC | llm-trader      | BUY      | BLK    | conf=5 entry=1143.12 target=1250.0 init_stop=1108.2 (min(atr=25.823×2.5=64.56, 0.33×upside=35.27) | rescaled x1.00031 from fill 1143.48 vs ref 1143.12)
2026-10-16 13:49 UTC | llm-trader      | BUY      | CAT    | conf=6 entry=739.21 target=810.0 init_stop=718.34 (min(atr=26.665×2.5=66.66, 0.33×upside=23.36) | rescaled x1.00348 from fill 741.78 vs ref 739.21)
2026-10-16 13:31 UTC | live-signal      | LONG-B   | HD     | DO: LONG-B HD | conf=high exp=+3.15% hit=61% t=+7.2
2026-10-16 13:31 UTC | live-signal      | LONG-B   | CAT    | DO: LONG-B CAT | conf=high exp=+2.77% hit=60% t=+6.2
2026-10-16 13:31 UTC | live-signal      | LONG-B   | AMD    | DO: LONG-B AMD | conf=high exp=+3.55% hit=59% t=+4.3
2026-10-16 13:31 UTC | live-signal      | LONG-B   | WMT    | DO: LONG-B WMT | conf=high exp=+3.15% hit=61% t=+7.2
2026-10-16 13:31 UTC | live-signal      | LONG-B   | INTC   | DO: LONG-B INTC | conf=high exp=+2.77% hit=60% t=+6.2
2026-10-15 19:48 UTC | llm-trader      | BUY      | CAT    | conf=6 entry=738.46 target=795.0 init_stop=720.81 (min(atr=27.567×2.5=68.92, 0.33×upside=18.66) | rescaled x1.00141 from fill 739.50 vs ref 738.46)
2026-10-15 18:46 UTC | llm-trader      | BUY      | CAT    | conf=6 entry=728.69 target=765.0 init_stop=717.13 (min(atr=27.567×2.5=68.92, 0.33×upside=11.98) | rescaled x1.00059 from fill 729.12 vs ref 728.69)
2026-10-15 16:03 UTC | intraday-reversion | BUY      | MO     | O=74.5 entry=73.64 target=74.5 trail=$4.96
2026-10-15 15:53 UTC | intraday-reversion | BUY      | KO     | O=93.21 entry=92.58 target=93.21 trail=$3.56
2026-10-15 14:41 UTC | llm-trader      | BUY      | LLY    | conf=5 entry=1265.06 target=1380.0 init_stop=1225.91 (min(atr=37.634×2.5=94.08, 0.33×upside=37.93) | rescaled x0.99900 from fill 1263.80 vs ref 1265.06)
2026-10-15 14:41 UTC | llm-trader      | BUY      | AVGO   | conf=6 entry=340.48 target=395.0 init_stop=323.05 (min(atr=10.554×2.5=26.38, 0.33×upside=17.99) | rescaled x1.00173 from fill 341.07 vs ref 340.48)
2026-10-15 14:41 UTC | llm-trader      | BUY      | AMD    | conf=7 entry=526.66 target=580.0 init_stop=524.36 (min(atr=27.087×2.5=67.72, 0.33×upside=17.60) | rescaled x1.03006 from fill 542.49 vs ref 526.66)
2026-10-15 13:39 UTC | llm-trader      | BUY      | UNH    | conf=6 entry=401.97 target=425.0 init_stop=395.05 (min(atr=10.577×2.5=26.44, 0.33×upside=7.60) | rescaled x1.00172 from fill 402.66 vs ref 401.97)
2026-10-15 13:31 UTC | live-signal      | LONG-B   | BAC    | DO: LONG-B BAC | conf=high exp=+3.55% hit=59% t=+4.3
2026-10-15 13:31 UTC | live-signal      | LONG-B   | MS     | DO: LONG-B MS | conf=high exp=+2.77% hit=60% t=+6.2
2026-10-15 13:31 UTC | live-signal      | LONG-B   | INTC   | DO: LONG-B INTC | conf=high exp=+2.77% hit=60% t=+6.2
2026-10-14 19:37 UTC | llm-trader      | BUY      | UNH    | conf=7 entry=394.63 target=412.0 init_stop=388.78 (min(atr=10.470×2.5=26.17, 0.33×upside=5.73) | rescaled x0.99970 from fill 394.51 vs ref 394.63)
2026-10-14 18:35 UTC | llm-trader      | BUY      | UNH    | conf=6 entry=392.98 target=415.0 init_stop=385.67 (min(atr=10.470×2.5=26.17, 0.33×upside=7.27) | rescaled x0.99990 from fill 392.94 vs ref 392.98)
2026-10-14 16:32 UTC | llm-trader      | BUY      | UNH    | conf=8 entry=390.65 target=415.0 init_stop=380.5 (min(atr=10.470×2.5=26.17, 0.33×upside=8.04) | rescaled x0.99450 from fill 388.50 vs ref 390.65)
2026-10-14 16:32 UTC | llm-trader      | BUY      | AVGO   | conf=6 entry=346.94 target=375.0 init_stop=337.15 (min(atr=10.488×2.5=26.22, 0.33×upside=9.26) | rescaled x0.99844 from fill 346.40 vs ref 346.94)
2026-10-14 16:32 UTC | llm-trader      | BUY      | ARM    | conf=7 entry=240.29 target=265.0 init_stop=231.81 (min(atr=18.364×2.5=45.91, 0.33×upside=8.15) | rescaled x0.99859 from fill 239.95 vs ref 240.29)
2026-10-14 15:30 UTC | llm-trader      | BUY      | BAC    | conf=6 entry=50.2 target=53.5 init_stop=49.17 (min(atr=1.249×2.5=3.12, 0.33×upside=1.09) | rescaled x1.00120 from fill 50.26 vs ref 50.20)
2026-10-14 14:28 UTC | llm-trader      | BUY      | CAT    | conf=5 entry=761.87 target=805.0 init_stop=744.86 (min(atr=24.199×2.5=60.50, 0.33×upside=14.23) | rescaled x0.99629 from fill 759.04 vs ref 761.87)
2026-10-14 14:28 UTC | llm-trader      | BUY      | BAC    | conf=6 entry=49.735 target=52.5 init_stop=48.89 (min(atr=1.249×2.5=3.12, 0.33×upside=0.91) | rescaled x1.00151 from fill 49.81 vs ref 49.73)
2026-10-14 14:23 UTC | intraday-reversion | BUY      | GOOGL  | O=355.8 entry=353.95 target=355.8 trail=$14.4
2026-10-14 13:31 UTC | live-signal      | LONG-B   | MS     | DO: LONG-B MS | conf=high exp=+2.77% hit=60% t=+6.2
2026-10-14 13:31 UTC | live-signal      | LONG-B   | INTC   | DO: LONG-B INTC | conf=high exp=+2.77% hit=60% t=+6.2
2026-10-14 13:31 UTC | live-signal      | LONG-B   | JNJ    | DO: LONG-B JNJ | conf=high exp=+2.77% hit=60% t=+6.2
2026-10-14 13:31 UTC | live-signal      | LONG-B   | GS     | DO: LONG-B GS | conf=high exp=+3.15% hit=61% t=+7.2
2026-10-13 19:26 UTC | llm-trader      | BUY      | VRTX   | conf=6 entry=512.38 target=545.0 init_stop=478.79 (min(atr=12.206×2.5=30.52, 0.33×upside=10.76) | rescaled x0.95449 from fill 489.06 vs ref 512.38)
2026-10-13 16:41 UTC | intraday-reversion | BUY      | DIS    | O=109.52 entry=109.12 target=109.52 trail=$2.56
2026-10-13 15:19 UTC | llm-trader      | BUY      | AAPL   | conf=5 entry=346.21 target=365.0 init_stop=340.13 (min(atr=6.576×2.5=16.44, 0.33×upside=6.20) | rescaled x1.00035 from fill 346.33 vs ref 346.21)
2026-10-13 15:19 UTC | llm-trader      | BUY      | ARM    | conf=6 entry=250.94 target=275.0 init_stop=242.63 (min(atr=18.383×2.5=45.96, 0.33×upside=7.94) | rescaled x0.99849 from fill 250.56 vs ref 250.94)
2026-10-13 15:18 UTC | llm-trader      | BUY      | AMD    | conf=6 entry=587.71 target=625.0 init_stop=574.95 (min(atr=24.639×2.5=61.60, 0.33×upside=12.31) | rescaled x0.99922 from fill 587.25 vs ref 587.71)
2026-10-13 13:31 UTC | live-signal      | LONG-B   | ADBE   | DO: LONG-B ADBE | conf=high exp=+2.77% hit=60% t=+6.2
2026-10-13 13:31 UTC | live-signal      | LONG-B   | CRM    | DO: LONG-B CRM | conf=high exp=+3.15% hit=61% t=+7.2
2026-10-12 19:15 UTC | llm-trader      | BUY      | ARM    | conf=6 entry=254.09 target=275.0 init_stop=247.37 (min(atr=18.485×2.5=46.21, 0.33×upside=6.90) | rescaled x1.00075 from fill 254.28 vs ref 254.09)
2026-10-12 18:14 UTC | llm-trader      | BUY      | BMY    | conf=6 entry=57.16 target=62.5 init_stop=55.37 (min(atr=1.532×2.5=3.83, 0.33×upside=1.76) | rescaled x0.99948 from fill 57.13 vs ref 57.16)
2026-10-12 16:11 UTC | llm-trader      | BUY      | T      | conf=6 entry=22.34 target=25.5 init_stop=21.3 (min(atr=0.643×2.5=1.61, 0.33×upside=1.04) | fill matched reference; no rescale needed)
2026-10-12 16:11 UTC | llm-trader      | BUY      | BMY    | conf=6 entry=57.14 target=62.5 init_stop=55.35 (min(atr=1.527×2.5=3.82, 0.33×upside=1.77) | rescaled x0.99965 from fill 57.12 vs ref 57.14)
2026-10-12 15:58 UTC | intraday-reversion | BUY      | CRM    | O=236.49 entry=233.47 target=236.49 trail=$17.64
2026-10-12 15:09 UTC | llm-trader      | BUY      | AMD    | conf=6 entry=599.93 target=620.68 init_stop=581.29 (min(atr=24.610×2.5=61.52, 0.33×upside=6.85) | rescaled x0.98011 from fill 588.00 vs ref 599.93)
2026-10-12 14:08 UTC | llm-trader      | BUY      | INTC   | conf=5 entry=101.65 target=112.0 init_stop=97.96 (min(atr=6.140×2.5=15.35, 0.33×upside=3.42) | rescaled x0.99725 from fill 101.37 vs ref 101.65)
2026-10-12 14:07 UTC | llm-trader      | BUY      | ARM    | conf=6 entry=257.36 target=285.0 init_stop=247.29 (min(atr=18.213×2.5=45.53, 0.33×upside=9.12) | rescaled x0.99615 from fill 256.37 vs ref 257.36)
2026-10-12 13:03 UTC | live-signal      | LONG-B   | MONDAYxBULL | DO: BUY SPY at open (favor a gap-down open — the ideal setup), SELL at close. Expected ~+0.22%. | conf=high exp=+0.22% hit=56% t=+8.7
2026-10-09 18:00 UTC | llm-trader      | BUY      | DE     | conf=5 entry=646.94 target=675.0 init_stop=627.2 (min(atr=18.951×2.5=47.38, 0.33×upside=9.26) | rescaled x0.98357 from fill 636.31 vs ref 646.94)
2026-10-09 15:56 UTC | llm-trader      | BUY      | V      | conf=7 entry=367.37 target=395.0 init_stop=374.29 (min(atr=6.277×2.5=15.69, 0.33×upside=9.12) | rescaled x1.04478 from fill 383.82 vs ref 367.37)
2026-10-09 15:56 UTC | llm-trader      | BUY      | ABBV   | conf=6 entry=275.43 target=292.0 init_stop=270.21 (min(atr=5.519×2.5=13.80, 0.33×upside=5.47) | rescaled x1.00094 from fill 275.69 vs ref 275.43)
2026-10-09 14:54 UTC | llm-trader      | BUY      | T      | conf=5 entry=24.01 target=26.8 init_stop=22.17 (min(atr=0.648×2.5=1.62, 0.33×upside=0.92) | rescaled x0.96002 from fill 23.05 vs ref 24.01)
2026-10-09 13:52 UTC | llm-trader      | BUY      | AAPL   | conf=6 entry=322.81 target=345.0 init_stop=324.91 (min(atr=6.379×2.5=15.95, 0.33×upside=7.32) | rescaled x1.02986 from fill 332.45 vs ref 322.81)
2026-10-09 13:32 UTC | live-signal      | LONG-B   | T      | DO: LONG-B T | conf=high exp=+3.55% hit=59% t=+4.3
2026-10-09 13:32 UTC | live-signal      | LONG-B   | VZ     | DO: LONG-B VZ | conf=high exp=+3.55% hit=59% t=+4.3
2026-10-09 13:08 UTC | live-signal      | LONG-B   | FRIDAYxBULL | DO: BUY SPY at open, SELL at close. Expected ~+0.31%. | conf=high exp=+0.31% hit=59% t=+9.6
2026-10-08 16:54 UTC | intraday-reversion | BUY      | MSFT   | O=529.81 entry=525.81 target=529.81 trail=$14.8
2026-10-08 16:46 UTC | intraday-reversion | BUY      | CSCO   | O=116.48 entry=115.82 target=116.48 trail=$2.8
2026-10-08 14:45 UTC | intraday-reversion | BUY      | CRM    | O=225.46 entry=223.48 target=225.46 trail=$9.96
2026-10-06 19:00 UTC | llm-trader      | BUY      | AVGO   | conf=6 entry=378.84 target=395.0 init_stop=373.71 (min(atr=10.594×2.5=26.48, 0.33×upside=5.33) | rescaled x1.00053 from fill 379.04 vs ref 378.84)
2026-10-06 19:00 UTC | llm-trader      | BUY      | LIN    | conf=7 entry=491.22 target=510.0 init_stop=484.86 (min(atr=8.067×2.5=20.17, 0.33×upside=6.20) | rescaled x0.99967 from fill 491.06 vs ref 491.22)
2026-10-06 18:59 UTC | llm-trader      | BUY      | CSCO   | conf=6 entry=117.51 target=123.5 init_stop=115.54 (min(atr=2.848×2.5=7.12, 0.33×upside=1.98) | rescaled x1.00009 from fill 117.52 vs ref 117.51)
2026-10-06 16:57 UTC | llm-trader      | BUY      | CSCO   | conf=5 entry=112.05 target=120.0 init_stop=113.43 (min(atr=2.760×2.5=6.90, 0.33×upside=2.62) | rescaled x1.03659 from fill 116.15 vs ref 112.05)
2026-10-06 16:57 UTC | llm-trader      | BUY      | LIN    | conf=6 entry=482.86 target=510.0 init_stop=481.8 (min(atr=8.002×2.5=20.00, 0.33×upside=8.96) | rescaled x1.01667 from fill 490.91 vs ref 482.86)
2026-10-06 14:54 UTC | llm-trader      | BUY      | JNJ    | conf=7 entry=262.5 target=272.0 init_stop=248.85 (min(atr=4.763×2.5=11.91, 0.33×upside=3.14) | rescaled x0.95943 from fill 251.85 vs ref 262.50)
2026-10-06 14:53 UTC | llm-trader      | BUY      | CAT    | conf=6 entry=835.78 target=865.0 init_stop=854.38 (min(atr=23.670×2.5=59.17, 0.33×upside=9.64) | rescaled x1.03418 from fill 864.35 vs ref 835.78)
2026-10-06 14:22 UTC | intraday-reversion | BUY      | PFE    | O=27.48 entry=27.29 target=27.48 trail=$0.92
2026-10-06 14:13 UTC | intraday-reversion | BUY      | TMO    | O=683.35 entry=675.63 target=683.35 trail=$43.92
2026-10-05 15:43 UTC | llm-trader      | BUY      | TSLA   | conf=5 entry=377.86 target=415.0 init_stop=365.51 (min(atr=11.388×2.5=28.47, 0.33×upside=12.26) | rescaled x0.99976 from fill 377.77 vs ref 377.86)
2026-10-05 14:35 UTC | llm-trader      | BUY      | MSFT   | conf=7 entry=526.205 target=545.0 init_stop=519.86 (min(atr=11.352×2.5=28.38, 0.33×upside=6.20) | rescaled x0.99972 from fill 526.06 vs ref 526.21)
2026-10-05 13:33 UTC | llm-trader      | BUY      | JNJ    | conf=6 entry=262.55 target=274.0 init_stop=258.77 [parent placed, awaiting fill]
2026-10-05 13:31 UTC | live-signal      | LONG-B   | INTC   | DO: LONG-B INTC | conf=high exp=+2.77% hit=60% t=+6.2
2026-10-05 13:00 UTC | live-signal      | LONG-B   | MONDAYxBULL | DO: BUY SPY at open (favor a gap-down open — the ideal setup), SELL at close. Expected ~+0.22%. | conf=high exp=+0.22% hit=56% t=+8.7
2026-10-05 12:44 UTC | live-signal      | LONG-B   | MONDAYxBULL | DO: BUY SPY at open (favor a gap-down open — the ideal setup), SELL at close. Expected ~+0.22%. | conf=high exp=+0.22% hit=56% t=+8.7
2026-10-01 15:05 UTC | intraday-reversion | BUY      | NVDA   | O=229.98 entry=228.85 target=229.98 trail=$7.72
2026-10-01 14:56 UTC | intraday-reversion | BUY      | CRM    | O=235.19 entry=231.7 target=235.19 trail=$17.04
2026-09-30 18:30 UTC | llm-trader      | BUY      | MSFT   | conf=7 entry=518.03 target=565.0 init_stop=502.56 (min(atr=11.650×2.5=29.13, 0.33×upside=15.50) | rescaled x1.00006 from fill 518.06 vs ref 518.03)
2026-09-30 17:28 UTC | llm-trader      | BUY      | AMAT   | conf=7 entry=504.5 target=535.0 init_stop=498.99 (min(atr=17.916×2.5=44.79, 0.33×upside=10.07) | rescaled x1.00920 from fill 509.14 vs ref 504.50)
2026-09-30 16:24 UTC | llm-trader      | BUY      | ARM    | conf=6 entry=286.01 target=305.0 init_stop=279.88 (min(atr=19.229×2.5=48.07, 0.33×upside=6.27) | rescaled x1.00049 from fill 286.15 vs ref 286.01)
2026-09-30 15:22 UTC | llm-trader      | BUY      | MSFT   | conf=7 entry=518.44 target=538.0 init_stop=511.98 (min(atr=11.650×2.5=29.13, 0.33×upside=6.45) | rescaled x0.99998 from fill 518.43 vs ref 518.44)
2026-09-30 14:19 UTC | llm-trader      | BUY      | AMAT   | conf=7 entry=510.22 target=565.0 init_stop=491.41 (min(atr=17.864×2.5=44.66, 0.33×upside=18.08) | rescaled x0.99851 from fill 509.46 vs ref 510.22)
2026-09-30 14:19 UTC | llm-trader      | BUY      | MSFT   | conf=8 entry=517.71 target=560.0 init_stop=504.34 (min(atr=11.650×2.5=29.13, 0.33×upside=13.96) | rescaled x1.00118 from fill 518.32 vs ref 517.71)
2026-09-30 13:00 UTC | live-signal      | LONG-B   | H12-MONTHEND-LIFT | DO: BUY SPY at open, SELL at close. Universal effect — works in any regime. | conf=medium exp=+0.23% hit=55% t=+7.2
2026-09-29 19:16 UTC | llm-trader      | BUY      | ASML   | conf=7 entry=1831.98 target=1925.58 init_stop=1800.49 (min(atr=54.039×2.5=135.10, 0.33×upside=30.89) | rescaled x0.99967 from fill 1831.37 vs ref 1831.98)
2026-09-29 19:16 UTC | llm-trader      | BUY      | AMAT   | conf=8 entry=509.76 target=535.18 init_stop=501.11 (min(atr=18.063×2.5=45.16, 0.33×upside=8.39) | rescaled x0.99949 from fill 509.50 vs ref 509.76)
2026-09-29 18:13 UTC | llm-trader      | BUY      | AMAT   | conf=7 entry=503.97 target=525.0 init_stop=497.09 (min(atr=18.063×2.5=45.16, 0.33×upside=6.94) | rescaled x1.00012 from fill 504.03 vs ref 503.97)
2026-09-29 18:13 UTC | llm-trader      | BUY      | MDLZ   | conf=6 entry=59.31 target=62.5 init_stop=58.26 (min(atr=1.188×2.5=2.97, 0.33×upside=1.05) | fill matched reference; no rescale needed)
2026-09-29 17:11 UTC | llm-trader      | BUY      | AMAT   | conf=7 entry=505.61 target=535.0 init_stop=491.91 (min(atr=18.063×2.5=45.16, 0.33×upside=9.70) | rescaled x0.99193 from fill 501.53 vs ref 505.61)
2026-09-29 17:11 UTC | llm-trader      | BUY      | MDLZ   | conf=7 entry=61.7 target=68.5 init_stop=57.01 (min(atr=1.188×2.5=2.97, 0.33×upside=2.24) | rescaled x0.95883 from fill 59.16 vs ref 61.70)
2026-09-29 16:08 UTC | llm-trader      | BUY      | TXN    | conf=6 entry=281.12 target=300.0 init_stop=275.08 (min(atr=7.644×2.5=19.11, 0.33×upside=6.23) | rescaled x1.00068 from fill 281.31 vs ref 281.12)
2026-09-29 16:08 UTC | llm-trader      | BUY      | AMAT   | conf=7 entry=505.61 target=535.0 init_stop=493.27 (min(atr=18.063×2.5=45.16, 0.33×upside=9.70) | rescaled x0.99468 from fill 502.92 vs ref 505.61)
2026-09-29 16:08 UTC | llm-trader      | BUY      | MCHP   | conf=6 entry=79.43 target=84.5 init_stop=77.73 (min(atr=2.593×2.5=6.48, 0.33×upside=1.67) | rescaled x0.99962 from fill 79.40 vs ref 79.43)
2026-09-29 15:05 UTC | llm-trader      | BUY      | TXN    | conf=6 entry=275.75 target=310.0 init_stop=270.77 (min(atr=7.644×2.5=19.11, 0.33×upside=11.30) | rescaled x1.02390 from fill 282.34 vs ref 275.75)
2026-09-29 15:05 UTC | llm-trader      | BUY      | MCHP   | conf=6 entry=77.44 target=85.0 init_stop=77.09 (min(atr=2.593×2.5=6.48, 0.33×upside=2.49) | rescaled x1.02854 from fill 79.65 vs ref 77.44)
2026-09-29 14:31 UTC | intraday-reversion | BUY      | ABBV   | O=265.45 entry=262.89 target=265.45 trail=$13.92
2026-09-29 14:27 UTC | intraday-reversion | BUY      | JNJ    | O=269.11 entry=266.05 target=269.11 trail=$11.12
2026-09-29 14:25 UTC | intraday-reversion | BUY      | MRK    | O=148.17 entry=146.79 target=148.17 trail=$8.76
2026-09-29 14:11 UTC | intraday-reversion | BUY      | TMO    | O=676.42 entry=673.63 target=676.42 trail=$19.16
2026-09-29 14:09 UTC | intraday-reversion | BUY      | NVDA   | O=231.02 entry=229.51 target=231.02 trail=$7.2
2026-09-29 14:07 UTC | intraday-reversion | BUY      | PFE    | O=28.61 entry=28.47 target=28.61 trail=$0.6
2026-09-29 13:31 UTC | live-signal      | LONG-B   | CRM    | DO: LONG-B CRM | conf=high exp=+2.77% hit=60% t=+6.2
2026-09-29 13:31 UTC | live-signal      | LONG-B   | ORCL   | DO: LONG-B ORCL | conf=high exp=+2.77% hit=60% t=+6.2
2026-09-29 13:00 UTC | live-signal      | LONG-B   | T-1xBULL | DO: BUY SPY at open, SELL at close. Expected ~+0.18% (smaller than bear-regime version). | conf=low exp=+0.18% hit=57% t=+3.1
2026-09-29 13:00 UTC | live-signal      | LONG-B   | H12-MONTHEND-LIFT | DO: BUY SPY at open, SELL at close. Universal effect — works in any regime. | conf=medium exp=+0.23% hit=55% t=+7.2
2026-09-28 18:57 UTC | llm-trader      | BUY      | CDW    | conf=7 entry=130.815 target=142.0 init_stop=127.16 (min(atr=5.996×2.5=14.99, 0.33×upside=3.69) | rescaled x1.00034 from fill 130.86 vs ref 130.81)
2026-09-28 17:55 UTC | llm-trader      | BUY      | LLY    | conf=6 entry=1179.5 target=1240.0 init_stop=1167.41 (min(atr=29.043×2.5=72.61, 0.33×upside=19.96) | rescaled x1.00679 from fill 1187.51 vs ref 1179.50)
2026-09-28 16:52 UTC | llm-trader      | BUY      | BA     | conf=7 entry=188.49 target=205.0 init_stop=183.12 (min(atr=5.817×2.5=14.54, 0.33×upside=5.45) | rescaled x1.00042 from fill 188.57 vs ref 188.49)
2026-09-28 16:52 UTC | llm-trader      | BUY      | AIG    | conf=6 entry=74.54 target=82.0 init_stop=70.76 (min(atr=1.325×2.5=3.31, 0.33×upside=2.46) | rescaled x0.98162 from fill 73.17 vs ref 74.54)
2026-09-28 16:51 UTC | llm-trader      | BUY      | CDW    | conf=6 entry=130.02 target=145.0 init_stop=125.2 (min(atr=5.996×2.5=14.99, 0.33×upside=4.94) | rescaled x1.00092 from fill 130.14 vs ref 130.02)
2026-09-28 15:48 UTC | llm-trader      | BUY      | CDW    | conf=6 entry=134.0 target=146.5 init_stop=126.01 (min(atr=5.996×2.5=14.99, 0.33×upside=4.12) | rescaled x0.97022 from fill 130.01 vs ref 134.00)
2026-09-28 14:46 UTC | llm-trader      | BUY      | MNST   | conf=6 entry=41.93 target=46.5 init_stop=40.44 (min(atr=0.997×2.5=2.49, 0.33×upside=1.51) | rescaled x1.00043 from fill 41.95 vs ref 41.93)
2026-09-28 14:46 UTC | llm-trader      | BUY      | BA     | conf=6 entry=189.075 target=202.0 init_stop=184.64 (min(atr=5.810×2.5=14.52, 0.33×upside=4.27) | rescaled x0.99907 from fill 188.90 vs ref 189.07)
2026-09-28 13:31 UTC | live-signal      | LONG-B   | CRM    | DO: LONG-B CRM | conf=high exp=+2.77% hit=60% t=+6.2
2026-09-28 13:00 UTC | live-signal      | LONG-B   | MONDAYxBULL | DO: BUY SPY at open (favor a gap-down open — the ideal setup), SELL at close. Expected ~+0.22%. | conf=high exp=+0.22% hit=56% t=+8.7
2026-09-25 19:38 UTC | llm-trader      | BUY      | MCHP   | conf=6 entry=78.48 target=86.5 init_stop=75.88 (min(atr=2.543×2.5=6.36, 0.33×upside=2.65) | rescaled x1.00064 from fill 78.53 vs ref 78.48)
2026-09-25 18:37 UTC | llm-trader      | BUY      | EXC    | conf=6 entry=40.15 target=42.8 init_stop=39.29 (min(atr=0.690×2.5=1.73, 0.33×upside=0.87) | rescaled x1.00025 from fill 40.16 vs ref 40.15)
2026-09-25 18:36 UTC | llm-trader      | BUY      | MSFT   | conf=8 entry=499.04 target=525.0 init_stop=509.32 (min(atr=11.258×2.5=28.14, 0.33×upside=8.57) | rescaled x1.03843 from fill 518.22 vs ref 499.04)
2026-09-25 17:34 UTC | llm-trader      | BUY      | AMT    | conf=6 entry=168.25 target=175.5 init_stop=165.84 (min(atr=4.012×2.5=10.03, 0.33×upside=2.39) | rescaled x0.99985 from fill 168.22 vs ref 168.25)
2026-09-25 16:32 UTC | llm-trader      | BUY      | MCHP   | conf=6 entry=78.21 target=83.5 init_stop=76.35 (min(atr=2.504×2.5=6.26, 0.33×upside=1.75) | rescaled x0.99859 from fill 78.10 vs ref 78.21)
2026-09-25 16:32 UTC | llm-trader      | BUY      | AMT    | conf=6 entry=168.76 target=178.0 init_stop=165.72 (min(atr=4.012×2.5=10.03, 0.33×upside=3.05) | rescaled x1.00006 from fill 168.77 vs ref 168.76)
2026-09-25 15:30 UTC | llm-trader      | BUY      | MCHP   | conf=6 entry=77.78 target=82.5 init_stop=75.57 (min(atr=2.459×2.5=6.15, 0.33×upside=1.56) | rescaled x0.99154 from fill 77.12 vs ref 77.78)
2026-09-25 14:28 UTC | llm-trader      | BUY      | AMD    | conf=6 entry=632.0 target=670.0 init_stop=618.23 (min(atr=23.287×2.5=58.22, 0.33×upside=12.54) | rescaled x0.99801 from fill 630.74 vs ref 632.00)
2026-09-25 14:28 UTC | llm-trader      | BUY      | ARM    | conf=7 entry=318.4 target=345.0 init_stop=309.16 (min(atr=17.611×2.5=44.03, 0.33×upside=8.78) | rescaled x0.99852 from fill 317.93 vs ref 318.40)
2026-09-25 14:28 UTC | llm-trader      | BUY      | AMT    | conf=6 entry=168.0 target=175.0 init_stop=166.16 (min(atr=4.012×2.5=10.03, 0.33×upside=2.31) | rescaled x1.00286 from fill 168.48 vs ref 168.00)
2026-09-25 14:21 UTC | intraday-reversion | BUY      | NVDA   | O=225.11 entry=223.72 target=225.11 trail=$7.32
2026-09-25 14:20 UTC | intraday-reversion | BUY      | AMD    | O=634.0 entry=631.43 target=634.0 trail=$20.0
2026-09-25 14:09 UTC | intraday-reversion | BUY      | CRM    | O=237.03 entry=236.26 target=237.03 trail=$9.36
2026-09-25 13:31 UTC | live-signal      | LONG-B   | ORCL   | DO: LONG-B ORCL | conf=high exp=+3.55% hit=59% t=+4.3
2026-09-25 13:00 UTC | live-signal      | LONG-B   | FRIDAYxBULL | DO: BUY SPY at open, SELL at close. Expected ~+0.31%. | conf=high exp=+0.31% hit=59% t=+9.6
2026-09-24 19:25 UTC | llm-trader      | BUY      | GM     | conf=6 entry=83.64 target=92.5 init_stop=77.74 (min(atr=2.605×2.5=6.51, 0.33×upside=2.92) | rescaled x0.96306 from fill 80.55 vs ref 83.64)
2026-09-24 18:22 UTC | llm-trader      | BUY      | ARM    | conf=7 entry=310.28 target=335.0 init_stop=302.46 (min(atr=17.552×2.5=43.88, 0.33×upside=8.16) | rescaled x1.00113 from fill 310.63 vs ref 310.28)
2026-09-24 18:22 UTC | llm-trader      | BUY      | AMT    | conf=6 entry=168.49 target=176.5 init_stop=165.87 (min(atr=4.057×2.5=10.14, 0.33×upside=2.64) | rescaled x1.00012 from fill 168.51 vs ref 168.49)
2026-09-24 17:20 UTC | llm-trader      | BUY      | AMD    | conf=6 entry=625.93 target=665.0 init_stop=612.01 (min(atr=23.739×2.5=59.35, 0.33×upside=12.89) | rescaled x0.99832 from fill 624.88 vs ref 625.93)
2026-09-24 17:20 UTC | llm-trader      | BUY      | AMT    | conf=7 entry=168.67 target=178.5 init_stop=165.25 (min(atr=4.057×2.5=10.14, 0.33×upside=3.24) | rescaled x0.99893 from fill 168.49 vs ref 168.67)
2026-09-24 16:20 UTC | intraday-reversion | BUY      | XOM    | O=163.09 entry=162.61 target=163.09 trail=$4.28
2026-09-24 16:17 UTC | llm-trader      | BUY      | AMD    | conf=6 entry=610.97 target=665.0 init_stop=597.98 (min(atr=23.451×2.5=58.63, 0.33×upside=17.83) | rescaled x1.00817 from fill 615.96 vs ref 610.97)
2026-09-24 16:17 UTC | llm-trader      | BUY      | ARM    | conf=6 entry=305.52 target=345.0 init_stop=296.77 (min(atr=17.552×2.5=43.88, 0.33×upside=13.03) | rescaled x1.01463 from fill 309.99 vs ref 305.52)
2026-09-24 16:16 UTC | llm-trader      | BUY      | AMT    | conf=7 entry=170.78 target=182.0 init_stop=164.71 (min(atr=4.057×2.5=10.14, 0.33×upside=3.70) | rescaled x0.98583 from fill 168.36 vs ref 170.78)
2026-09-24 15:51 UTC | intraday-reversion | BUY      | KO     | O=88.82 entry=88.46 target=88.82 trail=$2.16
2026-09-24 15:14 UTC | llm-trader      | BUY      | AMT    | conf=6 entry=171.65 target=182.0 init_stop=163.49 (min(atr=4.054×2.5=10.14, 0.33×upside=3.42) | rescaled x0.97180 from fill 166.81 vs ref 171.65)
2026-09-23 18:06 UTC | llm-trader      | BUY      | WBD    | conf=6 entry=30.705 target=34.5 init_stop=29.54 (min(atr=0.466×2.5=1.17, 0.33×upside=1.25) | rescaled x1.00016 from fill 30.71 vs ref 30.70)
2026-09-23 18:06 UTC | llm-trader      | BUY      | ARM    | conf=8 entry=330.14 target=360.0 init_stop=320.33 (min(atr=16.920×2.5=42.30, 0.33×upside=9.85) | rescaled x1.00012 from fill 330.18 vs ref 330.14)
2026-09-23 16:20 UTC | intraday-reversion | BUY      | JNJ    | O=269.47 entry=267.76 target=269.47 trail=$8.52
2026-09-23 16:07 UTC | intraday-reversion | BUY      | ABBV   | O=266.0 entry=264.7 target=266.0 trail=$9.64
2026-09-22 18:51 UTC | llm-trader      | BUY      | JPM    | conf=7 entry=341.21 target=358.0 init_stop=335.86 (min(atr=7.045×2.5=17.61, 0.33×upside=5.54) | rescaled x1.00056 from fill 341.40 vs ref 341.21)
2026-09-22 17:49 UTC | llm-trader      | BUY      | JPM    | conf=8 entry=347.8 target=365.0 init_stop=335.13 (min(atr=7.045×2.5=17.61, 0.33×upside=5.68) | rescaled x0.97956 from fill 340.69 vs ref 347.80)
2026-09-22 16:18 UTC | intraday-reversion | BUY      | GOOGL  | O=357.75 entry=353.3 target=357.75 trail=$25.68
2026-09-22 14:42 UTC | llm-trader      | BUY      | VZ     | conf=5 entry=45.99 target=49.5 init_stop=46.28 (min(atr=0.958×2.5=2.40, 0.33×upside=1.16) | rescaled x1.03240 from fill 47.48 vs ref 45.99)
2026-09-22 14:42 UTC | llm-trader      | BUY      | JPM    | conf=6 entry=347.85 target=365.0 init_stop=334.49 (min(atr=6.864×2.5=17.16, 0.33×upside=5.66) | rescaled x0.97749 from fill 340.02 vs ref 347.85)
2026-09-22 14:41 UTC | llm-trader      | BUY      | FANG   | conf=6 entry=194.73 target=206.0 init_stop=183.19 (min(atr=6.162×2.5=15.40, 0.33×upside=3.72) | rescaled x0.95907 from fill 186.76 vs ref 194.73)
2026-09-22 13:31 UTC | live-signal      | LONG-B   | INTC   | DO: LONG-B INTC | conf=high exp=+3.35% hit=59% t=+4.3
2026-09-21 19:38 UTC | llm-trader      | BUY      | WBD    | conf=6 entry=29.76 target=34.0 init_stop=29.47 (min(atr=0.519×2.5=1.30, 0.33×upside=1.40) | rescaled x1.03562 from fill 30.82 vs ref 29.76)
2026-09-21 15:30 UTC | llm-trader      | BUY      | PEP    | conf=6 entry=128.695 target=137.5 init_stop=125.54 (min(atr=2.085×2.5=5.21, 0.33×upside=2.91) | rescaled x0.99802 from fill 128.44 vs ref 128.69)
2026-09-21 13:31 UTC | live-signal      | LONG-B   | INTC   | DO: LONG-B INTC | conf=high exp=+3.35% hit=59% t=+4.3
2026-09-21 13:01 UTC | live-signal      | LONG-B   | POST-OPEXxBULL | DO: BUY SPY at open, SELL at close. Expected ~+0.46%. Strong signal, act on it. | conf=high exp=+0.46% hit=63% t=+8.7
2026-09-21 13:01 UTC | live-signal      | LONG-B   | MONDAYxBULL | DO: BUY SPY at open (favor a gap-down open — the ideal setup), SELL at close. Expected ~+0.22%. | conf=high exp=+0.22% hit=56% t=+8.7
2026-09-18 18:03 UTC | llm-trader      | BUY      | GM     | conf=6 entry=83.14 target=86.5 init_stop=81.12 (min(atr=2.503×2.5=6.26, 0.33×upside=1.11) | rescaled x0.98893 from fill 82.22 vs ref 83.14)
2026-09-18 16:00 UTC | llm-trader      | BUY      | VZ     | conf=6 entry=45.9 target=51.5 init_stop=46.08 (min(atr=0.991×2.5=2.48, 0.33×upside=1.85) | rescaled x1.04619 from fill 48.02 vs ref 45.90)
2026-09-18 14:46 UTC | intraday-reversion | BUY      | AMD    | O=547.6 entry=544.82 target=547.6 trail=$15.04
2026-09-18 13:52 UTC | llm-trader      | BUY      | EBAY   | conf=5 entry=108.15 target=114.0 init_stop=111.25 (min(atr=3.398×2.5=8.50, 0.33×upside=1.93) | rescaled x1.04734 from fill 113.27 vs ref 108.15)
2026-09-18 13:52 UTC | llm-trader      | BUY      | TMUS   | conf=6 entry=165.125 target=174.0 init_stop=162.16 (min(atr=4.741×2.5=11.85, 0.33×upside=2.93) | rescaled x0.99973 from fill 165.08 vs ref 165.12)
2026-09-18 13:31 UTC | live-signal      | LONG-B   | AMD    | DO: LONG-B AMD | conf=high exp=+3.15% hit=61% t=+7.2
2026-09-18 13:31 UTC | live-signal      | LONG-B   | NFLX   | DO: LONG-B NFLX | conf=high exp=+3.55% hit=59% t=+4.3
2026-09-18 13:31 UTC | live-signal      | LONG-B   | INTC   | DO: LONG-B INTC | conf=high exp=+3.15% hit=61% t=+7.2
2026-09-17 18:34 UTC | llm-trader      | BUY      | CRWD   | conf=6 entry=246.05 target=275.0 init_stop=236.86 (min(atr=14.004×2.5=35.01, 0.33×upside=9.55) | rescaled x1.00150 from fill 246.42 vs ref 246.05)
2026-09-17 18:34 UTC | llm-trader      | BUY      | AMD    | conf=7 entry=544.8 target=590.0 init_stop=530.05 (min(atr=21.574×2.5=53.94, 0.33×upside=14.92) | rescaled x1.00031 from fill 544.97 vs ref 544.80)
2026-09-17 16:30 UTC | llm-trader      | BUY      | AMD    | conf=7 entry=550.28 target=610.0 init_stop=530.42 (min(atr=21.574×2.5=53.94, 0.33×upside=19.71) | rescaled x0.99971 from fill 550.12 vs ref 550.28)
2026-09-17 16:30 UTC | llm-trader      | BUY      | CRWD   | conf=6 entry=246.66 target=275.0 init_stop=236.8 (min(atr=14.004×2.5=35.01, 0.33×upside=9.35) | rescaled x0.99787 from fill 246.13 vs ref 246.66)
2026-09-17 13:32 UTC | live-signal      | LONG-B   | AMD    | DO: LONG-B AMD | conf=high exp=+3.15% hit=61% t=+7.2
2026-09-17 13:32 UTC | live-signal      | LONG-B   | CAT    | DO: LONG-B CAT | conf=high exp=+3.15% hit=61% t=+7.2
2026-09-17 13:32 UTC | live-signal      | LONG-B   | INTC   | DO: LONG-B INTC | conf=high exp=+3.15% hit=61% t=+7.2
2026-09-16 18:18 UTC | llm-trader      | BUY      | AMD    | conf=6 entry=504.47 target=535.0 init_stop=510.85 (min(atr=20.068×2.5=50.17, 0.33×upside=10.07) | rescaled x1.03328 from fill 521.26 vs ref 504.47)
2026-09-16 18:18 UTC | llm-trader      | BUY      | BAC    | conf=7 entry=60.95 target=64.5 init_stop=57.09 (min(atr=1.287×2.5=3.22, 0.33×upside=1.17) | rescaled x0.95505 from fill 58.21 vs ref 60.95)
2026-09-16 17:16 UTC | llm-trader      | BUY      | BRK.B  | conf=6 entry=503.42 target=518.0 init_stop=514.66 (min(atr=5.196×2.5=12.99, 0.33×upside=4.81) | rescaled x1.03218 from fill 519.62 vs ref 503.42)
2026-09-16 16:11 UTC | llm-trader      | BUY      | MELI   | conf=5 entry=1822.49 target=1950.0 init_stop=1780.75 (min(atr=59.184×2.5=147.96, 0.33×upside=42.08) | rescaled x1.00019 from fill 1822.84 vs ref 1822.49)
2026-09-16 16:11 UTC | llm-trader      | BUY      | FANG   | conf=5 entry=193.605 target=215.0 init_stop=186.63 (min(atr=6.799×2.5=17.00, 0.33×upside=7.06) | rescaled x1.00049 from fill 193.70 vs ref 193.60)
2026-09-16 14:19 UTC | intraday-reversion | BUY      | VZ     | O=51.25 entry=51.07 target=51.25 trail=$1.24
2026-09-16 14:04 UTC | llm-trader      | BUY      | BAC    | conf=6 entry=59.27 target=62.5 init_stop=57.83 (min(atr=1.287×2.5=3.22, 0.33×upside=1.07) | rescaled x0.99359 from fill 58.89 vs ref 59.27)
2026-09-16 14:04 UTC | llm-trader      | BUY      | GS     | conf=6 entry=981.46 target=1025.0 init_stop=957.04 (min(atr=25.228×2.5=63.07, 0.33×upside=14.37) | rescaled x0.98961 from fill 971.26 vs ref 981.46)
2026-09-16 14:04 UTC | llm-trader      | BUY      | AVGO   | conf=7 entry=342.3 target=365.0 init_stop=334.91 (min(atr=10.055×2.5=25.14, 0.33×upside=7.49) | rescaled x1.00029 from fill 342.40 vs ref 342.30)
2026-09-15 20:01 UTC | llm-trader      | BUY      | CRWD   | conf=7 entry=242.04 target=265.0 init_stop=234.46 [parent placed, awaiting fill]
2026-09-15 17:56 UTC | llm-trader      | BUY      | MS     | conf=6 entry=202.58 target=220.0 init_stop=196.83 (min(atr=5.265×2.5=13.16, 0.33×upside=5.75) | fill matched reference; no rescale needed)
2026-09-15 17:55 UTC | llm-trader      | BUY      | GS     | conf=7 entry=960.52 target=1015.0 init_stop=942.81 (min(atr=26.311×2.5=65.78, 0.33×upside=17.98) | rescaled x1.00029 from fill 960.80 vs ref 960.52)
2026-09-15 15:51 UTC | llm-trader      | BUY      | GS     | conf=6 entry=959.1 target=1010.0 init_stop=943.09 (min(atr=26.193×2.5=65.48, 0.33×upside=16.80) | rescaled x1.00083 from fill 959.90 vs ref 959.10)
2026-09-15 15:50 UTC | llm-trader      | BUY      | MS     | conf=7 entry=201.23 target=210.0 init_stop=198.35 (min(atr=5.244×2.5=13.11, 0.33×upside=2.89) | rescaled x1.00005 from fill 201.24 vs ref 201.23)
2026-09-15 13:46 UTC | llm-trader      | BUY      | BAC    | conf=6 entry=59.82 target=63.5 init_stop=58.5 (min(atr=1.281×2.5=3.20, 0.33×upside=1.21) | rescaled x0.99810 from fill 59.71 vs ref 59.82)
2026-09-15 13:31 UTC | live-signal      | LONG-B   | NVDA   | DO: LONG-B NVDA | conf=high exp=+2.77% hit=60% t=+6.2
2026-09-15 13:31 UTC | live-signal      | LONG-B   | AVGO   | DO: LONG-B AVGO | conf=high exp=+2.77% hit=60% t=+6.2
2026-09-15 13:31 UTC | live-signal      | LONG-B   | INTC   | DO: LONG-B INTC | conf=high exp=+3.55% hit=59% t=+4.3
2026-09-15 13:31 UTC | live-signal      | LONG-B   | AMD    | DO: LONG-B AMD | conf=high exp=+3.55% hit=59% t=+4.3
2026-09-15 13:31 UTC | live-signal      | LONG-B   | ORCL   | DO: LONG-B ORCL | conf=high exp=+3.55% hit=59% t=+4.3
2026-09-15 13:31 UTC | live-signal      | LONG-B   | CRM    | DO: LONG-B CRM | conf=high exp=+3.15% hit=61% t=+7.2
2026-09-15 13:31 UTC | live-signal      | LONG-B   | TXN    | DO: LONG-B TXN | conf=high exp=+2.77% hit=60% t=+6.2
2026-09-15 13:31 UTC | live-signal      | LONG-B   | CAT    | DO: LONG-B CAT | conf=high exp=+2.77% hit=60% t=+6.2
2026-09-14 19:44 UTC | llm-trader      | BUY      | BAC    | conf=7 entry=60.78 target=64.2 init_stop=58.28 (min(atr=1.298×2.5=3.25, 0.33×upside=1.13) | rescaled x0.97697 from fill 59.38 vs ref 60.78)
2026-09-14 18:41 UTC | llm-trader      | BUY      | AAPL   | conf=6 entry=334.38 target=352.0 init_stop=328.61 (min(atr=7.624×2.5=19.06, 0.33×upside=5.81) | rescaled x1.00012 from fill 334.42 vs ref 334.38)
2026-09-14 18:41 UTC | llm-trader      | BUY      | BKR    | conf=6 entry=56.53 target=61.5 init_stop=54.89 (min(atr=1.963×2.5=4.91, 0.33×upside=1.64) | fill matched reference; no rescale needed)
2026-09-14 18:41 UTC | llm-trader      | BUY      | IBM    | conf=7 entry=249.15 target=265.0 init_stop=244.05 (min(atr=6.528×2.5=16.32, 0.33×upside=5.23) | rescaled x1.00052 from fill 249.28 vs ref 249.15)
2026-09-14 16:37 UTC | llm-trader      | BUY      | BKR    | conf=6 entry=59.12 target=63.5 init_stop=55.41 (min(atr=1.932×2.5=4.83, 0.33×upside=1.45) | rescaled x0.96076 from fill 56.80 vs ref 59.12)
2026-09-14 16:37 UTC | llm-trader      | BUY      | IBM    | conf=7 entry=250.6 target=268.0 init_stop=244.55 (min(atr=6.519×2.5=16.30, 0.33×upside=5.74) | rescaled x0.99872 from fill 250.28 vs ref 250.60)
2026-09-14 15:35 UTC | llm-trader      | BUY      | IBM    | conf=6 entry=235.21 target=247.89 init_stop=243.15 (min(atr=6.438×2.5=16.10, 0.33×upside=4.18) | rescaled x1.05246 from fill 247.55 vs ref 235.21)
2026-09-14 15:24 UTC | intraday-reversion | BUY      | MA     | O=575.98 entry=574.57 target=575.98 trail=$11.68
2026-09-14 13:31 UTC | live-signal      | LONG-B   | ADBE   | DO: LONG-B ADBE | conf=high exp=+3.15% hit=61% t=+7.2
2026-09-14 13:31 UTC | live-signal      | LONG-B   | AMD    | DO: LONG-B AMD | conf=high exp=+3.55% hit=59% t=+4.3
2026-09-14 13:31 UTC | live-signal      | LONG-B   | ORCL   | DO: LONG-B ORCL | conf=high exp=+3.35% hit=59% t=+4.3
2026-09-14 13:31 UTC | live-signal      | LONG-B   | QCOM   | DO: LONG-B QCOM | conf=high exp=+3.55% hit=59% t=+4.3
2026-09-14 13:31 UTC | live-signal      | LONG-B   | TXN    | DO: LONG-B TXN | conf=high exp=+2.77% hit=60% t=+6.2
2026-09-14 13:18 UTC | live-signal      | LONG-B   | MONDAYxBULL | DO: BUY SPY at open (favor a gap-down open — the ideal setup), SELL at close. Expected ~+0.22%. | conf=high exp=+0.22% hit=56% t=+8.7
2026-09-11 19:15 UTC | llm-trader      | BUY      | IBM    | conf=6 entry=235.42 target=250.0 init_stop=236.98 (min(atr=6.368×2.5=15.92, 0.33×upside=4.81) | rescaled x1.02761 from fill 241.92 vs ref 235.42)
2026-09-11 18:13 UTC | llm-trader      | BUY      | QCOM   | conf=7 entry=178.67 target=195.0 init_stop=178.23 (min(atr=6.501×2.5=16.25, 0.33×upside=5.39) | rescaled x1.02854 from fill 183.77 vs ref 178.67)
2026-09-11 16:09 UTC | llm-trader      | BUY      | BKR    | conf=6 entry=57.67 target=62.5 init_stop=56.09 (min(atr=1.867×2.5=4.67, 0.33×upside=1.59) | rescaled x1.00017 from fill 57.68 vs ref 57.67)
2026-09-11 15:37 UTC | intraday-reversion | BUY      | JNJ    | O=268.03 entry=266.64 target=268.03 trail=$8.96
2026-09-11 15:07 UTC | llm-trader      | BUY      | BKR    | conf=7 entry=59.14 target=62.5 init_stop=56.79 (min(atr=1.859×2.5=4.65, 0.33×upside=1.11) | rescaled x0.97869 from fill 57.88 vs ref 59.14)
2026-09-11 15:01 UTC | intraday-reversion | BUY      | MSFT   | O=495.51 entry=492.71 target=495.51 trail=$13.84
2026-09-11 14:52 UTC | intraday-reversion | BUY      | XOM    | O=165.07 entry=164.63 target=165.07 trail=$5.6
2026-09-11 14:17 UTC | intraday-reversion | BUY      | BAC    | O=63.11 entry=62.65 target=63.11 trail=$2.88
2026-09-11 14:05 UTC | llm-trader      | BUY      | QCOM   | conf=7 entry=179.54 target=186.5 init_stop=179.67 (min(atr=6.487×2.5=16.22, 0.33×upside=2.30) | rescaled x1.01370 from fill 182.00 vs ref 179.54)
2026-09-11 13:00 UTC | live-signal      | LONG-B   | FRIDAYxBULL | DO: BUY SPY at open, SELL at close. Expected ~+0.31%. | conf=high exp=+0.31% hit=59% t=+9.6
2026-09-10 20:02 UTC | llm-trader      | BUY      | ABNB   | conf=5 entry=167.71 target=182.0 init_stop=162.99 [parent placed, awaiting fill]
2026-09-10 20:01 UTC | llm-trader      | BUY      | BKR    | conf=6 entry=59.36 target=64.5 init_stop=57.66 [parent placed, awaiting fill]
2026-09-10 18:59 UTC | llm-trader      | BUY      | ABNB   | conf=5 entry=167.65 target=178.0 init_stop=164.13 (min(atr=5.108×2.5=12.77, 0.33×upside=3.42) | rescaled x0.99940 from fill 167.55 vs ref 167.65)
2026-09-10 18:59 UTC | llm-trader      | BUY      | QCOM   | conf=6 entry=179.05 target=188.0 init_stop=176.44 (min(atr=6.185×2.5=15.46, 0.33×upside=2.95) | rescaled x1.00195 from fill 179.40 vs ref 179.05)
2026-09-10 18:59 UTC | llm-trader      | BUY      | ARM    | conf=6 entry=257.6 target=275.0 init_stop=251.9 (min(atr=13.871×2.5=34.68, 0.33×upside=5.74) | rescaled x1.00016 from fill 257.64 vs ref 257.60)
2026-09-10 17:57 UTC | llm-trader      | BUY      | AMGN   | conf=7 entry=386.08 target=415.0 init_stop=372.79 (min(atr=11.291×2.5=28.23, 0.33×upside=9.54) | rescaled x0.99005 from fill 382.24 vs ref 386.08)
2026-09-10 16:56 UTC | llm-trader      | BUY      | BKR    | conf=6 entry=59.28 target=66.5 init_stop=56.85 (min(atr=1.812×2.5=4.53, 0.33×upside=2.38) | rescaled x0.99914 from fill 59.23 vs ref 59.28)
2026-09-10 16:55 UTC | llm-trader      | BUY      | QCOM   | conf=6 entry=179.58 target=205.0 init_stop=173.43 (min(atr=6.172×2.5=15.43, 0.33×upside=8.39) | rescaled x1.01309 from fill 181.93 vs ref 179.58)
2026-09-10 16:55 UTC | llm-trader      | BUY      | META   | conf=7 entry=651.56 target=710.0 init_stop=633.38 (min(atr=20.311×2.5=50.78, 0.33×upside=19.29) | rescaled x1.00175 from fill 652.70 vs ref 651.56)
2026-09-10 16:29 UTC | intraday-reversion | BUY      | AMD    | O=509.07 entry=503.96 target=509.07 trail=$29.04
2026-09-10 15:53 UTC | llm-trader      | BUY      | META   | conf=6 entry=653.47 target=695.0 init_stop=639.52 (min(atr=20.311×2.5=50.78, 0.33×upside=13.70) | rescaled x0.99960 from fill 653.21 vs ref 653.47)
2026-09-10 15:53 UTC | llm-trader      | BUY      | ABNB   | conf=6 entry=169.62 target=180.0 init_stop=166.23 (min(atr=5.108×2.5=12.77, 0.33×upside=3.43) | rescaled x1.00024 from fill 169.66 vs ref 169.62)
2026-09-10 15:53 UTC | llm-trader      | BUY      | BKR    | conf=7 entry=59.195 target=62.5 init_stop=58.16 (min(atr=1.812×2.5=4.53, 0.33×upside=1.09) | rescaled x1.00110 from fill 59.26 vs ref 59.20)
2026-09-10 14:51 UTC | llm-trader      | BUY      | GEHC   | conf=6 entry=66.31 target=70.5 init_stop=63.22 (min(atr=1.579×2.5=3.95, 0.33×upside=1.38) | rescaled x0.97361 from fill 64.56 vs ref 66.31)
2026-09-10 14:51 UTC | llm-trader      | BUY      | ABNB   | conf=6 entry=164.12 target=173.5 init_stop=166.54 (min(atr=5.103×2.5=12.76, 0.33×upside=3.10) | rescaled x1.03428 from fill 169.75 vs ref 164.12)
2026-09-10 14:08 UTC | intraday-reversion | BUY      | BAC    | O=62.65 entry=62.43 target=62.65 trail=$1.44
2026-09-10 13:49 UTC | llm-trader      | BUY      | META   | conf=5 entry=649.75 target=685.0 init_stop=632.9 (min(atr=19.996×2.5=49.99, 0.33×upside=11.63) | rescaled x0.99181 from fill 644.43 vs ref 649.75)
2026-09-10 13:49 UTC | llm-trader      | BUY      | AMD    | conf=6 entry=509.73 target=545.0 init_stop=497.4 (min(atr=19.698×2.5=49.25, 0.33×upside=11.64) | rescaled x0.99861 from fill 509.02 vs ref 509.73)
2026-09-10 13:31 UTC | live-signal      | LONG-B   | INTC   | DO: LONG-B INTC | conf=high exp=+2.77% hit=60% t=+6.2
2026-09-10 13:31 UTC | live-signal      | LONG-B   | META   | DO: LONG-B META | conf=high exp=+3.35% hit=59% t=+4.3
2026-09-09 19:44 UTC | llm-trader      | BUY      | CMCSA  | conf=6 entry=24.5 target=27.5 init_stop=23.55 (min(atr=0.701×2.5=1.75, 0.33×upside=0.99) | rescaled x1.00163 from fill 24.54 vs ref 24.50)
2026-09-09 18:39 UTC | llm-trader      | BUY      | META   | conf=7 entry=648.64 target=695.0 init_stop=638.01 (min(atr=20.240×2.5=50.60, 0.33×upside=15.30) | rescaled x1.00737 from fill 653.42 vs ref 648.64)
2026-09-09 18:39 UTC | llm-trader      | BUY      | CMCSA  | conf=6 entry=24.75 target=28.5 init_stop=23.45 (min(atr=0.701×2.5=1.75, 0.33×upside=1.24) | rescaled x0.99758 from fill 24.69 vs ref 24.75)
2026-09-09 18:38 UTC | llm-trader      | BUY      | CHTR   | conf=7 entry=136.3 target=152.0 init_stop=130.87 (min(atr=7.905×2.5=19.76, 0.33×upside=5.18) | rescaled x0.99809 from fill 136.04 vs ref 136.30)
2026-09-09 16:32 UTC | llm-trader      | BUY      | CMCSA  | conf=5 entry=24.29 target=27.5 init_stop=23.26 (min(atr=0.701×2.5=1.75, 0.33×upside=1.06) | rescaled x1.00124 from fill 24.32 vs ref 24.29)
2026-09-09 16:32 UTC | llm-trader      | BUY      | ABNB   | conf=5 entry=169.77 target=185.0 init_stop=164.68 (min(atr=5.206×2.5=13.02, 0.33×upside=5.03) | rescaled x0.99965 from fill 169.71 vs ref 169.77)
2026-09-09 16:32 UTC | llm-trader      | BUY      | SBUX   | conf=6 entry=104.32 target=112.5 init_stop=97.23 (min(atr=2.387×2.5=5.97, 0.33×upside=2.70) | rescaled x0.95677 from fill 99.81 vs ref 104.32)
2026-09-09 15:29 UTC | llm-trader      | BUY      | ABNB   | conf=6 entry=169.79 target=183.5 init_stop=165.11 (min(atr=5.206×2.5=13.02, 0.33×upside=4.52) | rescaled x0.99906 from fill 169.63 vs ref 169.79)
2026-09-09 14:36 UTC | intraday-reversion | BUY      | AAPL   | O=315.49 entry=313.84 target=315.49 trail=$8.36
2026-09-09 14:24 UTC | llm-trader      | BUY      | ABNB   | conf=5 entry=163.54 target=172.0 init_stop=168.51 (min(atr=5.181×2.5=12.95, 0.33×upside=2.79) | rescaled x1.04825 from fill 171.43 vs ref 163.54)
2026-09-09 13:31 UTC | live-signal      | LONG-B   | META   | DO: LONG-B META | conf=high exp=+3.35% hit=59% t=+4.3
2026-09-08 19:33 UTC | llm-trader      | BUY      | INTC   | conf=6 entry=105.09 target=112.0 init_stop=102.68 (min(atr=4.905×2.5=12.26, 0.33×upside=2.28) | rescaled x0.99876 from fill 104.96 vs ref 105.09)
2026-09-08 19:33 UTC | llm-trader      | BUY      | META   | conf=7 entry=613.93 target=645.0 init_stop=604.62 (min(atr=18.823×2.5=47.06, 0.33×upside=10.25) | rescaled x1.00156 from fill 614.89 vs ref 613.93)
2026-09-08 19:33 UTC | llm-trader      | BUY      | AMD    | conf=7 entry=506.0 target=538.0 init_stop=495.13 (min(atr=19.900×2.5=49.75, 0.33×upside=10.56) | rescaled x0.99937 from fill 505.68 vs ref 506.00)
2026-09-08 17:29 UTC | llm-trader      | BUY      | AMGN   | conf=6 entry=384.13 target=405.0 init_stop=391.31 (min(atr=11.480×2.5=28.70, 0.33×upside=6.89) | rescaled x1.03731 from fill 398.46 vs ref 384.13)
2026-09-08 17:29 UTC | llm-trader      | BUY      | BKNG   | conf=7 entry=188.66 target=202.0 init_stop=176.55 (min(atr=6.469×2.5=16.17, 0.33×upside=4.40) | rescaled x0.95818 from fill 180.77 vs ref 188.66)
2026-09-08 16:56 UTC | intraday-reversion | BUY      | XOM    | O=160.61 entry=158.89 target=160.61 trail=$10.0
2026-09-08 16:45 UTC | intraday-reversion | BUY      | CVX    | O=211.25 entry=209.87 target=211.25 trail=$7.92
2026-09-08 16:24 UTC | llm-trader      | BUY      | QCOM   | conf=6 entry=180.83 target=192.0 init_stop=173.25 (min(atr=5.664×2.5=14.16, 0.33×upside=3.69) | rescaled x0.97805 from fill 176.86 vs ref 180.83)
2026-09-08 14:19 UTC | llm-trader      | BUY      | QCOM   | conf=6 entry=180.85 target=192.5 init_stop=173.44 (min(atr=5.664×2.5=14.16, 0.33×upside=3.84) | rescaled x0.97982 from fill 177.20 vs ref 180.85)
2026-09-08 13:31 UTC | live-signal      | LONG-B   | ORCL   | DO: LONG-B ORCL | conf=high exp=+3.35% hit=59% t=+4.3
2026-09-07 13:31 UTC | live-signal      | LONG-B   | TSLA   | DO: LONG-B TSLA | conf=high exp=+2.77% hit=60% t=+6.2
2026-09-07 13:31 UTC | live-signal      | LONG-B   | ORCL   | DO: LONG-B ORCL | conf=high exp=+3.15% hit=61% t=+7.2
2026-09-07 13:31 UTC | live-signal      | LONG-B   | ADBE   | DO: LONG-B ADBE | conf=high exp=+2.77% hit=60% t=+6.2
2026-09-07 13:00 UTC | live-signal      | LONG-B   | MONDAYxBULL | DO: BUY SPY at open (favor a gap-down open — the ideal setup), SELL at close. Expected ~+0.22%. | conf=high exp=+0.22% hit=56% t=+8.7
2026-09-04 18:24 UTC | llm-trader      | BUY      | AMD    | conf=6 entry=472.0 target=505.0 init_stop=461.17 (min(atr=18.300×2.5=45.75, 0.33×upside=10.89) | rescaled x1.00013 from fill 472.06 vs ref 472.00)
2026-09-04 17:22 UTC | llm-trader      | BUY      | MSFT   | conf=5 entry=501.07 target=525.0 init_stop=492.88 (min(atr=10.215×2.5=25.54, 0.33×upside=7.90) | rescaled x0.99942 from fill 500.78 vs ref 501.07)
2026-09-04 17:21 UTC | llm-trader      | BUY      | ARM    | conf=6 entry=251.33 target=270.0 init_stop=244.9 (min(atr=13.972×2.5=34.93, 0.33×upside=6.16) | rescaled x0.99889 from fill 251.05 vs ref 251.33)
2026-09-04 17:21 UTC | llm-trader      | BUY      | NVDA   | conf=7 entry=231.09 target=248.0 init_stop=225.12 (min(atr=6.837×2.5=17.09, 0.33×upside=5.58) | rescaled x0.99829 from fill 230.69 vs ref 231.09)
2026-09-04 16:18 UTC | llm-trader      | BUY      | MSFT   | conf=6 entry=501.06 target=525.0 init_stop=492.9 (min(atr=10.215×2.5=25.54, 0.33×upside=7.90) | rescaled x0.99948 from fill 500.80 vs ref 501.06)
2026-09-04 16:18 UTC | llm-trader      | BUY      | META   | conf=6 entry=612.5 target=645.0 init_stop=602.73 (min(atr=19.050×2.5=47.63, 0.33×upside=10.72) | rescaled x1.00160 from fill 613.48 vs ref 612.50)
2026-09-04 16:18 UTC | llm-trader      | BUY      | NVDA   | conf=7 entry=231.14 target=248.0 init_stop=225.32 (min(atr=6.837×2.5=17.09, 0.33×upside=5.56) | rescaled x0.99883 from fill 230.87 vs ref 231.14)
2026-09-04 15:16 UTC | llm-trader      | BUY      | ARM    | conf=6 entry=253.27 target=270.0 init_stop=247.65 (min(atr=13.972×2.5=34.93, 0.33×upside=5.52) | rescaled x0.99961 from fill 253.17 vs ref 253.27)
2026-09-04 14:02 UTC | intraday-reversion | BUY      | JPM    | O=361.0 entry=359.99 target=361.0 trail=$7.44
2026-09-04 13:31 UTC | live-signal      | LONG-B   | AVGO   | DO: LONG-B AVGO | conf=high exp=+2.77% hit=60% t=+6.2
2026-09-04 13:31 UTC | live-signal      | LONG-B   | ORCL   | DO: LONG-B ORCL | conf=high exp=+3.15% hit=61% t=+7.2
2026-09-04 13:00 UTC | live-signal      | LONG-B   | FRIDAYxBULL | DO: BUY SPY at open, SELL at close. Expected ~+0.31%. | conf=high exp=+0.31% hit=59% t=+9.6
2026-09-03 19:12 UTC | llm-trader      | BUY      | AAPL   | conf=6 entry=327.48 target=345.0 init_stop=321.75 (min(atr=6.672×2.5=16.68, 0.33×upside=5.78) | rescaled x1.00015 from fill 327.53 vs ref 327.48)
2026-09-03 19:12 UTC | llm-trader      | BUY      | TSLA   | conf=7 entry=380.74 target=410.0 init_stop=371.31 (min(atr=13.732×2.5=34.33, 0.33×upside=9.66) | rescaled x1.00063 from fill 380.98 vs ref 380.74)
2026-09-03 18:10 UTC | llm-trader      | BUY      | MSFT   | conf=7 entry=514.69 target=540.0 init_stop=506.44 (min(atr=10.309×2.5=25.77, 0.33×upside=8.35) | rescaled x1.00019 from fill 514.79 vs ref 514.69)
2026-09-03 18:10 UTC | llm-trader      | BUY      | NVDA   | conf=6 entry=229.98 target=250.0 init_stop=223.54 (min(atr=6.923×2.5=17.31, 0.33×upside=6.61) | rescaled x1.00078 from fill 230.16 vs ref 229.98)
2026-09-03 18:09 UTC | llm-trader      | BUY      | META   | conf=7 entry=615.08 target=645.0 init_stop=605.24 (min(atr=19.539×2.5=48.85, 0.33×upside=9.87) | rescaled x1.00005 from fill 615.11 vs ref 615.08)
2026-09-03 17:08 UTC | llm-trader      | BUY      | ARM    | conf=6 entry=239.9 target=265.0 init_stop=231.81 (min(atr=13.807×2.5=34.52, 0.33×upside=8.28) | rescaled x1.00083 from fill 240.10 vs ref 239.90)
2026-09-03 17:08 UTC | llm-trader      | BUY      | TSLA   | conf=7 entry=382.465 target=410.0 init_stop=373.27 (min(atr=13.732×2.5=34.33, 0.33×upside=9.09) | rescaled x0.99970 from fill 382.35 vs ref 382.46)
2026-09-03 16:06 UTC | llm-trader      | BUY      | META   | conf=5 entry=617.0545 target=645.0 init_stop=608.1 (min(atr=19.539×2.5=48.85, 0.33×upside=9.22) | rescaled x1.00045 from fill 617.33 vs ref 617.05)
2026-09-03 16:06 UTC | llm-trader      | BUY      | NVDA   | conf=6 entry=227.285 target=245.0 init_stop=221.64 (min(atr=6.828×2.5=17.07, 0.33×upside=5.85) | rescaled x1.00090 from fill 227.49 vs ref 227.28)
2026-09-03 15:04 UTC | llm-trader      | BUY      | AAPL   | conf=6 entry=328.85 target=342.0 init_stop=324.65 (min(atr=6.664×2.5=16.66, 0.33×upside=4.34) | rescaled x1.00043 from fill 328.99 vs ref 328.85)
2026-09-03 15:04 UTC | llm-trader      | BUY      | TSLA   | conf=6 entry=379.5 target=405.0 init_stop=371.23 (min(atr=13.509×2.5=33.77, 0.33×upside=8.42) | rescaled x1.00040 from fill 379.65 vs ref 379.50)
2026-09-03 15:03 UTC | llm-trader      | BUY      | META   | conf=7 entry=608.94 target=635.0 init_stop=601.26 (min(atr=19.537×2.5=48.84, 0.33×upside=8.60) | rescaled x1.00153 from fill 609.87 vs ref 608.94)
2026-09-03 14:01 UTC | llm-trader      | BUY      | TSLA   | conf=5 entry=374.295 target=395.0 init_stop=365.8 (min(atr=13.316×2.5=33.29, 0.33×upside=6.83) | rescaled x0.99547 from fill 372.60 vs ref 374.30)
2026-09-03 14:01 UTC | llm-trader      | BUY      | NVDA   | conf=6 entry=227.48 target=245.0 init_stop=222.96 (min(atr=6.828×2.5=17.07, 0.33×upside=5.78) | rescaled x1.00567 from fill 228.77 vs ref 227.48)
2026-09-03 14:01 UTC | llm-trader      | BUY      | META   | conf=6 entry=612.75 target=645.0 init_stop=602.36 (min(atr=19.537×2.5=48.84, 0.33×upside=10.64) | rescaled x1.00041 from fill 613.00 vs ref 612.75)
2026-09-02 19:57 UTC | llm-trader      | BUY      | META   | conf=5 entry=578.79 target=610.0 init_stop=582.22 (min(atr=18.737×2.5=46.84, 0.33×upside=10.30) | rescaled x1.02415 from fill 592.77 vs ref 578.79)
2026-09-02 19:56 UTC | llm-trader      | BUY      | WFC    | conf=6 entry=87.75 target=92.0 init_stop=87.92 (min(atr=1.697×2.5=4.24, 0.33×upside=1.40) | rescaled x1.01823 from fill 89.35 vs ref 87.75)
2026-09-02 19:56 UTC | llm-trader      | BUY      | NVDA   | conf=6 entry=218.79 target=235.0 init_stop=218.83 (min(atr=7.013×2.5=17.53, 0.33×upside=5.35) | rescaled x1.02523 from fill 224.31 vs ref 218.79)
2026-09-02 16:44 UTC | llm-trader      | BUY      | META   | conf=6 entry=593.03 target=615.0 init_stop=585.86 (min(atr=18.737×2.5=46.84, 0.33×upside=7.25) | rescaled x1.00013 from fill 593.11 vs ref 593.03)
2026-09-02 16:43 UTC | llm-trader      | BUY      | MSFT   | conf=7 entry=494.66 target=512.0 init_stop=488.81 (min(atr=9.541×2.5=23.85, 0.33×upside=5.72) | rescaled x0.99974 from fill 494.53 vs ref 494.66)
2026-09-02 16:43 UTC | llm-trader      | BUY      | AAPL   | conf=6 entry=325.3 target=338.0 init_stop=321.21 (min(atr=6.570×2.5=16.43, 0.33×upside=4.19) | rescaled x1.00031 from fill 325.40 vs ref 325.30)
2026-09-02 15:41 UTC | llm-trader      | BUY      | AVGO   | conf=7 entry=370.525 target=385.0 init_stop=365.94 (min(atr=11.840×2.5=29.60, 0.33×upside=4.78) | rescaled x1.00053 from fill 370.72 vs ref 370.52)
2026-09-02 15:41 UTC | llm-trader      | BUY      | AMZN   | conf=6 entry=255.02 target=268.0 init_stop=250.75 (min(atr=6.034×2.5=15.09, 0.33×upside=4.28) | rescaled x1.00004 from fill 255.03 vs ref 255.02)
2026-09-02 15:23 UTC | intraday-reversion | BUY      | BLK    | O=1128.79 entry=1123.43 target=1128.79 trail=$32.16
2026-09-02 14:39 UTC | llm-trader      | BUY      | CRM    | conf=6 entry=258.11 target=275.0 init_stop=250.91 (min(atr=10.302×2.5=25.76, 0.33×upside=5.57) | rescaled x0.99353 from fill 256.44 vs ref 258.11)
2026-09-02 14:18 UTC | intraday-reversion | BUY      | MRK    | O=151.5 entry=150.43 target=151.5 trail=$4.76
2026-09-02 13:37 UTC | llm-trader      | BUY      | MSFT   | conf=6 entry=497.8 target=525.0 init_stop=487.12 (min(atr=9.424×2.5=23.56, 0.33×upside=8.98) | rescaled x0.99652 from fill 496.07 vs ref 497.80)
2026-09-02 13:37 UTC | llm-trader      | BUY      | AAPL   | conf=7 entry=326.53 target=345.0 init_stop=318.26 (min(atr=6.456×2.5=16.14, 0.33×upside=6.10) | rescaled x0.99323 from fill 324.32 vs ref 326.53)
2026-09-01 17:24 UTC | llm-trader      | BUY      | XOM    | conf=6 entry=163.94 target=178.0 init_stop=159.28 (min(atr=3.380×2.5=8.45, 0.33×upside=4.64) | rescaled x0.99988 from fill 163.92 vs ref 163.94)
2026-09-01 17:24 UTC | llm-trader      | BUY      | AAPL   | conf=7 entry=325.31 target=342.0 init_stop=319.6 (min(atr=6.759×2.5=16.90, 0.33×upside=5.51) | rescaled x0.99939 from fill 325.11 vs ref 325.31)
2026-09-01 16:26 UTC | intraday-reversion | BUY      | PM     | O=190.35 entry=189.21 target=190.35 trail=$8.08
2026-09-01 16:22 UTC | llm-trader      | BUY      | MSFT   | conf=6 entry=499.72 target=515.0 init_stop=494.75 (min(atr=9.969×2.5=24.92, 0.33×upside=5.04) | rescaled x1.00014 from fill 499.79 vs ref 499.72)
2026-09-01 16:21 UTC | llm-trader      | BUY      | AAPL   | conf=7 entry=325.48 target=338.0 init_stop=321.33 (min(atr=6.754×2.5=16.88, 0.33×upside=4.13) | rescaled x0.99994 from fill 325.46 vs ref 325.48)
2026-09-01 15:34 UTC | intraday-reversion | BUY      | MRK    | O=150.23 entry=149.26 target=150.23 trail=$5.8
2026-09-01 15:20 UTC | llm-trader      | BUY      | MSFT   | conf=6 entry=500.55 target=518.0 init_stop=495.19 (min(atr=9.969×2.5=24.92, 0.33×upside=5.76) | rescaled x1.00080 from fill 500.95 vs ref 500.55)
2026-09-01 15:19 UTC | llm-trader      | BUY      | AAPL   | conf=7 entry=324.43 target=336.5 init_stop=320.97 (min(atr=6.656×2.5=16.64, 0.33×upside=3.98) | rescaled x1.00163 from fill 324.96 vs ref 324.43)
2026-09-01 14:18 UTC | llm-trader      | BUY      | AMZN   | conf=6 entry=253.99 target=268.0 init_stop=249.55 (min(atr=6.219×2.5=15.55, 0.33×upside=4.62) | rescaled x1.00071 from fill 254.17 vs ref 253.99)
2026-09-01 14:17 UTC | llm-trader      | BUY      | ARM    | conf=7 entry=238.78 target=248.5 init_stop=228.7 (min(atr=15.399×2.5=38.50, 0.33×upside=3.21) | rescaled x0.97085 from fill 231.82 vs ref 238.78)
2026-08-31 19:14 UTC | llm-trader      | BUY      | PLTR   | conf=6 entry=187.54 target=198.0 init_stop=184.09 (min(atr=7.239×2.5=18.10, 0.33×upside=3.45))
2026-08-31 19:14 UTC | llm-trader      | BUY      | CRWD   | conf=6 entry=229.7 target=245.0 init_stop=224.65 (min(atr=12.143×2.5=30.36, 0.33×upside=5.05))
2026-08-31 19:14 UTC | llm-trader      | BUY      | CRM    | conf=7 entry=260.82 target=275.0 init_stop=256.14 (min(atr=10.504×2.5=26.26, 0.33×upside=4.68))
2026-08-31 18:13 UTC | llm-trader      | BUY      | BA     | conf=6 entry=207.14 target=214.8 init_stop=204.61 (min(atr=4.513×2.5=11.28, 0.33×upside=2.53))
2026-08-31 18:12 UTC | llm-trader      | BUY      | TGT    | conf=5 entry=161.63 target=168.2 init_stop=159.46 (min(atr=4.895×2.5=12.24, 0.33×upside=2.17))
2026-08-31 18:12 UTC | llm-trader      | BUY      | KHC    | conf=6 entry=25.655 target=27.15 init_stop=25.16 (min(atr=0.716×2.5=1.79, 0.33×upside=0.49))
2026-08-31 16:13 UTC | intraday-reversion | BUY      | XOM    | O=159.94 entry=159.02 target=159.94 trail=$6.6
2026-08-31 16:07 UTC | intraday-reversion | BUY      | CVX    | O=206.08 entry=204.37 target=206.08 trail=$9.36
2026-08-31 16:05 UTC | llm-trader      | BUY      | AAPL   | conf=6 entry=314.62 target=328.0 init_stop=310.2 (min(atr=6.201×2.5=15.50, 0.33×upside=4.42))
2026-08-31 16:05 UTC | llm-trader      | BUY      | AVGO   | conf=7 entry=368.11 target=385.0 init_stop=362.54 (min(atr=12.517×2.5=31.29, 0.33×upside=5.57))
2026-08-31 16:04 UTC | llm-trader      | BUY      | NVDA   | conf=6 entry=219.15 target=235.0 init_stop=213.92 (min(atr=7.067×2.5=17.67, 0.33×upside=5.23))
2026-08-31 15:02 UTC | llm-trader      | BUY      | CDW    | conf=6 entry=149.15 target=158.0 init_stop=146.23 (min(atr=7.538×2.5=18.84, 0.33×upside=2.92))
2026-08-31 15:01 UTC | llm-trader      | BUY      | MSFT   | conf=7 entry=510.88 target=535.0 init_stop=502.92 (min(atr=10.012×2.5=25.03, 0.33×upside=7.96))
2026-08-31 13:59 UTC | llm-trader      | BUY      | CRWD   | conf=6 entry=228.405 target=245.0 init_stop=222.93 (min(atr=12.143×2.5=30.36, 0.33×upside=5.48))
2026-08-31 13:59 UTC | llm-trader      | BUY      | ARM    | conf=6 entry=242.69 target=260.0 init_stop=236.98 (min(atr=15.369×2.5=38.42, 0.33×upside=5.71))
2026-08-31 13:59 UTC | llm-trader      | BUY      | NVDA   | conf=7 entry=218.395 target=235.0 init_stop=212.92 (min(atr=6.978×2.5=17.45, 0.33×upside=5.48))
2026-08-31 13:14 UTC | live-signal      | LONG-B   | MONDAYxBULL | DO: BUY SPY at open (favor a gap-down open — the ideal setup), SELL at close. Expected ~+0.22%. | conf=high exp=+0.22% hit=56% t=+8.7
2026-08-31 13:14 UTC | live-signal      | LONG-B   | H12-MONTHEND-LIFT | DO: BUY SPY at open, SELL at close. Universal effect — works in any regime. | conf=medium exp=+0.23% hit=55% t=+7.2
2026-08-28 19:40 UTC | llm-trader      | BUY      | PLTR   | conf=7 entry=186.75 target=200.0 init_stop=182.38 (min(atr=9.030×2.5=22.57, 0.33×upside=4.37))
2026-08-28 19:40 UTC | llm-trader      | BUY      | ARM    | conf=6 entry=240.27 target=255.0 init_stop=235.41 (min(atr=17.413×2.5=43.53, 0.33×upside=4.86))
2026-08-28 18:37 UTC | llm-trader      | BUY      | ARM    | conf=6 entry=241.09 target=258.0 init_stop=235.51 (min(atr=17.413×2.5=43.53, 0.33×upside=5.58))
2026-08-28 18:37 UTC | llm-trader      | BUY      | AAPL   | conf=6 entry=319.66 target=332.0 init_stop=315.59 (min(atr=6.292×2.5=15.73, 0.33×upside=4.07))
2026-08-28 18:37 UTC | llm-trader      | BUY      | MSFT   | conf=7 entry=514.65 target=535.0 init_stop=507.93 (min(atr=10.820×2.5=27.05, 0.33×upside=6.72))
2026-08-28 17:33 UTC | llm-trader      | BUY      | PLTR   | conf=7 entry=185.88 target=205.0 init_stop=179.57 (min(atr=9.030×2.5=22.57, 0.33×upside=6.31))
2026-08-28 17:33 UTC | llm-trader      | BUY      | CRWD   | conf=6 entry=217.04 target=235.0 init_stop=211.11 (min(atr=11.937×2.5=29.84, 0.33×upside=5.93))
2026-08-28 17:32 UTC | llm-trader      | BUY      | AMD    | conf=8 entry=471.56 target=495.0 init_stop=463.82 (min(atr=21.612×2.5=54.03, 0.33×upside=7.74))
2026-08-28 16:29 UTC | llm-trader      | BUY      | MSFT   | conf=7 entry=516.0 target=535.0 init_stop=509.73 (min(atr=10.774×2.5=26.94, 0.33×upside=6.27))
2026-08-28 15:26 UTC | llm-trader      | BUY      | META   | conf=6 entry=583.71 target=605.0 init_stop=576.68 (min(atr=17.842×2.5=44.60, 0.33×upside=7.03))
2026-08-28 15:25 UTC | llm-trader      | BUY      | CRWD   | conf=6 entry=217.71 target=235.0 init_stop=212.0 (min(atr=11.937×2.5=29.84, 0.33×upside=5.71))
2026-08-28 15:25 UTC | llm-trader      | BUY      | ADSK   | conf=7 entry=261.85 target=278.0 init_stop=256.52 (min(atr=10.062×2.5=25.16, 0.33×upside=5.33))
2026-08-28 14:23 UTC | llm-trader      | BUY      | AZN    | conf=5 entry=163.06 target=170.0 init_stop=160.77 (min(atr=3.292×2.5=8.23, 0.33×upside=2.29))
2026-08-28 14:22 UTC | llm-trader      | BUY      | ADSK   | conf=6 entry=258.8 target=275.0 init_stop=253.45 (min(atr=10.062×2.5=25.16, 0.33×upside=5.35))
2026-08-28 14:22 UTC | llm-trader      | BUY      | CRWD   | conf=7 entry=212.16 target=235.0 init_stop=204.62 (min(atr=11.937×2.5=29.84, 0.33×upside=7.54))
2026-08-28 14:11 UTC | intraday-reversion | BUY      | XOM    | O=156.6 entry=155.71 target=156.6 trail=$3.28
2026-08-28 13:31 UTC | live-signal      | LONG-B   | CRM    | DO: LONG-B CRM | conf=high exp=+3.35% hit=59% t=+4.3
2026-08-28 12:59 UTC | live-signal      | LONG-B   | T-1xBULL | DO: BUY SPY at open, SELL at close. Expected ~+0.18% (smaller than bear-regime version). | conf=low exp=+0.18% hit=57% t=+3.1
2026-08-28 12:59 UTC | live-signal      | LONG-B   | FRIDAYxBULL | DO: BUY SPY at open, SELL at close. Expected ~+0.31%. | conf=high exp=+0.31% hit=59% t=+9.6
2026-08-28 12:59 UTC | live-signal      | LONG-B   | H12-MONTHEND-LIFT | DO: BUY SPY at open, SELL at close. Universal effect — works in any regime. | conf=medium exp=+0.23% hit=55% t=+7.2
2026-08-27 19:20 UTC | llm-trader      | BUY      | AMD    | conf=5 entry=471.635 target=505.0 init_stop=460.62 (min(atr=22.825×2.5=57.06, 0.33×upside=11.01))
2026-08-27 19:20 UTC | llm-trader      | BUY      | META   | conf=6 entry=570.46 target=610.0 init_stop=557.41 (min(atr=18.964×2.5=47.41, 0.33×upside=13.05))
2026-08-27 19:19 UTC | llm-trader      | BUY      | NVDA   | conf=7 entry=226.56 target=245.0 init_stop=220.47 (min(atr=7.211×2.5=18.03, 0.33×upside=6.09))
2026-08-27 18:17 UTC | llm-trader      | BUY      | AAPL   | conf=6 entry=316.83 target=325.0 init_stop=314.13 (min(atr=6.313×2.5=15.78, 0.33×upside=2.70))
2026-08-27 18:17 UTC | llm-trader      | BUY      | ARM    | conf=7 entry=251.29 target=265.0 init_stop=246.77 (min(atr=17.731×2.5=44.33, 0.33×upside=4.52))
2026-08-27 17:16 UTC | llm-trader      | BUY      | NVDA   | conf=7 entry=229.96 target=255.0 init_stop=221.7 (min(atr=7.176×2.5=17.94, 0.33×upside=8.26))
2026-08-27 17:15 UTC | llm-trader      | BUY      | ARM    | conf=7 entry=250.34 target=275.0 init_stop=242.2 (min(atr=17.683×2.5=44.21, 0.33×upside=8.14))
2026-08-27 17:15 UTC | llm-trader      | BUY      | CRM    | conf=8 entry=249.39 target=265.0 init_stop=244.24 (min(atr=10.262×2.5=25.66, 0.33×upside=5.15))
2026-08-27 16:13 UTC | llm-trader      | BUY      | CRWD   | conf=7 entry=222.15 target=235.0 init_stop=217.91 (min(atr=11.367×2.5=28.42, 0.33×upside=4.24))
2026-08-27 15:11 UTC | llm-trader      | BUY      | ADSK   | conf=5 entry=271.135 target=285.0 init_stop=266.56 (min(atr=9.512×2.5=23.78, 0.33×upside=4.58))
2026-08-27 15:11 UTC | llm-trader      | BUY      | CRWD   | conf=6 entry=223.67 target=240.0 init_stop=218.28 (min(atr=11.367×2.5=28.42, 0.33×upside=5.39))
2026-08-27 15:11 UTC | llm-trader      | BUY      | CRM    | conf=7 entry=249.72 target=265.0 init_stop=244.68 (min(atr=10.262×2.5=25.66, 0.33×upside=5.04))
2026-08-27 14:16 UTC | intraday-reversion | BUY      | UNP    | O=308.0 entry=306.73 target=308.0 trail=$6.96
2026-08-27 14:13 UTC | intraday-reversion | BUY      | JPM    | O=354.68 entry=353.1 target=354.68 trail=$11.56
2026-08-27 14:06 UTC | llm-trader      | BUY      | PLTR   | conf=6 entry=183.97 target=205.0 init_stop=177.03 (min(atr=8.996×2.5=22.49, 0.33×upside=6.94))
2026-08-27 14:06 UTC | llm-trader      | BUY      | META   | conf=6 entry=581.33 target=620.0 init_stop=568.57 (min(atr=18.582×2.5=46.46, 0.33×upside=12.76))
2026-08-27 14:06 UTC | llm-trader      | BUY      | NVDA   | conf=7 entry=225.16 target=245.0 init_stop=218.61 (min(atr=6.879×2.5=17.20, 0.33×upside=6.55))
2026-08-27 13:31 UTC | live-signal      | LONG-B   | ADBE   | DO: LONG-B ADBE | conf=high exp=+2.77% hit=60% t=+6.2
2026-08-27 13:31 UTC | live-signal      | LONG-B   | META   | DO: LONG-B META | conf=high exp=+3.15% hit=61% t=+7.2
2026-08-26 19:04 UTC | llm-trader      | BUY      | AMD    | conf=6 entry=482.75 target=505.0 init_stop=475.41 (min(atr=24.255×2.5=60.64, 0.33×upside=7.34))
2026-08-26 19:03 UTC | llm-trader      | BUY      | CSCO   | conf=5 entry=112.65 target=118.5 init_stop=110.72 (min(atr=3.653×2.5=9.13, 0.33×upside=1.93))
2026-08-26 17:00 UTC | llm-trader      | BUY      | CAT    | conf=5 entry=821.28 target=865.0 init_stop=806.85 (min(atr=30.781×2.5=76.95, 0.33×upside=14.43))
2026-08-26 17:00 UTC | llm-trader      | BUY      | META   | conf=6 entry=576.33 target=610.0 init_stop=565.22 (min(atr=18.799×2.5=47.00, 0.33×upside=11.11))
2026-08-26 16:59 UTC | llm-trader      | BUY      | AMD    | conf=7 entry=482.79 target=510.0 init_stop=473.81 (min(atr=24.255×2.5=60.64, 0.33×upside=8.98))
2026-08-26 16:56 UTC | intraday-reversion | BUY      | PM     | O=195.0 entry=194.07 target=195.0 trail=$5.2
2026-08-26 15:57 UTC | llm-trader      | BUY      | AMD    | conf=6 entry=483.73 target=510.0 init_stop=475.06 (min(atr=24.255×2.5=60.64, 0.33×upside=8.67))
2026-08-26 15:57 UTC | llm-trader      | BUY      | META   | conf=6 entry=577.81 target=610.0 init_stop=567.19 (min(atr=18.799×2.5=47.00, 0.33×upside=10.62))
2026-08-26 15:57 UTC | llm-trader      | BUY      | NVDA   | conf=7 entry=210.96 target=228.0 init_stop=205.34 (min(atr=6.133×2.5=15.33, 0.33×upside=5.62))
2026-08-26 14:55 UTC | llm-trader      | BUY      | AVGO   | conf=4 entry=352.63 target=360.0 init_stop=350.2 (min(atr=14.088×2.5=35.22, 0.33×upside=2.43))
2026-08-26 14:55 UTC | llm-trader      | BUY      | AMAT   | conf=5 entry=479.67 target=488.0 init_stop=476.92 (min(atr=24.831×2.5=62.08, 0.33×upside=2.75))
2026-08-26 14:55 UTC | llm-trader      | BUY      | ADP    | conf=6 entry=269.31 target=274.5 init_stop=267.6 (min(atr=6.118×2.5=15.30, 0.33×upside=1.71))
2026-08-26 14:42 UTC | intraday-reversion | BUY      | BLK    | O=1175.71 entry=1172.35 target=1175.71 trail=$25.2
2026-08-26 13:53 UTC | llm-trader      | BUY      | NVDA   | conf=7 entry=212.65 target=205.0 init_stop=197.44 (atr=6.083×2.5)
2026-08-26 13:53 UTC | llm-trader      | BUY      | MSFT   | conf=6 entry=495.7 target=510.0 init_stop=490.98 (min(atr=11.305×2.5=28.26, 0.33×upside=4.72))
2026-08-26 13:53 UTC | llm-trader      | BUY      | AAPL   | conf=6 entry=311.5 target=318.5 init_stop=309.19 (min(atr=7.410×2.5=18.53, 0.33×upside=2.31))
2026-08-26 13:31 UTC | live-signal      | LONG-B   | AMD    | DO: LONG-B AMD | conf=high exp=+3.15% hit=61% t=+7.2
2026-08-25 19:50 UTC | llm-trader      | BUY      | MSFT   | conf=6 entry=490.6 target=505.0 init_stop=485.85 (min(atr=14.073×2.5=35.18, 0.33×upside=4.75))
2026-08-25 19:50 UTC | llm-trader      | BUY      | AAPL   | conf=6 entry=309.18 target=320.0 init_stop=305.61 (min(atr=7.763×2.5=19.41, 0.33×upside=3.57))
2026-08-25 18:47 UTC | llm-trader      | BUY      | PLTR   | conf=5 entry=173.47 target=182.0 init_stop=170.66 (min(atr=8.448×2.5=21.12, 0.33×upside=2.81))
2026-08-25 18:47 UTC | llm-trader      | BUY      | META   | conf=7 entry=565.35 target=585.0 init_stop=558.87 (min(atr=19.697×2.5=49.24, 0.33×upside=6.48))
2026-08-25 18:47 UTC | llm-trader      | BUY      | NVDA   | conf=6 entry=212.84 target=225.0 init_stop=208.83 (min(atr=6.369×2.5=15.92, 0.33×upside=4.01))
2026-08-25 17:45 UTC | llm-trader      | BUY      | TSLA   | conf=5 entry=353.13 target=375.0 init_stop=345.91 (min(atr=11.920×2.5=29.80, 0.33×upside=7.22))
2026-08-25 17:45 UTC | llm-trader      | BUY      | MSFT   | conf=7 entry=490.16 target=510.0 init_stop=483.61 (min(atr=14.012×2.5=35.03, 0.33×upside=6.55))
2026-08-25 17:45 UTC | llm-trader      | BUY      | AAPL   | conf=6 entry=309.675 target=322.0 init_stop=305.61 (min(atr=7.751×2.5=19.38, 0.33×upside=4.07))
2026-08-25 14:39 UTC | llm-trader      | BUY      | MSFT   | conf=6 entry=487.34 target=495.0 init_stop=484.81 (min(atr=13.968×2.5=34.92, 0.33×upside=2.53))
2026-08-25 14:39 UTC | llm-trader      | BUY      | AAPL   | conf=7 entry=310.225 target=318.5 init_stop=307.49 (min(atr=7.664×2.5=19.16, 0.33×upside=2.73))
2026-08-25 13:37 UTC | llm-trader      | BUY      | AEP    | conf=5 entry=121.98 target=126.5 init_stop=120.49 (min(atr=2.419×2.5=6.05, 0.33×upside=1.49))
2026-08-25 13:36 UTC | llm-trader      | BUY      | AMGN   | conf=7 entry=444.36 target=465.0 init_stop=437.55 (min(atr=11.096×2.5=27.74, 0.33×upside=6.81))
2026-08-25 13:36 UTC | llm-trader      | BUY      | MSFT   | conf=6 entry=485.3 target=502.0 init_stop=479.79 (min(atr=13.835×2.5=34.59, 0.33×upside=5.51))
2026-08-24 18:31 UTC | llm-trader      | BUY      | MSFT   | conf=6 entry=488.7 target=505.0 init_stop=483.32 (min(atr=14.336×2.5=35.84, 0.33×upside=5.38))
2026-08-24 18:30 UTC | llm-trader      | BUY      | COP    | conf=7 entry=133.8 target=142.0 init_stop=131.09 (min(atr=3.390×2.5=8.48, 0.33×upside=2.71))
2026-08-24 18:30 UTC | llm-trader      | BUY      | AAPL   | conf=6 entry=311.8 target=322.0 init_stop=308.43 (min(atr=7.885×2.5=19.71, 0.33×upside=3.37))
2026-08-24 17:29 UTC | llm-trader      | BUY      | COP    | conf=6 entry=134.9 target=140.0 init_stop=133.22 (min(atr=3.390×2.5=8.48, 0.33×upside=1.68))
2026-08-24 17:28 UTC | llm-trader      | BUY      | MSFT   | conf=7 entry=488.86 target=498.0 init_stop=485.84 (min(atr=14.336×2.5=35.84, 0.33×upside=3.02))
2026-08-24 17:28 UTC | llm-trader      | BUY      | AAPL   | conf=7 entry=312.06 target=318.5 init_stop=309.93 (min(atr=7.885×2.5=19.71, 0.33×upside=2.13))
2026-08-24 16:26 UTC | llm-trader      | BUY      | NVDA   | conf=7 entry=210.84 target=225.0 init_stop=206.17 (min(atr=6.303×2.5=15.76, 0.33×upside=4.67))
2026-08-24 15:12 UTC | intraday-reversion | BUY      | CVX    | O=203.67 entry=202.48 target=203.67 trail=$6.52
2026-08-24 14:23 UTC | llm-trader      | BUY      | AMD    | conf=6 entry=453.61 target=520.0 init_stop=431.7 (min(atr=27.251×2.5=68.13, 0.33×upside=21.91))
2026-08-24 14:22 UTC | llm-trader      | BUY      | NVDA   | conf=7 entry=208.82 target=245.0 init_stop=196.88 (min(atr=6.303×2.5=15.76, 0.33×upside=11.94))
2026-08-24 13:02 UTC | live-signal      | LONG-B   | POST-OPEXxBULL | DO: BUY SPY at open, SELL at close. Expected ~+0.46%. Strong signal, act on it. | conf=high exp=+0.46% hit=63% t=+8.7
2026-08-24 13:02 UTC | live-signal      | LONG-B   | MONDAYxBULL | DO: BUY SPY at open (favor a gap-down open — the ideal setup), SELL at close. Expected ~+0.22%. | conf=high exp=+0.22% hit=56% t=+8.7
2026-08-21 15:12 UTC | intraday-reversion | BUY      | XOM    | O=166.54 entry=165.68 target=166.54 trail=$5.84
2026-08-21 14:48 UTC | intraday-reversion | BUY      | JPM    | O=354.07 entry=352.8 target=354.07 trail=$11.16
2026-08-20 14:07 UTC | intraday-reversion | BUY      | NVDA   | O=218.39 entry=217.57 target=218.39 trail=$5.88
2026-08-20 13:31 UTC | live-signal      | LONG-B   | TGT    | DO: LONG-B TGT | conf=high exp=+2.77% hit=60% t=+6.2
2026-08-20 13:31 UTC | live-signal      | LONG-B   | MRK    | DO: LONG-B MRK | conf=high exp=+3.35% hit=59% t=+4.3
2026-08-19 14:21 UTC | llm-trader      | BUY      | NVDA   | conf=5 entry=892.15 target=934.0 init_stop=878.34 (min(atr=6.811×2.5=17.03, 0.33×upside=13.81))
2026-08-19 14:21 UTC | llm-trader      | BUY      | JPM    | conf=6 entry=198.5 target=204.7 init_stop=196.45 (min(atr=5.866×2.5=14.67, 0.33×upside=2.05))
2026-08-19 13:31 UTC | live-signal      | LONG-B   | INTC   | DO: LONG-B INTC | conf=high exp=+2.77% hit=60% t=+6.2
2026-08-19 13:31 UTC | live-signal      | LONG-B   | TGT    | DO: LONG-B TGT | conf=high exp=+2.77% hit=60% t=+6.2
2026-08-19 13:31 UTC | live-signal      | LONG-B   | AMD    | DO: LONG-B AMD | conf=high exp=+2.77% hit=60% t=+6.2
2026-08-18 16:04 UTC | intraday-reversion | BUY      | BAC    | O=63.99 entry=63.73 target=63.99 trail=$1.6
2026-08-18 14:47 UTC | intraday-reversion | BUY      | CVX    | O=205.03 entry=204.09 target=205.03 trail=$4.76
2026-08-18 14:42 UTC | intraday-reversion | BUY      | XOM    | O=164.35 entry=163.87 target=164.35 trail=$3.68
2026-08-18 14:13 UTC | intraday-reversion | BUY      | NVDA   | O=220.37 entry=219.05 target=220.37 trail=$5.08
2026-08-17 20:03 UTC | llm-trader      | BUY      | NVDA   | conf=7 entry=128.75 target=135.9 init_stop=126.39 [parent placed, awaiting fill]
2026-08-17 20:02 UTC | llm-trader      | BUY      | JPM    | conf=6 entry=198.5 target=204.75 init_stop=196.44 [parent placed, awaiting fill]
2026-08-17 16:54 UTC | llm-trader      | BUY      | NVDA   | conf=7 entry=128.9 target=134.2 init_stop=127.15 (min(atr=6.880×2.5=17.20, 0.33×upside=1.75))
2026-08-17 16:54 UTC | llm-trader      | BUY      | JPM    | conf=6 entry=198.45 target=203.75 init_stop=196.7 (min(atr=5.815×2.5=14.54, 0.33×upside=1.75))
2026-08-17 13:06 UTC | live-signal      | LONG-B   | MONDAYxBULL | DO: BUY SPY at open (favor a gap-down open — the ideal setup), SELL at close. Expected ~+0.22%. | conf=high exp=+0.22% hit=56% t=+8.7
2026-08-14 16:34 UTC | intraday-reversion | BUY      | UNP    | O=298.05 entry=296.47 target=298.05 trail=$9.28
2026-08-14 15:23 UTC | llm-trader      | BUY      | NVDA   | conf=7 entry=134.25 target=138.9 init_stop=132.72 (min(atr=7.055×2.5=17.64, 0.33×upside=1.53))
2026-08-14 15:22 UTC | llm-trader      | BUY      | JPM    | conf=6 entry=218.5 target=223.75 init_stop=216.77 (min(atr=6.040×2.5=15.10, 0.33×upside=1.73))
2026-08-14 14:52 UTC | intraday-reversion | BUY      | BA     | O=231.63 entry=230.63 target=231.63 trail=$5.16
2026-08-14 13:08 UTC | live-signal      | LONG-B   | FRIDAYxBULL | DO: BUY SPY at open, SELL at close. Expected ~+0.31%. | conf=high exp=+0.31% hit=59% t=+9.6
2026-08-13 17:36 UTC | llm-trader      | BUY      | UNH    | conf=6 entry=542.1 target=579.0 init_stop=529.92 (min(atr=10.668×2.5=26.67, 0.33×upside=12.18))
2026-08-13 17:35 UTC | llm-trader      | BUY      | JPM    | conf=6 entry=218.75 target=234.5 init_stop=213.55 (min(atr=6.165×2.5=15.41, 0.33×upside=5.20))
2026-08-13 17:35 UTC | llm-trader      | BUY      | NVDA   | conf=7 entry=138.5 target=147.2 init_stop=135.63 (min(atr=7.243×2.5=18.11, 0.33×upside=2.87))
2026-08-13 17:30 UTC | live-signal      | LONG-1   | INTC   | DO: LONG-1 INTC | conf=medium exp=+0.19% hit=53% t=+2.4
2026-08-13 16:31 UTC | llm-trader      | BUY      | NVDA   | conf=7 entry=862.3 target=910.0 init_stop=846.56 (min(atr=7.243×2.5=18.11, 0.33×upside=15.74))
2026-08-13 16:31 UTC | llm-trader      | BUY      | JPM    | conf=6 entry=198.5 target=204.75 init_stop=196.44 (min(atr=6.165×2.5=15.41, 0.33×upside=2.06))
2026-08-13 16:03 UTC | intraday-reversion | BUY      | AMZN   | O=267.24 entry=265.86 target=267.24 trail=$7.68
2026-08-13 15:24 UTC | intraday-reversion | BUY      | ABBV   | O=252.94 entry=250.97 target=252.94 trail=$9.44
2026-08-13 14:25 UTC | llm-trader      | BUY      | NVDA   | conf=7 entry=128.3 target=134.9 init_stop=126.12 (min(atr=7.216×2.5=18.04, 0.33×upside=2.18))
2026-08-13 14:24 UTC | llm-trader      | BUY      | JPM    | conf=6 entry=198.5 target=204.7 init_stop=196.45 (min(atr=6.143×2.5=15.36, 0.33×upside=2.05))
2026-08-13 13:31 UTC | live-signal      | LONG-B   | ORCL   | DO: LONG-B ORCL | conf=high exp=+3.35% hit=59% t=+4.3
2026-08-13 13:31 UTC | live-signal      | LONG-B   | INTC   | DO: LONG-B INTC | conf=high exp=+3.15% hit=61% t=+7.2
2026-08-12 14:05 UTC | intraday-reversion | BUY      | V      | O=361.0 entry=360.05 target=361.0 trail=$9.4
2026-08-12 13:31 UTC | live-signal      | LONG-B   | INTC   | DO: LONG-B INTC | conf=high exp=+3.15% hit=61% t=+7.2
2026-08-11 15:09 UTC | intraday-reversion | BUY      | BA     | O=235.61 entry=234.19 target=235.61 trail=$6.0
2026-08-11 14:31 UTC | intraday-reversion | BUY      | JNJ    | O=261.23 entry=259.23 target=261.23 trail=$11.68
2026-08-11 14:21 UTC | intraday-reversion | BUY      | HON    | O=242.32 entry=241.57 target=242.32 trail=$9.96
2026-08-11 13:37 UTC | llm-trader      | BUY      | JPM    | conf=5 entry=218.3 target=246.9 init_stop=208.86 (min(atr=6.448×2.5=16.12, 0.33×upside=9.44))
2026-08-11 13:37 UTC | llm-trader      | BUY      | NVDA   | conf=6 entry=138.45 target=147.9 init_stop=135.33 (min(atr=7.451×2.5=18.63, 0.33×upside=3.12))
2026-08-11 13:31 UTC | live-signal      | LONG-B   | INTC   | DO: LONG-B INTC | conf=high exp=+2.77% hit=60% t=+6.2
2026-08-10 15:43 UTC | intraday-reversion | BUY      | AVGO   | O=427.53 entry=425.81 target=427.53 trail=$10.68
2026-08-10 14:12 UTC | intraday-reversion | BUY      | V      | O=362.0 entry=359.76 target=362.0 trail=$8.68
2026-08-10 13:00 UTC | live-signal      | LONG-B   | MONDAYxBULL | DO: BUY SPY at open (favor a gap-down open — the ideal setup), SELL at close. Expected ~+0.22%. | conf=high exp=+0.22% hit=56% t=+8.7
2026-08-07 15:35 UTC | intraday-reversion | BUY      | GE     | O=374.05 entry=371.88 target=374.05 trail=$8.8
2026-08-07 15:34 UTC | intraday-reversion | BUY      | BA     | O=232.63 entry=231.31 target=232.63 trail=$5.4
2026-08-07 15:03 UTC | llm-trader      | BUY      | NVDA   | conf=7 entry=138.75 target=149.0 init_stop=135.37 (min(atr=7.688×2.5=19.22, 0.33×upside=3.38))
2026-08-07 15:03 UTC | llm-trader      | BUY      | JPM    | conf=6 entry=218.5 target=237.9 init_stop=212.1 (min(atr=7.563×2.5=18.91, 0.33×upside=6.40))
2026-08-07 13:31 UTC | live-signal      | LONG-B   | CRM    | DO: LONG-B CRM | conf=high exp=+2.77% hit=60% t=+6.2
2026-08-07 13:00 UTC | live-signal      | LONG-B   | FRIDAYxBULL | DO: BUY SPY at open, SELL at close. Expected ~+0.31%. | conf=high exp=+0.31% hit=59% t=+9.6
2026-08-06 15:37 UTC | intraday-reversion | BUY      | HON    | O=248.41 entry=242.86 target=248.41 trail=$5.48
2026-08-06 15:34 UTC | intraday-reversion | BUY      | MS     | O=217.5 entry=216.13 target=217.5 trail=$6.68
2026-08-06 15:34 UTC | intraday-reversion | BUY      | GS     | O=1057.02 entry=1049.18 target=1057.02 trail=$44.08
2026-08-06 15:33 UTC | intraday-reversion | BUY      | VZ     | O=47.07 entry=46.71 target=47.07 trail=$1.64
2026-08-06 15:32 UTC | intraday-reversion | BUY      | BA     | O=239.09 entry=234.78 target=239.09 trail=$5.12
2026-08-06 15:20 UTC | intraday-reversion | BUY      | GOOGL  | O=360.96 entry=359.18 target=360.96 trail=$12.68
2026-08-06 14:48 UTC | intraday-reversion | BUY      | GE     | O=383.97 entry=381.29 target=383.97 trail=$19.48
2026-08-06 14:30 UTC | intraday-reversion | BUY      | NVDA   | O=221.53 entry=219.87 target=221.53 trail=$8.4
2026-08-06 14:14 UTC | intraday-reversion | BUY      | AAPL   | O=314.34 entry=313.44 target=314.34 trail=$7.8
2026-08-06 13:31 UTC | live-signal      | LONG-B   | CRM    | DO: LONG-B CRM | conf=high exp=+2.77% hit=60% t=+6.2
2026-08-06 13:31 UTC | live-signal      | LONG-B   | ORCL   | DO: LONG-B ORCL | conf=high exp=+2.77% hit=60% t=+6.2
2026-08-05 15:53 UTC | intraday-reversion | BUY      | NVDA   | O=219.95 entry=219.06 target=219.95 trail=$4.88
2026-08-05 15:52 UTC | intraday-reversion | BUY      | CVX    | O=188.25 entry=186.78 target=188.25 trail=$4.56
2026-08-05 15:49 UTC | intraday-reversion | BUY      | GOOGL  | O=378.79 entry=376.79 target=378.79 trail=$7.68
2026-08-05 15:48 UTC | intraday-reversion | BUY      | XOM    | O=152.28 entry=151.33 target=152.28 trail=$3.4
2026-08-05 15:40 UTC | intraday-reversion | BUY      | CSCO   | O=121.92 entry=121.33 target=121.92 trail=$2.56
2026-08-05 15:35 UTC | intraday-reversion | BUY      | PM     | O=187.03 entry=186.03 target=187.03 trail=$3.88
2026-08-05 15:31 UTC | intraday-reversion | BUY      | AVGO   | O=422.86 entry=419.62 target=422.86 trail=$16.56
2026-08-05 15:30 UTC | llm-trader      | BUY      | NVDA   | conf=7 entry=124.8 target=129.6 init_stop=123.22 (min(atr=8.090×2.5=20.23, 0.33×upside=1.58))
2026-08-05 15:29 UTC | llm-trader      | BUY      | JPM    | conf=6 entry=198.45 target=203.75 init_stop=196.7 (min(atr=7.478×2.5=18.70, 0.33×upside=1.75))
2026-08-05 15:29 UTC | intraday-reversion | BUY      | HON    | O=248.63 entry=246.85 target=248.63 trail=$10.12
2026-08-05 14:12 UTC | intraday-reversion | BUY      | VZ     | O=46.0 entry=45.36 target=46.0 trail=$3.64
2026-08-05 13:31 UTC | live-signal      | LONG-B   | DIS    | DO: LONG-B DIS | conf=high exp=+3.15% hit=61% t=+7.2
2026-08-05 13:31 UTC | live-signal      | LONG-B   | AMD    | DO: LONG-B AMD | conf=high exp=+3.15% hit=61% t=+7.2
2026-08-05 13:31 UTC | live-signal      | LONG-B   | CSCO   | DO: LONG-B CSCO | conf=high exp=+3.15% hit=61% t=+7.2
2026-08-05 13:31 UTC | live-signal      | LONG-B   | LLY    | DO: LONG-B LLY | conf=high exp=+3.35% hit=59% t=+4.3
2026-08-05 13:31 UTC | live-signal      | LONG-B   | T      | DO: LONG-B T | conf=high exp=+2.77% hit=60% t=+6.2
2026-08-04 15:45 UTC | intraday-reversion | BUY      | MRK    | O=128.63 entry=127.63 target=128.63 trail=$4.6
2026-08-04 15:42 UTC | intraday-reversion | BUY      | CSCO   | O=120.97 entry=120.47 target=120.97 trail=$2.68
2026-08-04 15:32 UTC | intraday-reversion | BUY      | ABBV   | O=244.85 entry=243.9 target=244.85 trail=$4.92
2026-08-04 13:31 UTC | live-signal      | LONG-B   | CSCO   | DO: LONG-B CSCO | conf=high exp=+3.15% hit=61% t=+7.2
2026-08-04 13:31 UTC | live-signal      | LONG-B   | QCOM   | DO: LONG-B QCOM | conf=high exp=+3.15% hit=61% t=+7.2
2026-08-04 13:31 UTC | live-signal      | LONG-B   | AMD    | DO: LONG-B AMD | conf=high exp=+3.15% hit=61% t=+7.2
2026-08-04 13:31 UTC | live-signal      | LONG-B   | INTC   | DO: LONG-B INTC | conf=high exp=+3.15% hit=61% t=+7.2
2026-08-04 13:31 UTC | live-signal      | LONG-B   | NKE    | DO: LONG-B NKE | conf=high exp=+2.77% hit=60% t=+6.2
2026-08-04 13:31 UTC | live-signal      | LONG-B   | TXN    | DO: LONG-B TXN | conf=high exp=+3.15% hit=61% t=+7.2
2026-08-04 13:31 UTC | live-signal      | LONG-B   | CAT    | DO: LONG-B CAT | conf=medium exp=+3.35% hit=59% t=+4.3
2026-08-03 15:31 UTC | intraday-reversion | BUY      | MRK    | O=129.44 entry=127.25 target=129.44 trail=$8.12
2026-08-03 15:00 UTC | intraday-reversion | BUY      | V      | O=368.5 entry=366.03 target=368.5 trail=$13.88
2026-08-03 13:31 UTC | live-signal      | LONG-B   | AMD    | DO: LONG-B AMD | conf=high exp=+2.77% hit=60% t=+6.2
2026-08-03 13:31 UTC | live-signal      | LONG-B   | ADBE   | DO: LONG-B ADBE | conf=high exp=+3.15% hit=61% t=+7.2
2026-08-03 13:10 UTC | live-signal      | LONG-B   | MONDAYxBULL | DO: BUY SPY at open (favor a gap-down open — the ideal setup), SELL at close. Expected ~+0.22%. | conf=high exp=+0.22% hit=56% t=+8.7
2026-07-31 17:58 UTC | llm-trader      | BUY      | AMD    | conf=5 entry=172.3 target=184.0 init_stop=168.44 (min(atr=39.680×2.5=99.20, 0.33×upside=3.86))
2026-07-31 17:57 UTC | llm-trader      | BUY      | NVDA   | conf=6 entry=138.5 target=147.9 init_stop=135.4 (min(atr=7.576×2.5=18.94, 0.33×upside=3.10))
2026-07-31 15:51 UTC | llm-trader      | BUY      | NVDA   | conf=7 entry=128.9 target=134.2 init_stop=127.15 (min(atr=7.576×2.5=18.94, 0.33×upside=1.75))
2026-07-31 15:51 UTC | llm-trader      | BUY      | JPM    | conf=6 entry=198.45 target=203.75 init_stop=196.7 (min(atr=7.540×2.5=18.85, 0.33×upside=1.75))
2026-07-31 14:20 UTC | intraday-reversion | BUY      | XOM    | O=153.74 entry=152.39 target=153.74 trail=$6.52
2026-07-31 13:31 UTC | live-signal      | LONG-B   | CAT    | DO: LONG-B CAT | conf=high exp=+3.15% hit=61% t=+7.2
2026-07-31 13:31 UTC | live-signal      | LONG-B   | INTC   | DO: LONG-B INTC | conf=medium exp=+3.35% hit=59% t=+4.3
2026-07-31 13:31 UTC | live-signal      | LONG-B   | AMD    | DO: LONG-B AMD | conf=medium exp=+3.35% hit=59% t=+4.3
2026-07-31 13:31 UTC | live-signal      | LONG-B   | CMCSA  | DO: LONG-B CMCSA | conf=high exp=+2.77% hit=60% t=+6.2
2026-07-31 13:02 UTC | live-signal      | LONG-B   | FRIDAYxBULL | DO: BUY SPY at open, SELL at close. Expected ~+0.31%. | conf=high exp=+0.31% hit=59% t=+9.6
2026-07-31 13:02 UTC | live-signal      | LONG-B   | H12-MONTHEND-LIFT | DO: BUY SPY at open, SELL at close. Universal effect — works in any regime. | conf=high exp=+0.23% hit=55% t=+7.2
2026-07-30 13:32 UTC | live-signal      | LONG-B   | META   | DO: LONG-B META | conf=medium exp=+3.55% hit=59% t=+4.3
2026-07-30 13:32 UTC | live-signal      | LONG-B   | INTC   | DO: LONG-B INTC | conf=medium exp=+3.35% hit=59% t=+4.3
2026-07-30 13:32 UTC | live-signal      | LONG-B   | ORCL   | DO: LONG-B ORCL | conf=high exp=+3.15% hit=61% t=+7.2
2026-07-30 13:32 UTC | live-signal      | LONG-B   | AMD    | DO: LONG-B AMD | conf=medium exp=+3.35% hit=59% t=+4.3
2026-07-30 13:32 UTC | live-signal      | LONG-B   | CMCSA  | DO: LONG-B CMCSA | conf=high exp=+2.77% hit=60% t=+6.2
2026-07-30 13:32 UTC | live-signal      | LONG-B   | CRM    | DO: LONG-B CRM | conf=high exp=+2.77% hit=60% t=+6.2
2026-07-30 13:32 UTC | live-signal      | LONG-B   | ADBE   | DO: LONG-B ADBE | conf=high exp=+2.77% hit=60% t=+6.2
2026-07-30 13:32 UTC | live-signal      | LONG-B   | MSFT   | DO: LONG-B MSFT | conf=medium exp=+3.35% hit=59% t=+4.3
2026-07-30 13:32 UTC | live-signal      | LONG-B   | QCOM   | DO: LONG-B QCOM | conf=medium exp=+3.55% hit=59% t=+4.3
2026-07-30 13:32 UTC | live-signal      | LONG-B   | CAT    | DO: LONG-B CAT | conf=high exp=+3.15% hit=61% t=+7.2
2026-07-30 13:00 UTC | live-signal      | LONG-B   | T-1xBULL | DO: BUY SPY at open, SELL at close. Expected ~+0.18% (smaller than bear-regime version). | conf=medium exp=+0.18% hit=57% t=+3.1
2026-07-30 13:00 UTC | live-signal      | LONG-B   | H12-MONTHEND-LIFT | DO: BUY SPY at open, SELL at close. Universal effect — works in any regime. | conf=high exp=+0.23% hit=55% t=+7.2
2026-07-30 12:54 UTC | live-signal      | LONG-B   | T-1xBULL | DO: BUY SPY at open, SELL at close. Expected ~+0.18% (smaller than bear-regime version). | conf=medium exp=+0.18% hit=57% t=+3.1
2026-07-30 12:54 UTC | live-signal      | LONG-B   | H12-MONTHEND-LIFT | DO: BUY SPY at open, SELL at close. Universal effect — works in any regime. | conf=high exp=+0.23% hit=55% t=+7.2
2026-07-29 13:51 UTC | llm-trader      | BUY      | NVDA   | conf=7 entry=128.3 target=134.9 init_stop=126.12 (min(atr=7.254×2.5=18.13, 0.33×upside=2.18))
2026-07-29 13:51 UTC | llm-trader      | BUY      | JPM    | conf=6 entry=198.5 target=204.75 init_stop=196.44 (min(atr=7.082×2.5=17.70, 0.33×upside=2.06))
2026-07-29 13:31 UTC | live-signal      | LONG-B   | QCOM   | DO: LONG-B QCOM | conf=high exp=+2.77% hit=60% t=+6.2
2026-07-29 13:31 UTC | live-signal      | LONG-B   | UPS    | DO: LONG-B UPS | conf=high exp=+2.77% hit=60% t=+6.2
2026-07-28 13:31 UTC | live-signal      | LONG-B   | QCOM   | mean=+2.77% t=+6.2 hit=60% conf=high regime='Universal (mega-cap universe 2020-2024)'
2026-07-28 13:31 UTC | live-signal      | LONG-B   | CVX    | mean=+2.77% t=+6.2 hit=60% conf=high regime='Universal (mega-cap universe 2020-2024)'
2026-07-28 13:31 UTC | live-signal      | LONG-B   | INTC   | mean=+3.55% t=+4.3 hit=59% conf=medium regime='Universal (mega-cap universe 2020-2024)'
2026-07-28 01:43 UTC | calendar        | LONG-B   | MONDAY | mean=+0.08% t=+4.2 hit=53% conf=medium regime='Universe-wide'
2026-07-27 19:10 UTC | llm-trader      | BUY      | DIS    | conf=6 entry=96.59 stop=94.0 target=102.0
2026-07-27 19:10 UTC | llm-trader      | BUY      | TGT    | conf=7 entry=140.22 stop=138.5 target=146.0
2026-07-27 19:10 UTC | llm-trader      | BUY      | MCD    | conf=7 entry=270.54 stop=268.0 target=279.0
2026-07-27 17:04 UTC | llm-trader      | BUY      | DHR    | conf=6 entry=194.26 stop=187.0 target=205.32
2026-07-27 17:03 UTC | llm-trader      | BUY      | DASH   | conf=7 entry=184.5 stop=176.29 target=200.3
2026-07-27 17:03 UTC | llm-trader      | BUY      | ADSK   | conf=7 entry=224.59 stop=212.0 target=248.79
2026-07-27 14:55 UTC | llm-trader      | BUY      | VZ     | conf=5 entry=47.18 stop=46.32 target=50.9
2026-07-27 14:54 UTC | llm-trader      | BUY      | MSFT   | conf=6 entry=389.6 stop=385.2 target=417.0
2026-07-24 19:44 UTC | llm-trader      | BUY      | AMZN   | conf=7 entry=232.04 stop=225.0 target=268.0
2026-07-24 19:44 UTC | llm-trader      | BUY      | AVGO   | conf=6 entry=379.96 stop=368.0 target=425.0
2026-07-24 19:44 UTC | llm-trader      | BUY      | AMD    | conf=7 entry=521.23 stop=498.0 target=625.0
2026-07-24 18:42 UTC | llm-trader      | BUY      | CTSH   | conf=6 entry=45.16 stop=43.2 target=50.8
2026-07-24 18:42 UTC | llm-trader      | BUY      | ADBE   | conf=7 entry=225.39 stop=216.0 target=248.0
2026-07-24 18:42 UTC | llm-trader      | BUY      | ACN    | conf=7 entry=146.42 stop=140.75 target=158.0
2026-07-24 16:34 UTC | llm-trader      | BUY      | WDAY   | conf=7 entry=134.0 stop=129.5 target=146.0
2026-07-24 16:33 UTC | llm-trader      | BUY      | TMUS   | conf=6 entry=178.5 stop=174.0 target=192.0
2026-07-24 16:33 UTC | llm-trader      | BUY      | ABNB   | conf=6 entry=142.0 stop=139.5 target=147.5
2026-07-24 14:24 UTC | llm-trader      | BUY      | VZ     | conf=6 entry=45.0 stop=43.7 target=48.1
2026-07-24 14:24 UTC | llm-trader      | BUY      | AAPL   | conf=8 entry=328.0 stop=321.5 target=346.0
2026-07-23 15:49 UTC | intraday-reversion | BUY      | CMCSA  | O=23.29 entry=22.952 target=23.29 stop=22.9
2026-07-23 15:44 UTC | intraday-reversion | BUY      | CSCO   | O=113.14 entry=112.54 target=113.14 stop=112.0
2026-07-23 15:39 UTC | intraday-reversion | BUY      | UNP    | O=312.02 entry=307.36 target=312.02 stop=306.065
2026-07-23 15:39 UTC | intraday-reversion | BUY      | INTC   | O=102.25 entry=100.89 target=102.25 stop=100.0
2026-07-23 15:39 UTC | intraday-reversion | BUY      | CRM    | O=159.38 entry=156.585 target=159.38 stop=156.155
2026-07-23 15:38 UTC | intraday-reversion | BUY      | AMD    | O=551.72 entry=545.519 target=551.72 stop=544.565
2026-07-23 15:38 UTC | intraday-reversion | BUY      | ADBE   | O=215.81 entry=213.4 target=215.81 stop=211.565
2026-07-23 15:34 UTC | intraday-reversion | BUY      | BA     | O=209.11 entry=207.17 target=209.11 stop=205.9
2026-07-23 15:32 UTC | intraday-reversion | BUY      | ORCL   | O=122.16 entry=119.89 target=122.16 stop=118.35
2026-07-23 15:31 UTC | intraday-reversion | BUY      | NKE    | O=41.71 entry=41.229 target=41.71 stop=41.155
2026-07-23 15:31 UTC | intraday-reversion | BUY      | MSFT   | O=388.67 entry=384.627 target=388.67 stop=384.005
2026-07-23 15:27 UTC | intraday-reversion | BUY      | AVGO   | O=392.12 entry=388.04 target=392.12 stop=383.885
2026-07-23 15:25 UTC | intraday-reversion | BUY      | BLK    | O=1051.15 entry=1043.52 target=1051.15 stop=1035.73
2026-07-23 14:27 UTC | intraday-reversion | BUY      | META   | O=608.71 entry=604.51 target=608.71 stop=599.8
2026-07-23 14:25 UTC | llm-trader      | BUY      | META   | conf=5 entry=608.5 stop=592.3 target=647.1
2026-07-23 14:25 UTC | llm-trader      | BUY      | MSFT   | conf=6 entry=389.0 stop=375.6 target=412.0
2026-07-23 14:25 UTC | intraday-reversion | BUY      | WMT    | O=107.51 entry=106.83 target=107.51 stop=106.43
2026-07-23 14:10 UTC | intraday-reversion | BUY      | GOOGL  | O=321.13 entry=318.6 target=321.13 stop=316.09
2026-07-23 14:09 UTC | intraday-reversion | BUY      | NVDA   | O=209.46 entry=208.47 target=209.46 stop=207.345
2026-07-23 14:09 UTC | intraday-reversion | BUY      | AMZN   | O=236.37 entry=234.73 target=236.37 stop=233.4
2026-07-23 14:01 UTC | intraday-reversion | BUY      | UNH    | O=428.27 entry=425.8 target=428.27 stop=424.94
2026-07-22 19:22 UTC | llm-trader      | BUY      | MRVL   | conf=6 entry=213.08 stop=207.68 target=225.49
2026-07-22 19:21 UTC | llm-trader      | BUY      | AMD    | conf=7 entry=561.07 stop=548.29 target=593.17
2026-07-22 17:13 UTC | llm-trader      | BUY      | AMT    | conf=7 entry=166.035 stop=162.0 target=184.0
2026-07-22 17:13 UTC | llm-trader      | BUY      | ADI    | conf=6 entry=387.49 stop=375.0 target=416.0
2026-07-22 17:12 UTC | llm-trader      | BUY      | AMAT   | conf=7 entry=560.05 stop=542.0 target=593.0
2026-07-22 16:08 UTC | llm-trader      | BUY      | AVGO   | conf=6 entry=393.0 stop=375.0 target=462.0
2026-07-22 16:08 UTC | llm-trader      | BUY      | MRVL   | conf=7 entry=214.0 stop=200.58 target=273.69
2026-07-22 16:07 UTC | llm-trader      | BUY      | AMD    | conf=7 entry=548.0 stop=526.0 target=617.0
2026-07-21 19:55 UTC | llm-trader      | BUY      | TSLA   | conf=7 entry=377.4 stop=365.0 target=402.0
2026-07-21 19:55 UTC | llm-trader      | BUY      | AAPL   | conf=8 entry=327.71 stop=319.0 target=345.0
2026-07-20 02:07 UTC | setup           | INIT     | GO     | Ledger wired live. Congress×DPI z≥+2 and gov-contracts DoD $200M-$1B both running under pm2. Next event = first fresh signal from either strategy.
