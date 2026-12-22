ATLAS TELEGRAM CONTROL SYSTEM

Authentication

* Only authorized Telegram user IDs can access the bot.
* Unauthorized users must be rejected.
* All administrative actions must be logged.
* Sensitive credentials must never be displayed.

Command Definitions

Command	Function
/start	Initialize bot interface
/status	Show system health
/balance	Show demo account balance
/positions	Show open positions
/trades	Show trading history
/profit	Show realized and unrealized PnL
/market	Show market overview
/news	Show important news
/analysis	Request coin analysis
/pause	Stop opening new positions
/resume	Resume trading after safety checks
/close	Request position closure with confirmation
/risk	Show risk configuration
/cost	Show AI API usage and estimated cost
/kill	Emergency stop for new orders

Safety Requirements

* Commands must require authorization.
* Destructive actions must require confirmation.
* /kill must prevent new order submissions.
* Open positions must remain protected.
* Stop-loss orders must not be cancelled during emergency shutdown.
* Every command must be recorded with timestamp and user ID.

Future Features

* Daily trading report
* Weekly performance report
* AI decision explanations
* Risk limit notifications
* API usage alerts
* Connection failure alerts