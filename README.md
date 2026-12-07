# Loutias Trading Bot

An automated trading bot for Futures Trading, controlled and monitored through Telegram.

Powered by [louistation.xyz](https://louistation.xyz)

> **This repository only shows the project structure.** The source code is private; the `.py` files here contain no code.

## Features

- **Market regime detection** to decide whether to favour LONG, SHORT, or stand aside.
- **Automated scanning** of futures pairs against entry conditions.
- **Stop-loss and take-profit placed with each trade**, with the stop moved after partial profit is taken.
- **Risk management:** position size from a maximum loss per trade, per-pair leverage, a daily loss limit, and a pause after a losing streak.
- **Funding filter** that skips pairs with an excessively unfavourable funding rate.
- **Alerts and reconciliation:** detects manual closes and liquidations, and warns when the liquidation price could be reached before the stop.
- **AI assistant on Telegram:** ask for status, positions and PnL, or pause and resume the bot.

## Structure

```
Loutias-Trading-Bot/
├── loutias.py        # entry point and scan loop
├── core.py           # shared configuration and state
├── regime.py         # market regime detection
├── signal_long.py    # LONG signals
├── signal_short.py   # SHORT signals
├── orders.py         # order placement
├── monitor.py        # position monitoring
├── cancel.py         # leftover order cleanup
├── risk.py           # position size and leverage
└── mcp_tools.py      # Telegram AI assistant
```

## Deployment and security

- Each client runs on a dedicated server with their own risk settings.
- The bot is deployed and operated for the client, who never has to touch the source code.
- API keys are stored in a configuration file on the server, never in the source code.
- API keys should only have read and Futures trading permission, with **withdrawals disabled** and access restricted to the server's IP.

## Risk warning

Leveraged futures trading is very risky and you can lose all of your capital. A stop-loss is not guaranteed to fill at its price in a fast market. The bot promises no profit, and past results do not indicate future results. Nothing here is financial advice.
