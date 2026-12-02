# Phase 08: Backtesting & Trading Engine Core Architecture

> Library-first backtesting & engine stack: VectorBT for blazing-fast screening, Backtrader/Backtesting.py & NautilusTrader for institutional execution.

**🧰 Core Libraries:** `vectorbt` · `backtrader` · `backtesting.py` · `nautilus_trader` · `numba` · `polars`

## 📚 Syllabus Topics Covered
- [ ] Event-Driven Trading Engine Architecture (DataFeed → Signal → Risk → Order → Execution)
- [ ] Vectorized vs Event-Driven Backtesting Trade-Offs (vectorbt vs nautilus_trader)
- [ ] Ultra-Fast Vectorized Hypothesis & Parameter Screening with vectorbt & numba
- [ ] Event-Driven Strategy & Order Simulation with backtrader & backtesting.py
- [ ] High-Performance Institutional Rust/Python Engine with nautilus_trader
- [ ] Tick-Level & Multi-Timeframe Bar Replay without Look-Ahead Bias in nautilus_trader
- [ ] Order Management System (OMS): Market, Limit, Stop, OCO & Partial Fill Simulation
- [ ] Realistic Broker Cost Modelling: Dynamic Spread & Commission in vectorbt / nautilus_trader
- [ ] Latency & Slippage Modelling (Critical for M1/M5 Scalping & News Spikes)
- [ ] Overnight Swap (Forex/Gold) & Perpetual Funding Rate (Crypto) Cost Simulation
- [ ] Intrabar Stop-Loss / Take-Profit Execution Priority Rules
- [ ] Multi-Asset & Multi-Strategy Unified Engine Simulation (Scalping + Intraday + Swing)

## 🚀 Capstone Project
- **Trading System Capstone:** Build a unified multi-style backtesting & simulation suite using vectorbt (fast screening) + nautilus_trader / backtrader (realistic tick, spread, slippage & swap simulation).
