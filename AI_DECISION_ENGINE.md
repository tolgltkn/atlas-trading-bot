ATLAS TRADING BOT – AI DECISION ENGINE

1. Purpose

The AI Decision Engine evaluates shortlisted cryptocurrency trading opportunities.

The AI must never directly execute exchange orders.

2. Input Data

The AI receives structured data containing:

* Symbol and market type.
* 4H, 1H and 15M technical indicators.
* EMA 9, 21, 50 and 200.
* RSI, MACD and ADX.
* ATR and volatility.
* Volume and order book information.
* Funding rate and open interest.
* Relevant news and economic events.
* Current positions and portfolio exposure.

All input data must include timestamps and validation metadata.

3. Decision Options

* LONG
* SHORT
* WAIT

The AI must select WAIT when:

* Data is missing or stale.
* Timeframes conflict.
* Market conditions are unclear.
* Risk/reward is insufficient.
* News risk is excessive.
* The opportunity does not meet the strategy criteria.

4. Structured Output

Return strict JSON containing:

* symbol
* market
* decision
* confidence
* entry_price
* stop_loss
* take_profit
* risk_reward
* timeframe
* reason
* valid_until

Validate every response against a strict schema.

Reject malformed, incomplete or expired decisions.

5. Model Routing

* Haiku: News classification and lightweight tasks.
* Sonnet: Shortlisted trading opportunity evaluation.
* More capable models: Optional research and strategy review.

Do not call AI models for every market tick.

6. Cost Management

* Record input tokens.
* Record output tokens.
* Record cache read and write tokens.
* Calculate estimated API costs.
* Enforce configurable daily and monthly budgets.
* Alert the Telegram user when budget thresholds are reached.
* Reduce nonessential AI calls when approaching limits.

7. Execution Separation

The AI produces recommendations only.

The independent risk engine must:

* Validate every recommendation.
* Recalculate position size.
* Validate stop-loss and take-profit.
* Enforce portfolio limits.
* Reject unsafe decisions.

Only the execution engine can submit approved orders.

8. Reliability

* Use request timeouts.
* Handle rate limits.
* Handle API errors.
* Prevent duplicate decisions.
* Record all model responses.
* Never trade based on an invalid AI response.

9. Evaluation

Evaluate AI decisions using:

* Historical backtesting.
* Demo trading results.
* Win rate.
* Average risk/reward.
* Maximum drawdown.
* Profit factor.
* Trading costs.
* Performance by market condition.

Do not assume that AI confidence represents a statistically calibrated probability of success.