# SMTDR7181

A TradingView indicator for swing traders on the **4H** chart. It has two parts:

- **ZigZag:** a line connecting swing highs and swing lows, so you can see market structure at a glance.
- **SMT divergence:** compares your chart with a correlated market and marks when they disagree at a swing.
  - **Bearish SMT (red):** one market makes a higher high and the other doesn't. This can be a sign of weakness.
  - **Bullish SMT (green):** one market makes a lower low and the other doesn't. This can be a sign of strength.

## How to use

1. In TradingView, open the **Pine Editor**.
2. Paste in the contents of `smt_zigzag_4h.pine` and click **Add to chart**.
3. Set the chart to **4H**.
4. In the indicator settings, set **Comparison symbol** to a correlated market:

| Chart | Comparison | Moves opposite? |
|---|---|---|
| EURUSD | GBPUSD | No |
| ES (S&P 500) | NQ (Nasdaq) | No |
| BTCUSD | ETHUSD | No |
| EURUSD | DXY | **Yes**, so tick "Comparison moves opposite" |

**Swing strength** sets how big a swing has to be before it counts. Raise it for fewer, bigger swings.

Alerts are available for both bullish and bearish SMT.

> Swings are confirmed only after *swing strength* bars have closed on each side, so marks appear a few candles after the swing. This is normal and stops the indicator from repainting.

_For educational purposes only. Not financial advice._
