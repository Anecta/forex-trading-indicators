# Forex Trading Indicators

Open-source-oriented TradingView indicator projects focused on forex market structure and trading tools.

> **Project status:** Initial public portfolio release. The included indicator should be independently tested before being relied upon in live trading.

## Included indicators

### SMC Weekly Bias Engine v2.0

A Pine Script v6 overlay indicator that creates a weekly directional-bias snapshot from completed monthly, weekly and daily structure readings.

**Main features**
- Locks the calculated weekly bias at the start of each broker-defined week.
- Uses monthly, weekly and daily swing-structure readings with configurable weights.
- Requires the weekly structure to agree with the final bullish or bearish bias.
- Displays previous month, week and day high/low reference levels.
- Separately displays the broker weekly open and Monday daily open.
- Provides historical week separators, labels and optional background tint.
- Includes a dashboard, alert options and Data Window values.

**Important limitations**
- This is an analysis tool, not an automated trading system.
- It does not place orders, manage positions, or generate entry signals.
- Its structure calculation is a swing-high/swing-low comparison; it is not a complete ICT/SMC liquidity model.
- A bullish, bearish or neutral reading is an analytical classification, not a prediction or guarantee.
- The script has not been independently verified across all brokers, symbols, timeframes and live-market conditions.
- Review higher-timeframe `request.security()` calls and test historical/live consistency before treating the indicator as non-repainting or publishing it on TradingView.

## Installation

1. Open TradingView and launch the Pine Editor.
2. Open `indicators/smc-weekly-bias-engine/SMC_Weekly_Bias_Engine_v2.pine`.
3. Copy the complete source into a new Pine Editor script.
4. Save it and add it to a chart.
5. The script supports Daily charts and lower. Its on-chart error message recommends 15-minute, 1-hour or 4-hour charts.

## Suggested testing checklist

- Compare the locked bias at broker-week boundaries across multiple forex brokers.
- Check the indicator on 15-minute, 1-hour and 4-hour charts.
- Compare historical values with values observed in real time.
- Verify Monday-open handling around broker week boundaries and holidays.
- Check alert timing and messages.
- Confirm that reference levels match the intended broker's candle definitions.

## Development and attribution

This project is maintained by the repository owner and was developed with AI assistance. The maintainer is responsible for reviewing changes, testing the code and documenting known limitations.

## License

No open-source license has been selected for this repository yet. Until a license is added, the source is publicly viewable on GitHub, but users should not assume they have permission to reuse, redistribute or create derivative works from it. Please contact the maintainer for permission.

## Disclaimer

For educational and analytical purposes only. This project is not investment advice, financial advice or a recommendation to buy or sell any financial instrument. Trading leveraged products such as forex involves substantial risk. Always independently verify calculations and use appropriate risk management.
