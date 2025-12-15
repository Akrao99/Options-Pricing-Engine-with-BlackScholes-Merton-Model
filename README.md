# Options Pricing Engine with Black-Scholes-Merton Model

A comprehensive Python-based options pricing framework implementing the Black-Scholes-Merton model with multiple valuation methods, Greeks calculation, delta-hedging simulation, and interactive visualizations.

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![NumPy](https://img.shields.io/badge/NumPy-1.21+-orange.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

## 🎯 Features

- **Multiple Pricing Methods**
  - Closed-form analytical solution (European options)
  - Monte Carlo simulation with 100,000 paths
  - Binomial tree model with 500 steps (American options)
  - Achieves <2% pricing error vs. market prices

- **Greeks Calculation Engine**
  - Delta (Δ): Price sensitivity to underlying asset
  - Gamma (Γ): Rate of change of Delta
  - Vega (ν): Sensitivity to volatility changes

- **Delta-Hedging Simulator**
  - 100-step rebalancing simulation
  - Transaction costs (0.5%) modeling
  - P&L convergence analysis
  - Dynamic hedging strategy validation

- **Real-Time Market Data Integration**
  - Live stock prices via yfinance API
  - Historical volatility calculation (252-day)
  - Dividend yield fetching
  - Options chain data retrieval

- **Implied Volatility Analysis**
  - Brent's root-finding algorithm
  - Convergence within 0.01-5.0 volatility range
  - Market IV vs. computed IV comparison
  - Volatility surface visualization

- **Interactive Visualizations** (Plotly)
  - Price sensitivity to volatility
  - Delta-hedging P&L over time
  - Implied volatility surface (calls & puts)

## 📊 Sample Results
```
Current Spot Price (AAPL): $278.28
1-Year Historical Volatility: 32.43%
Selected Call: Expiry 2026-01-23, Strike $280.0

Using Market IV (21.92%):
├─ Analytic Price (European): $7.70
├─ Monte Carlo Price: $7.72
├─ Binomial Price (American): $7.22
├─ Market Price: $7.22
└─ Pricing Error: -0.0% (Binomial)

Greeks:
├─ Delta: 0.5139
├─ Gamma: 0.0135
└─ Vega: 0.3625

Computed IV: 20.61% (vs Market IV: 21.92%)
```

