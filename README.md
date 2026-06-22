# github.com-saniketh31-backr

# Backr

A backtesting engine for trading strategies — run your strategy on historical market data and get visual P&L reports with key performance metrics.

## What it does

- Accepts custom buy/sell strategy logic (moving average crossover, RSI, etc.)
- Runs simulation on historical OHLCV data fetched via `yfinance`
- Outputs equity curve, trade log, and key metrics
- Supports comparison of multiple strategies in one run

## Tech Stack

| Layer | Tools |
|---|---|
| Data | `yfinance` |
| Strategy engine | Python |
| Metrics | `pandas`, `numpy` |
| Dashboard | Streamlit |
| Charts | `plotly` |

## Project Structure

```
backr/
├── app.py              # Streamlit dashboard entry point
├── engine.py           # Core backtesting loop
├── strategies/
│   ├── sma_cross.py    # Simple moving average crossover
│   └── rsi.py          # RSI-based strategy
├── metrics.py          # Sharpe ratio, max drawdown, win rate
├── data.py             # yfinance data fetcher
└── requirements.txt
```

## Setup

```bash
git clone https://github.com/saniketh31/backr
cd backr
pip install -r requirements.txt
streamlit run app.py
```

## How it works

1. Pick a ticker (e.g. `AAPL`, `NIFTY50.NS`) and date range in the UI
2. Select a strategy (or write your own in `strategies/`)
3. Engine simulates trades on historical data — no lookahead bias
4. Dashboard renders equity curve, drawdown plot, and trade-by-trade log

## Key metrics reported

| Metric | Description |
|---|---|
| Total return | % gain/loss over period |
| Sharpe ratio | Risk-adjusted return |
| Max drawdown | Worst peak-to-trough loss |
| Win rate | % of profitable trades |
| Avg trade duration | Mean holding period |

## Demo

> *(Add screenshot or screen recording here once built)*

## Future scope

- Portfolio-level backtesting (multiple tickers)
- Custom strategy builder via UI (no code)
- Paper trading mode with live data
