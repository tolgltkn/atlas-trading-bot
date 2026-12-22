ATLAS TRADING BOT – SYSTEM ARCHITECTURE

1. Market Data Engine

Responsibilities:

* Connect to OKX REST API and WebSocket.
* Collect live market prices.
* Collect OHLCV candle data.
* Monitor volume and order book.
* Monitor funding rates and open interest.
* Process 15M, 1H and 4H timeframes.

2. Technical Analysis Engine

Indicators:

* EMA 9, 21, 50, 200
* RSI
* MACD
* Bollinger Bands
* ATR
* VWAP
* ADX
* OBV

The engine calculates indicators locally without unnecessary AI API calls.

3. News Monitoring Engine

Responsibilities:

* Collect cryptocurrency news.
* Monitor important economic events.
* Detect duplicate news.
* Classify news by importance.
* Identify potentially market-moving events.

4. AI Decision Engine

Responsibilities:

* Evaluate trading opportunities.
* Analyze technical and news data.
* Produce structured JSON decisions.
* Return LONG, SHORT or WAIT.
* Define entry, stop-loss and take-profit levels.
* Explain the reasoning behind decisions.

AI decisions must never bypass the independent risk engine.

5. Risk Management Engine

Responsibilities:

* Calculate position size.
* Validate stop-loss and take-profit.
* Enforce daily loss limits.
* Enforce maximum open positions.
* Reject invalid or excessive-risk trades.
* Prevent duplicate orders.
* Stop new trading when safety limits are reached.

6. Spot Execution Engine

Responsibilities:

* Execute spot buy and sell orders.
* Check available balance.
* Verify order status.
* Record transactions.

7. Futures Execution Engine

Responsibilities:

* Execute long and short demo positions.
* Manage isolated margin initially.
* Use 1x leverage initially.
* Set exchange-side protective orders.
* Monitor funding and liquidation risk.

8. Telegram Control Engine

Commands:

* /start
* /status
* /balance
* /positions
* /trades
* /profit
* /market
* /news
* /analysis
* /pause
* /resume
* /close
* /risk
* /cost
* /kill

Only authorized Telegram user IDs may control the bot.

9. Database Engine

Store:

* Market data
* AI decisions
* Trade records
* Order history
* Risk events
* API usage
* System errors
* Performance statistics

10. Infrastructure

* Python
* PostgreSQL
* Redis
* Docker
* Linux VPS
* Secure environment variables
* Automated health monitoring

11. Safety Principles

* Demo environment first.
* No withdrawal permissions.
* Never expose credentials.
* Independent risk validation.
* Exchange-side stop-loss protection.
* Complete activity logging.
* Automatic recovery after connection failures.