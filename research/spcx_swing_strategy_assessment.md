# SPCX single-stock swing strategy assessment

Status: research candidate only. No OpenStock strategy, policy gate, schedule, or account order was changed.

## Finding

The account history shows a discretionary low-to-high process with short holding periods, but the fixed mechanical rule tested here did not make money after modeled trading friction. There is not enough public trading history to claim a reliable strategy yet: SPCX began trading in its IPO in June 2026, and this archive has 117 complete regular sessions from June 15 through November 30, 2026. The SEC filing confirms the June IPO. [SEC filing](https://www.sec.gov/Archives/edgar/data/1181412/000162828026066880/spcx-20260930.htm)

## Account behavior

The 88 fills since August 1 comprise 60 buys and 28 sells. Including two July 31 buys, 90 fills reconcile exactly to the current 581-share position. FIFO realized net profit across those fills is about €23,685.27 after €1 execution fees allocated to both buys and sells. Marking the remaining shares at the November 30 TIB close of €125.26 gives about -€3,024.48 unrealized P&L and about +€20,660.79 combined realized plus unrealized P&L. This excludes tax, interest, deposits, and any cash not represented by the order archive.

Across shares sold, the weighted median holding period was one trading session. About 37.0% of sold shares exited the same session, 30.9% the next session, 17.1% after two or three sessions, 9.9% after four to seven sessions, and 5.1% after more than seven. The more-than-seven-session group was slightly negative (about -€105). Using completed TIB hourly bars available before each fill, buy fills were at a median 25.5th percentile of that session's running range and sells at a median 78.5th percentile. This supports the intraday-pullback / rebound description better than a rule that buys only multiweek lows.

## Fixed candidate tested

- One instrument: SPCX; long only; at most one open position and no averaging down.
- Data: Alpaca SIP 5-minute bars, June 15–November 30, 2026. The simulator aggregates only regular-hours bars and uses the previous completed daily bars for trend and ATR.
- Entry: require previous close above its 50-session simple moving average and 20-session average above the 50-session average. After the first 60 minutes, when the current close is in the lower 30% of the session's range and above the preceding 5-minute high, enter at the next bar's open.
- Exit: initial stop 1.25 times prior 14-session ATR; target 2 times ATR; after a 1-ATR favorable move, trail 1.5 ATR below the highest observed price; also exit on a completed bar in the session's upper quartile after at least 0.5 ATR of profit; close at seven sessions.
- Sizing: risk 0.5% of starting/current equity at the initial ATR stop, capped at 35% of equity notional. Start equity $100,000.
- Costs: 25 basis points of adverse execution on entry and exit. The fill model uses next-bar opens for signals and conservative stop-first handling when a 5-minute bar touches both stop and target. Alpaca describes its historical bars as aggregates and notes that corrections/cancel events are not applied, so this remains an approximation of executable fills. [Alpaca bars documentation](https://docs.alpaca.markets/us/reference/stockv3bars)

## Results

| Variant | Closed trades | Winners | Net P&L | Max marked drawdown |
|---|---:|---:|---:|---:|
| Trend filter enabled | 9 | 4 (44.4%) | -$1,036.17 (-1.04%) | 1.86% |
| Trend filter removed | 18 | 8 (44.4%) | -$1,619.13 (-1.62%) | 2.88% |

The trend filter reduced exposure but did not create positive expectancy. Several stop exits lost more than the planned 0.5% account risk because SPCX gapped through the stop; sizing cannot guarantee the stop price. These variants are rejected as deployable strategies. The test is too small for tuning thresholds responsibly; repeated selection on a short history risks backtest overfitting. [Bailey et al., Probability of Backtest Overfitting](https://www.davidhbailey.com/dhbpapers/backtest-prob.pdf)

## Candidate design to carry forward

Keep the intent as a **confirmed pullback/rebound swing system** rather than trying to forecast a precise low:

1. Use a daily regime gate to avoid persistent downtrends, but retain a no-trade state when trend and volatility disagree.
2. Require an intraday pullback to a session-relative low, then a completed-bar reversal confirmation; never enter just because price is falling or add to a losing position.
3. Size from volatility and stop distance, with a strict notional cap. Treat overnight gaps as losses beyond the stop estimate.
4. Exit into strength using a volatility-scaled target / trailing rule and a hard seven-session time stop.
5. Run signals in 5-minute shadow mode and record the quote, signal, intended limit, fill, slippage, and exit reason. The current Smart runner is daily and checks around 15:50 ET; it cannot reproduce intraday entries and exits without a separate 5-minute evaluator and persistent position/order management.

## Evidence gate before replacing Smart

Do not replace the current Smart strategy from this test. First, capture quote-aware shadow results across at least six months and several market regimes, with no threshold tuning during the holdout. Re-run using actual bid/ask or paper fills, stress costs and opening gaps, and compare against both cash and the current Smart signal on the same dates. Require positive net expectancy after costs, acceptable drawdown, and stability across rolling holdouts before enabling even a paper implementation. A short positive backtest alone would not establish reliability.
