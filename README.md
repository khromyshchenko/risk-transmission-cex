# Risk Transmission Across Centralized Cryptocurrency Exchanges

## Abstract

This thesis studies risk transmission across Binance, OKX, and Bybit using high-frequency BTC/USDT perpetual futures trades.

- **Lead–lag:** The Hoffmann–Rosenbaum–Yoshida (HRY) method estimates which exchange leads by evaluating a Hayashi–Yoshida-based contrast over a grid of candidate time shifts.
- **Volatility shocks:** A multivariate Hawkes model estimates the direction of shock transmission across exchanges and how quickly it decays.
- **Research questions:** Does one exchange consistently lead? Do lead–lag relationships vary across market regimes? Does shock transmission depend on liquidity or whether the buyer or seller initiated the trade?

## Data

The main sample covers **304 trading days**, from January 1 through October 31, 2025, for BTC/USDT perpetual futures. Robustness checks use ETH/USDT and XRP/USDT perpetual futures and BTC/USDT spot trades.

Example rows from the trade dataset:

| `timestamp` | `tradeid` | `price` | `size` | `is_buyer_maker` | `exchange` |
|---:|:---|---:|---:|:---|:---|
| 17356896000510 | `5793017800` | 93548.8 | 0.036 | `false` | Binance |
| 17356896003830 | `1216800975` | 93579.1 | 0.3 | `true` | OKX |
| 17356896000974 | `e807b277-6d22-5f60-a520-…` | 93530.0 | 0.003 | `true` | Bybit |

### Data and estimation pipeline

![Trade CSVs from Binance, OKX, and Bybit are preprocessed in Python into exchange-specific Parquet files. Python and C++ estimation produces figures and LaTeX tables.](data-pipeline.png)

## Tools

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat&logo=cplusplus&logoColor=white)](https://isocpp.org/)
[![Polars](https://img.shields.io/badge/Polars-CD792C?style=flat&logo=polars&logoColor=white)](https://pola.rs/)
[![Parquet](https://img.shields.io/badge/Apache_Parquet-50ABF1?style=flat&logo=apacheparquet&logoColor=white)](https://parquet.apache.org/)
