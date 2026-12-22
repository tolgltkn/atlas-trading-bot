ATLAS TRADING BOT – RISK MANAGEMENT

1. Initial Demo Risk Configuration

* Risk per trade: 0.25% of account equity.
* Daily loss limit: 1% of starting daily equity.
* Maximum open positions: 3.
* Minimum planned risk/reward ratio: 1:2.
* Initial leverage: 1x.
* Margin mode: Isolated.
* Martingale: Prohibited.
* Loss-recovery position sizing: Prohibited.

All parameters must be configurable.

2. Position Sizing

Calculate position size using:

Risk Amount = Account Equity × Risk Percentage

Position Notional = Risk Amount / Stop Loss Percentage

The calculation must also account for:

* Trading fees
* Estimated slippage
* Contract specifications
* Minimum order size
* Quantity step size
* Tick size

Never assume that leverage reduces the underlying price risk.

3. Pre-Trade Validation

Before every order:

* Validate market data freshness.
* Validate account equity and available balance.
* Check daily loss limits.
* Check maximum position count.
* Check existing positions and pending orders.
* Check asset correlation and portfolio exposure.
* Validate entry, stop-loss and take-profit.
* Validate minimum risk/reward ratio.
* Validate exchange instrument rules.
* Validate estimated fees and slippage.

Reject any trade that fails a mandatory check.

4. Daily Loss Protection

* Calculate daily realized and unrealized PnL.
* Include trading fees and funding costs.
* Stop opening new positions when the daily loss threshold is reached.
* Do not reset the daily limit by restarting the application.
* Persist daily risk state in the database.

5. Position Protection

* Require a valid protective stop-loss.
* Prefer exchange-side protective orders.
* Verify protective order acceptance.
* Reconcile local position state with exchange state.
* Never assume an order was successful without exchange confirmation.
* Handle partial fills and rejected orders.

6. Emergency Procedures

* Block new orders after critical failures.
* Preserve existing protective orders.
* Alert the authorized Telegram user.
* Record the event and reason.
* Require explicit recovery checks before resuming.

7. AI Separation

* AI cannot modify risk limits.
* AI cannot bypass trade validation.
* AI cannot directly submit exchange orders.
* Risk engine independently validates every proposed trade.
* Invalid or incomplete AI responses must be rejected.

8. Testing Requirements

Test:

* Daily loss limit enforcement.
* Position sizing accuracy.
* Fee and slippage calculations.
* Partial order fills.
* Exchange connection failure.
* Duplicate order prevention.
* Stop-loss rejection.
* Database restart and recovery.
* Simultaneous signals.
* Correlated portfolio exposure.

No live trading before all mandatory safety tests pass.