ATLAS TRADING BOT

Project Overview

ATLAS is an autonomous cryptocurrency trading system designed to operate on OKX Global.

Core Configuration

* Exchange: OKX Global
* Initial environment: Demo Trading
* Markets: Spot and Futures
* Trading style: Intraday
* Timeframes: 15M, 1H, 4H
* Initial leverage: 1x
* Programming language: Python
* AI decision engine: Claude API
* Notifications and control: Telegram
* Deployment: Linux VPS

System Modules

1. Market Data Engine
2. Technical Analysis Engine
3. News Monitoring Engine
4. AI Decision Engine
5. Risk Management Engine
6. Spot Execution Engine
7. Futures Execution Engine
8. Telegram Control System
9. Database and Logging
10. Backtesting and Simulation

Initial Risk Configuration

* Risk per trade: 0.25% of demo equity
* Daily loss limit: 1%
* Maximum open positions: 3
* Minimum risk/reward ratio: 1:2
* Initial leverage: 1x
* No martingale
* No loss-recovery position sizing

These are initial testing parameters and must be configurable.

Security Requirements

* Start with demo trading only.
* Never enable withdrawal permissions.
* Never expose API secrets in source code.
* Store secrets in environment variables.
* Separate demo and live configurations.
* Validate all AI decisions through an independent risk engine.
* Confirm stop-loss protection before considering a position protected.
* Log all orders, decisions and errors.

Development Strategy

Build each module separately, test it independently, and integrate modules only after successful tests.

No real-money trading until demo testing, security checks and failure simulations are completed.