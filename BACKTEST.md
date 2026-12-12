# Backtest: David Paul's three rules

Generated 2026-12-12 from Yahoo Finance daily bars (range 10y). Round-trip cost 5 bps per trade. Entries at the signal close, exits per the rules below. Futures use Yahoo's continuous front-month series, which has roll gaps.

## Rules as tested

| Rule | Buy side | Sell side |
|---|---|---|
| 1. Trade that feels difficult | RSI(2) ≤ 15 | RSI(2) ≥ 85 |
| 2. Short-term trend against long-term trend | close > 200-day SMA and < 10-day SMA | close < 200-day SMA and > 10-day SMA |
| 3. Where the crowd's stops are | low traded below prior 10-day low within last 3 bars | high traded above prior 10-day high within last 3 bars |

Entry when all three agree. Exit on close back across the 10-day SMA, a stop 0.25 ATR beyond the swept extreme, or 15 bars.

## Summary

- 1488 trades across 13 instruments. Pooled win rate +32%, average trade +0.02% after costs.
- Long side: 1001 trades, win +34%, average +0.11%. Short side: 487 trades, win +26%, average -0.15%.
- Beat buy and hold on CAGR in 1/13, on Sharpe in 2/13, on max drawdown in 13/13.
- Default parameters rank 3 of 27 in the sensitivity grid by median Sharpe.

## Per instrument

| Symbol | Name | Years | Trades | Win | Avg | PF | CAGR | Max DD | Sharpe | Exposure | B&H CAGR | B&H DD | B&H Sharpe |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| ES=F | S&P 500 E-mini | 9.2 | 107 | +24% | -0.22% | 0.70 | -2.6% | -28.3% | -0.50 | +10% | +11.9% | -34.4% | 0.69 |
| NQ=F | Nasdaq 100 E-mini | 9.2 | 117 | +32% | +0.13% | 1.17 | +1.4% | -29.2% | 0.24 | +11% | +17.6% | -35.3% | 0.80 |
| YM=F | Dow E-mini | 9.2 | 110 | +26% | -0.19% | 0.72 | -2.4% | -28.3% | -0.50 | +10% | +8.9% | -37.3% | 0.56 |
| RTY=F | Russell 2000 E-mini | 8.6 | 108 | +22% | -0.29% | 0.69 | -3.8% | -32.6% | -0.58 | +11% | +6.3% | -42.6% | 0.37 |
| GC=F | Gold | 9.2 | 103 | +37% | +0.21% | 1.37 | +2.2% | -10.8% | 0.41 | +12% | +12.3% | -33.9% | 0.75 |
| CL=F | Crude oil | 9.2 | 112 | +33% | +0.15% | 1.10 | +0.6% | -37.5% | 0.11 | +12% | +4.4% | -149.2% | -0.21 |
| ZN=F | 10-year T-note | 9.2 | 91 | +37% | +0.02% | 1.11 | +0.2% | -4.8% | 0.14 | +10% | -1.7% | -25.7% | -0.29 |
| SPY | SPDR S&P 500 | 9.2 | 118 | +32% | +0.07% | 1.12 | +0.8% | -18.0% | 0.16 | +11% | +11.9% | -34.1% | 0.69 |
| QQQ | Invesco QQQ | 9.2 | 119 | +37% | +0.23% | 1.29 | +2.7% | -25.1% | 0.40 | +12% | +17.6% | -35.6% | 0.80 |
| AAPL | Apple | 9.2 | 110 | +31% | -0.15% | 0.87 | -2.3% | -36.6% | -0.13 | +12% | +26.6% | -38.7% | 0.94 |
| MSFT | Microsoft | 9.2 | 106 | +38% | +0.23% | 1.23 | +2.2% | -19.0% | 0.26 | +11% | +21.4% | -37.6% | 0.82 |
| NVDA | Nvidia | 9.2 | 114 | +34% | +0.29% | 1.17 | +2.2% | -38.7% | 0.21 | +12% | +44.2% | -66.4% | 0.97 |
| BTC-USD | Bitcoin | 9.5 | 173 | +30% | -0.11% | 0.93 | -3.6% | -39.7% | -0.09 | +13% | +36.3% | -83.4% | 0.66 |

## Parameter sensitivity (top 10 and default)

RSI threshold (buy ≤ x, sell ≥ 100−x), swing lookback for stop zones, short-term SMA length. Median across instruments.

| Rank | RSI | Swing | Short SMA | Trades | Median Sharpe | Median PF | Instruments with CAGR > 0 |
|--:|--:|--:|--:|--:|--:|--:|--:|
| 1 | 25 | 5 | 10 | 2747 | 0.21 | 1.12 | 8/13 |
| 2 | 25 | 5 | 5 | 2899 | 0.14 | 1.08 | 9/13 |
| 3 (default) | 15 | 10 | 10 | 1488 | 0.14 | 1.11 | 8/13 |
| 4 | 15 | 10 | 5 | 1528 | 0.11 | 1.09 | 7/13 |
| 5 | 15 | 5 | 10 | 2192 | 0.10 | 1.06 | 7/13 |
| 6 | 25 | 10 | 5 | 1863 | 0.10 | 1.07 | 8/13 |
| 7 | 15 | 20 | 5 | 823 | 0.09 | 1.12 | 7/13 |
| 8 | 15 | 5 | 20 | 1788 | 0.07 | 1.05 | 6/13 |
| 9 | 25 | 5 | 20 | 2133 | 0.06 | 1.03 | 6/13 |
| 10 | 25 | 10 | 10 | 1771 | 0.06 | 1.04 | 7/13 |

## Caveats

- Entering at the same close that completes the signal is slightly optimistic. Next-open entry would be the conservative version.
- Futures returns are on price only, with no margin or roll adjustment.
- CL=F buy-and-hold drawdown is below −100% because the continuous series traded at negative prices (crude oil, April 2020). Treat that row's B&H figures as broken.
- The thresholds are an interpretation of the rules in the source video, not the speaker's published parameters.
- Study tool only. Not investment advice.
