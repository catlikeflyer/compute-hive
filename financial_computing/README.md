# Financial Computing

This roadmap is designed for someone with a background in **software engineering + data** who wants to transition into **financial computing**.  
It’s project-based to build both **theory + coding portfolio**.

---

## 📅 Roadmap Overview

### Phase 1: Foundations (Weeks 1–4)

- Finance basics: time value of money, CAPM, bonds, options
- Math: probability, random walks, covariance, linear algebra
- Coding: `pandas`, `numpy`, `matplotlib`, `statsmodels`

**Mini Projects:**

- Stock analysis dashboard
- Random stock price simulator
- Efficient frontier calculator
- Bond pricing tool

**Resources:**

- 📘 Book: _Quantitative Finance For Dummies_ (intro)
- 📘 Book: _Paul Wilmott Introduces Quantitative Finance_ (ch. 1–4)
- 📘 Book: _Corporate Finance_ (Berk & DeMarzo, intro chapters)
- 📺 Course: [Coursera – Financial Markets by Yale](https://www.coursera.org/learn/financial-markets-global)
- 🛠️ Libraries: `pandas`, `numpy`, `yfinance`
- 📊 Dataset/API: [Yahoo Finance API](https://pypi.org/project/yfinance/)

---

### Phase 2: Derivatives & Risk (Weeks 5–12)

- Options pricing (Black-Scholes, Greeks, Binomial Tree)
- Monte Carlo simulations
- Risk management (VaR, Expected Shortfall)

**Mini Projects:**

- Black-Scholes pricer + Greeks visualizer
- Binomial option pricer
- Monte Carlo engine for exotic options
- VaR calculator for a stock portfolio

**Resources:**

- 📘 Book: _Options, Futures, and Other Derivatives_ — John Hull
- 📘 Book: _Paul Wilmott Introduces Quantitative Finance_ (derivatives chapters)
- 📺 Course: [Coursera – Financial Engineering & Risk Management Part I](https://www.coursera.org/learn/financial-engineering-1)
- 🛠️ Libraries: `scipy`, `QuantLib` (for pricing models)
- 📊 Dataset/API: [Quandl](https://data.nasdaq.com/) (historical options data)

---

### Phase 3: Advanced Applications (Weeks 13–20)

- Market microstructure, order books
- Factor models (Fama-French, PCA)
- Portfolio optimization (`cvxpy`)
- Algorithmic trading strategies + backtesting

**Mini Projects:**

- Backtest a momentum strategy
- PCA factor model on stock returns
- Markowitz optimizer with constraints
- Compare momentum vs mean reversion strategies

**Resources:**

- 📘 Book: _Machine Learning for Asset Managers_ — Marcos López de Prado
- 📘 Book: _Active Portfolio Management_ — Grinold & Kahn
- 📺 Course: [QuantInsti’s free trading resources](https://quantra.quantinsti.com/)
- 🛠️ Libraries: `cvxpy`, `backtrader`, `zipline`
- 📊 Dataset/API: [Alpha Vantage](https://www.alphavantage.co/) (free stock/FX data)

---

### Phase 4: Capstone Projects (Weeks 21–24)

- **Capstone A: Risk Dashboard**
  - Input: portfolio
  - Output: VaR, Expected Shortfall, stress tests
- **Capstone B: Mini Trading System**
  - Fetch live/streamed data
  - Run trading strategy (momentum, mean reversion)
  - Backtest performance (Sharpe ratio, drawdowns)

**Resources:**

- 📘 Book: _Advances in Financial Machine Learning_ — Marcos López de Prado
- 📺 Course: Udemy – _Python for Financial Analysis_
- 🛠️ Libraries: `dash` (dashboard), `alpaca-trade-api` (live trading)
- 📊 Dataset/API: [Alpaca](https://alpaca.markets/) (free paper trading)

---

## 🛠️ Tech Stack

- **Languages:** Python (core), C++ (optional for HFT)
- **Core Libraries:** pandas, NumPy, matplotlib, statsmodels
- **Finance-Specific:** QuantLib, Backtrader, Zipline
- **Optimization:** scipy.optimize, cvxpy
- **Data APIs:** Yahoo Finance, Quandl, Alpha Vantage, Alpaca

---

## ✅ Outcomes

By the end of this roadmap, I will have:

- A portfolio of quant finance projects (pricing, risk, optimization, trading)
- A strong foundation in **finance + math + computing**
- GitHub repo as a showcase for employers/grad school/fintech ventures
