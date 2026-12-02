# Workspace Rules — Full-AI Systematic Trading System

## 1. Mandatory Library-First Policy (CRITICAL — NEVER VIOLATE)
- **Never reinvent the wheel from scratch.** For every task (indicators, SMC/liquidity, HMM, Kalman filters, backtesting, performance analytics, drift detection, order execution, logging, dashboards, alerts), **always use established, battle-tested Python libraries** instead of writing raw manual math/engine boilerplate from scratch.
- Every code solution, study guide, strategy, or project in this repository **must explicitly rely on standard libraries** from our core stack:
  - **Market Data & Execution:** `MetaTrader5`, `ccxt` / `ccxt.pro`, `alpaca-py`, `yfinance`
  - **Fast Data Processing:** `polars`, `pandas`, `numpy`, `numba`, `pytz` / `pandas_market_calendars`
  - **Technical & Liquidity Features:** `TA-Lib`, `pandas-ta`, `smartmoneyconcepts`
  - **Quant / Statistical Research:** `hmmlearn`, `pykalman` / `filterpy`, `statsmodels`, `arch`, `scipy`, `alphalens-reloaded`, `shap`
  - **AI / ML / DL / NLP / RL:** `pyqlib` (Microsoft Qlib), `scikit-learn`, `lightgbm`, `xgboost`, `catboost`, `torch` (PyTorch), `tensorflow`/`keras`, `transformers` (`ProsusAI/finbert`), `optuna`, `finrl`, `stable-baselines3`, `gymnasium`
  - **Backtesting & Trading Engine:** `vectorbt`, `backtrader`, `backtesting.py`, `nautilus_trader`
  - **Risk & Performance Analytics:** `quantstats`, `empyrical-reloaded`, `plotly`, `mplfinance`
  - **MLOps, Low-Latency Serving & Live Ops:** `onnx` / `onnxruntime`, `fastapi`, `uvicorn`, `websockets`, `mlflow`, `evidently`, `redis`, `sqlalchemy`, `docker`, `apscheduler`, `loguru`, `streamlit`, `python-telegram-bot`, `python-dotenv`
- If a user asks to implement any feature or strategy, **select and use the best existing library first** rather than hand-coding the underlying algorithm.

## 2. Trading Domain & Scope Rules
- **Active Systematic Algo Trading ONLY — NO Long-Term Investing.** Do not add buy-and-hold, fundamental balance-sheet investing, or long-term mutual-fund portfolio content.
- **Target Trading Styles (3 Dedicated Pillars):**
  1. **Swing** (`H4` / `D1`) — Phase 05 (Start Here)
  2. **Intraday** (`M15` / `H1`) — Phase 06
  3. **Scalping** (`M1` / `M5` / Tick) — Phase 07
- **Target Markets:** Forex, Indices (`US30`, `NAS100`, `SPX500`), Gold (`XAUUSD`), Crypto (`BTC/USDT`, `ETH/USDT`), and **Blue-Chip Stocks ONLY**.
- **Approach:** 100% **Full-AI Systematic** (combining Technicals & Liquidity with ML, Deep Learning, NLP & RL models).

## 3. User Environment & Learning Context
- The user learns general Data Science / AI fundamentals (`NumPy`, `Pandas`, `SQL`, `Scikit-learn`, `PyTorch`, `TensorFlow`, `NLP`) from a separate AI Development course — keep this repository strictly focused on **Quantitative & Algorithmic Trading**.
- The user runs Python experiments in **Google Colab** when practicing concepts.
- When teaching fundamentals, keep explanations simple, clear, and beginner-friendly in Bengali/English as requested.
