# Loutias Trading Bot

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)
![Exchange](https://img.shields.io/badge/Binance-USD--M%20Futures-F3BA2F?style=flat-square&logo=binance&logoColor=black)
![Interface](https://img.shields.io/badge/Telegram-AI%20Controlled-26A5E4?style=flat-square&logo=telegram&logoColor=white)
![Source](https://img.shields.io/badge/Source-Private%20Core-181717?style=flat-square)

An automated algorithmic trading system for **Futures Trading**, engineered for strict downside protection and controlled via an AI-powered Telegram interface.

🌐 **Powered By:** [louistation.xyz](https://louistation.xyz)

> **Architecture Showcase Only:** The core strategy and execution logic are proprietary. The `.py` files in this repository expose the modular structure without source code.

---

## Core Capabilities

- **Adaptive Regime Filtering:** Evaluates broader market structure (`Strong Bear`, `Bear`, `Neutral`, `Bull`, `Recovery`) before permitting directional setups.
- **Automated Execution & Scaling:** Scans trading pairs continuously, places hard `SL` and multi-tier `TP` orders upon entry, and trails stop-loss to breakeven after partial profit taking.
- **Pre-Trade Liquidation Guard:** Fetches live `Maintenance Margin Rate` brackets to block high-leverage entries where the liquidation price sits closer than the stop-loss.
- **Multi-Tier Circuit Breakers:** Enforces per-pair cooldowns, global losing-streak lockouts, and a dynamic daily drawdown cap.
- **Funding Rate Filter:** Automatically skips pairs with unfavourable funding costs prior to execution.
- **Telegram AI Assistant:** Natural-language interface to inspect live positions, check PnL, review risk state, or pause/resume execution on the fly.

---

## System Architecture

| Module | Layer | Responsibility |
| :--- | :--- | :--- |
| `loutias.py` | Orchestrator | Main event loop, market scanning, and lifecycle management |
| `core.py` | State & Config | Shared runtime state, parameters, and persistence |
| `regime.py` | Intelligence | Macro trend classification and directional bias filtering |
| `signal_long.py` / `signal_short.py` | Strategy | Entry condition evaluation and setup scoring |
| `risk.py` | Risk Engine | Position sizing, MMR liquidation checks, and circuit breakers |
| `orders.py` / `cancel.py` | Execution | Order routing, TP/SL placement, and orphaned order cleanup |
| `monitor.py` | Reconciliation | Real-time position tracking, manual exit, and anomaly detection |
| `mcp_tools.py` | Control Plane | Telegram bot commands and AI assistant integration |

---

## Telegram Control & Alerts

- **Execution Alerts:** Instant notifications on entry, partial TP fills, breakeven shifts, and stop-outs.
- **Risk Rejections:** Transparent logs whenever a trade is blocked by funding filters, MMR checks, or lockout rules.
- **Interactive Queries:** Ask *"status"*, *"open positions"*, or *"pause trading"* directly in Telegram.

---

## Deployment & Security

- **Isolated Infrastructure:** Each client instance runs on a dedicated server with custom risk parameters.
- **Zero-Touch Operation:** Fully deployed and maintained for the client without exposing source code.
- **Strict API Hygiene:** Keys reside strictly in server-side environment configs — never in code — with **withdrawals disabled** and **IP whitelisting** enforced.

---

## Risk Disclaimer

Leveraged futures trading carries a high level of risk and may result in the loss of all invested capital. Stop-loss orders do not guarantee execution at the exact trigger price during extreme volatility. Past performance does not guarantee future results. Nothing in this repository constitutes financial advice.
