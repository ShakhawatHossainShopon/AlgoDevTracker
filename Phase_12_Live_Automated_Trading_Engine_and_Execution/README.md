# Phase 12: Live Automated Trading Engine & Production Execution

> 24/7 production execution powered by NautilusTrader, MetaTrader5, ccxt.pro, alpaca-py, Redis/SQLite state & Streamlit monitoring.

**🧰 Core Libraries:** `nautilus_trader` · `MetaTrader5` · `ccxt.pro` · `alpaca-py` · `asyncio` · `redis` · `sqlalchemy` · `loguru` · `streamlit` · `python-telegram-bot`

## 📚 Syllabus Topics Covered
- [ ] Production Broker & Exchange Adapters with nautilus_trader, MetaTrader5, ccxt.pro & alpaca-py
- [ ] Async Real-Time Tick/Bar Streaming & Live Multi-Timeframe Candle Builder with asyncio & websockets
- [ ] Live AI Feature Computation & Sub-Second onnxruntime / fastapi Inference Integration
- [ ] Order State Machine (Pending → Open → Partial → Filled / Rejected / Cancelled) in nautilus_trader
- [ ] Persistent Position, Order & Account State Reconciliation with redis & sqlalchemy / sqlite3
- [ ] Paper Trading & Live Forward-Testing Validation Protocol (MT5 Demo, Alpaca Paper, Crypto Testnet)
- [ ] Execution Quality Monitoring: Live Fill Latency, Reject Rate & Slippage Tracking with loguru
- [ ] Real-Time Pre-Trade Risk Guard (Max Lot, Spread Filter, Margin & Exposure Check)
- [ ] Automated Daily Drawdown Limit, Max Loss & Emergency Kill-Switch with python-telegram-bot Control
- [ ] Auto-Reconnect, Network Failover, Linux/Windows VPS Deployment (Docker / systemd) & Crash Recovery
- [ ] Live Strategy Versioning, Feature Flags & Zero-Downtime Rollback
- [ ] 24/7 Live Production Monitoring Dashboard with streamlit & plotly + Instant Alerts

## 🚀 Capstone Project
- **Trading System Capstone:** Launch an end-to-end 24/7 Full-AI Systematic Live Trading Engine powered by nautilus_trader, MetaTrader5, ccxt.pro, alpaca-py, onnxruntime, redis & streamlit.
