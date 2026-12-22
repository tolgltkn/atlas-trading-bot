ATLAS TRADING BOT – MARKET SELECTION

1. Trading Universe

The bot will initially monitor approximately 30 USDT-denominated markets.

Fixed Watchlist

* BTC
* ETH
* SOL
* BNB
* XRP
* DOGE

Dynamic Watchlist

Select approximately 24 additional eligible markets based on:

* 24-hour quote volume
* Order book depth
* Bid-ask spread
* Market data quality
* Instrument availability

The dynamic universe should be refreshed periodically.

2. Initial Market Filters

Initial configurable demo parameters:

* Minimum 24-hour quote volume: 10 million USDT.
* Maximum bid-ask spread: 0.15%.
* Exclude newly listed markets during their first 7 days.
* Exclude markets with insufficient order book depth.
* Exclude markets with unreliable or incomplete data.
* Avoid trading during abnormal volatility.
* Avoid Futures entries when funding conditions are extreme.

These values must be validated through testing and must not be treated as guaranteed profitable thresholds.

3. Separate Market Types

Spot

* Use eligible USDT spot instruments.
* Buy and sell available assets.
* Do not generate short positions.

Futures

* Use eligible USDT perpetual swap instruments.
* Support LONG and SHORT.
* Start with 1x leverage.
* Use isolated margin initially.
* Check funding, margin and liquidation risk.

Spot and Futures instruments must be discovered and validated separately.

4. Multi-Timeframe Analysis

4H – Main Trend

* EMA 50 and EMA 200
* ADX
* Market structure
* Trend direction

1H – Confirmation

* RSI
* MACD
* Volume
* Momentum
* Trend consistency

15M – Entry

* Entry trigger
* ATR
* Stop-loss distance
* Take-profit calculation
* Volume confirmation

Use closed candles for confirmed signals. Do not rely on unfinished candles as confirmed indicators.

5. Opportunity Scoring

Each eligible market receives a score based on:

* Trend alignment
* Momentum
* Volume confirmation
* Volatility conditions
* Liquidity
* Spread
* News risk

Only sufficiently strong opportunities should be forwarded to the AI decision engine.

The scoring system must be deterministic, explainable and configurable.

6. AI Decision Rules

Claude receives shortlisted opportunities rather than every market update.

Possible decisions:

* LONG
* SHORT
* WAIT

The AI must return structured JSON and explain its reasoning.

No AI decision can bypass the independent risk engine.

7. Portfolio Constraints

* Maximum 3 open positions initially.
* Avoid excessive exposure to highly correlated assets.
* Do not open duplicate positions.
* Do not increase position size to recover losses.
* Reject opportunities when daily risk limits are reached.

8. Monitoring Frequency

* Market prices: WebSocket streaming.
* Market data validation: Continuous.
* Technical analysis: On closed candles.
* Dynamic universe refresh: Periodically, initially hourly.
* AI evaluation: Only when meaningful trading candidates appear.

9. Fail-Safe Conditions

Do not open new positions when:

* Market data is stale.
* Exchange connection is unstable.
* Spread exceeds the allowed threshold.
* Risk limits are reached.
* Stop-loss protection cannot be confirmed.
* Required instrument information is unavailable.