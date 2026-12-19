# Backtest: David Paul's three rules

Generated 2026-12-19 from Yahoo Finance daily bars (range 10y). Round-trip cost 5 bps per trade. Entries at the signal close, exits per the rules below. Futures use Yahoo's continuous front-month series, which has roll gaps.

## Rules as tested

| Rule | Buy side | Sell side |
|---|---|---|
| 1. Trade that feels difficult | RSI(2) ≤ 15 | RSI(2) ≥ 85 |
| 2. Short-term trend against long-term trend | close > 200-day SMA and < 10-day SMA | close < 200-day SMA and > 10-day SMA |
| 3. Where the crowd's stops are | low traded below prior 10-day low within last 3 bars | high traded above prior 10-day high within last 3 bars |

Entry when all three agree. Exit on close back across the 10-day SMA, a stop 0.25 ATR beyond the swept extreme, or 15 bars.

## Summary

- 1489 trades across 13 instruments. Pooled win rate +32%, average trade +0.02% after costs.
- Long side: 1001 trades, win +34%, average +0.11%. Short side: 488 trades, win +26%, average -0.15%.
- Beat buy and hold on CAGR in 1/13, on Sharpe in 2/13, on max drawdown in 13/13.
- Default parameters rank 4 of 27 in the sensitivity grid by median Sharpe.

## Per instrument

| Symbol | Name | Years | Trades | Win | Avg | PF | CAGR | Max DD | Sharpe | Exposure | B&H CAGR | B&H DD | B&H Sharpe |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| ES=F | S&P 500 E-mini | 9.2 | 107 | +24% | -0.22% | 0.70 | -2.6% | -28.3% | -0.50 | +10% | +12.0% | -34.4% | 0.69 |
| NQ=F | Nasdaq 100 E-mini | 9.2 | 117 | +32% | +0.13% | 1.17 | +1.4% | -29.2% | 0.24 | +11% | +17.9% | -35.3% | 0.81 |
| YM=F | Dow E-mini | 9.2 | 110 | +26% | -0.19% | 0.72 | -2.4% | -28.3% | -0.50 | +10% | +8.9% | -37.3% | 0.55 |
| RTY=F | Russell 2000 E-mini | 8.7 | 108 | +22% | -0.29% | 0.69 | -3.7% | -32.6% | -0.58 | +11% | +6.3% | -42.6% | 0.37 |
| GC=F | Gold | 9.2 | 102 | +37% | +0.21% | 1.39 | +2.2% | -10.8% | 0.42 | +12% | +12.2% | -33.9% | 0.74 |
| CL=F | Crude oil | 9.2 | 112 | +33% | +0.15% | 1.10 | +0.6% | -37.5% | 0.11 | +12% | +5.4% | -149.2% | -0.20 |
| ZN=F | 10-year T-note | 9.2 | 92 | +37% | +0.02% | 1.10 | +0.2% | -4.8% | 0.12 | +10% | -1.8% | -25.7% | -0.29 |
| SPY | SPDR S&P 500 | 9.2 | 118 | +32% | +0.07% | 1.12 | +0.8% | -18.0% | 0.16 | +11% | +12.1% | -34.1% | 0.70 |
| QQQ | Invesco QQQ | 9.2 | 119 | +37% | +0.23% | 1.29 | +2.7% | -25.1% | 0.40 | +12% | +18.1% | -35.6% | 0.82 |
| AAPL | Apple | 9.2 | 111 | +31% | -0.16% | 0.86 | -2.0% | -36.6% | -0.11 | +12% | +26.7% | -38.7% | 0.94 |
| MSFT | Microsoft | 9.2 | 106 | +38% | +0.23% | 1.23 | +2.2% | -19.0% | 0.26 | +11% | +21.6% | -37.6% | 0.82 |
| NVDA | Nvidia | 9.2 | 114 | +34% | +0.29% | 1.17 | +2.2% | -38.7% | 0.21 | +12% | +45.3% | -66.4% | 0.99 |
| BTC-USD | Bitcoin | 9.5 | 173 | +30% | -0.11% | 0.93 | -3.6% | -39.7% | -0.09 | +13% | +35.9% | -83.4% | 0.66 |

## Parameter sensitivity (top 10 and default)

RSI threshold (buy ≤ x, sell ≥ 100−x), swing lookback for stop zones, short-term SMA length. Median across instruments.

| Rank | RSI | Swing | Short SMA | Trades | Median Sharpe | Median PF | Instruments with CAGR > 0 |
|--:|--:|--:|--:|--:|--:|--:|--:|
| 1 | 25 | 5 | 10 | 2749 | 0.23 | 1.13 | 8/13 |
| 2 | 25 | 5 | 5 | 2902 | 0.15 | 1.08 | 9/13 |
| 3 | 15 | 10 | 5 | 1530 | 0.14 | 1.11 | 7/13 |
| 4 (default) | 15 | 10 | 10 | 1489 | 0.12 | 1.10 | 8/13 |
| 5 | 15 | 5 | 10 | 2195 | 0.11 | 1.07 | 8/13 |
| 6 | 25 | 10 | 5 | 1864 | 0.10 | 1.07 | 8/13 |
| 7 | 15 | 20 | 5 | 824 | 0.09 | 1.12 | 7/13 |
| 8 | 15 | 5 | 20 | 1790 | 0.07 | 1.05 | 6/13 |
| 9 | 25 | 5 | 20 | 2134 | 0.06 | 1.03 | 6/13 |
| 10 | 25 | 20 | 5 | 1015 | 0.05 | 1.05 | 7/13 |

## Caveats

- Entering at the same close that completes the signal is slightly optimistic. Next-open entry would be the conservative version.
- Futures returns are on price only, with no margin or roll adjustment.
- CL=F buy-and-hold drawdown is below −100% because the continuous series traded at negative prices (crude oil, April 2020). Treat that row's B&H figures as broken.
- The thresholds are an interpretation of the rules in the source video, not the speaker's published parameters.
- Study tool only. Not investment advice.
