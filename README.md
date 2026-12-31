# Range Filter [DW] — TradingView Pine Script

A customizable **range filter indicator** for TradingView, written in Pine Script (v4). It plots a stepped filter line that only moves when price moves beyond a chosen range size, with optional high/low bands, trend-based coloring, and bar coloring. It is a visualization and trend-analysis aid — not a trading system and not financial advice.

![Range Filter on a TradingView chart](tradingview.jpg)

## What it does

- Plots a range filter line on the price chart (`overlay=true`) that stays flat while price moves inside the range and steps up or down when price breaks out of it.
- Colors the filter green when it is rising and pink/red when it is falling, and can color price bars to match the filter direction.
- Shades the area between the filter and its high/low bands (filter ± range).
- Exposes a hidden trend output (`External Output - Trend Signal`, +1 / -1) that other scripts can reference.

## How it works

The range size can be measured in several ways, selected with the **Range Scale** input:

| Scale | Range size is based on |
| --- | --- |
| Points | Range Size × `syminfo.pointvalue` |
| Pips | Range Size × 0.0001 |
| Ticks | Range Size × `syminfo.mintick` |
| % of Price | Range Size percent of the close |
| ATR | Range Size × ATR (EMA of true range over the Range Period) |
| Average Change | Range Size × EMA of the absolute bar-to-bar change |
| Standard Deviation | Range Size × standard deviation over the Range Period |
| Absolute | Range Size as-is, in price units |

Two filter behaviors are available:

- **Type 1** — the filter follows price at a fixed distance: it moves to `high - range` when price rises above it, or `low + range` when price falls below it.
- **Type 2** — the filter moves in discrete steps of one full range at a time.

The range itself can be smoothed with an EMA, and the filter's changes can optionally be averaged over the last N changes, which produces a smoother (but slower) line.

## Inputs

| Input | Default | Meaning |
| --- | --- | --- |
| Filter Type | `Type 1` | `Type 1` (trailing) or `Type 2` (stepped) |
| Movement Source | `Close` | Use `Close` or `Wicks` (high/low) for movement |
| Range Size | `2.618` | Multiplier / size of the range |
| Range Scale | `Average Change` | How the range size is measured (see table above) |
| Range Period | `14` | Period for ATR, Average Change, and Standard Deviation |
| Smooth Range | `true` | Smooth the range with an EMA |
| Smoothing Period | `27` | EMA period for range smoothing |
| Average Filter Changes | `false` | Average the filter over its last changes |
| Number Of Changes To Average | `2` | How many filter changes to average |

## How to use

1. Open [TradingView](https://www.tradingview.com/) and open a chart.
2. Open the **Pine Editor** panel at the bottom of the chart.
3. Copy the contents of [`Range_Filter.pine`](Range_Filter.pine) from this repository and paste them into the Pine Editor, replacing any existing text.
4. Click **Add to chart**.
5. Adjust the inputs (gear icon on the indicator) to suit the symbol and timeframe you are looking at. Settings that look reasonable on one market or timeframe may be meaningless on another, so check the range scale and size against the instrument's typical movement.

The script is written in Pine Script v4 (`//@version=4`), so TradingView may show migration suggestions for newer Pine versions.

## Limitations

- The filter is **lagging by design**: it only moves after price has already moved by the chosen range, so it confirms movement rather than predicting it.
- In sideways, choppy markets the filter can flip direction repeatedly (whipsaw). A larger range reduces flips but adds more lag; there is no setting that removes this trade-off.
- The script defines **no alert conditions** and places no orders; it only draws on the chart.
- If the calculated range is zero or not yet available (for example on the first bars, or with a scale that produces 0 on a flat market), the Type 2 filter holds its previous value instead of dividing by the range.
- Results depend heavily on the chosen scale, size, symbol, and timeframe. Nothing here has been backtested as a strategy, and past chart behavior does not predict future results.

## Risk disclaimer

This is an educational, open-source charting tool. It is not financial advice, not a signal service, and it does not guarantee any results. Trading involves substantial risk of loss, including losing money you put in. Do your own research, test any idea carefully (for example on a demo account) before risking real funds, and never trade money you cannot afford to lose.

## Contributing

Bug reports, Pine version updates, and documentation improvements are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT — see [LICENSE](LICENSE).

---

If this indicator helped you study range filters, a ⭐ on the repository is appreciated — it helps other Pine Script learners find it.
