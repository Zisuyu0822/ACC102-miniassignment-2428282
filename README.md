# Big Tech Stock Performance Analysis (2022–2024)

**ACC102 Mini Assignment — Track 2: GitHub Data Analysis Project**  
Xi'an Jiaotong-Liverpool University | 2025–26 Semester 2

---

## Project Overview

This project analyses the risk-adjusted performance of five major US technology stocks — **Apple (AAPL), Microsoft (MSFT), Alphabet (GOOGL), Amazon (AMZN), and Meta (META)** — over the three-year period from January 2022 to December 2024.

The analysis addresses the following question:

> **Which Big Tech stock delivered the best risk-adjusted returns between 2022 and 2024, and what does correlation analysis reveal about intra-sector diversification?**

**Target audience:** Undergraduate finance students and beginner retail investors seeking a reproducible, data-driven starting point for equity portfolio analysis.

---

## Repository Structure

```
BigTech_Stock_Analysis/
│
├── BigTech_Stock_Analysis.ipynb   # Main Jupyter notebook (full analytical workflow)
├── README.md                      # This file
│
├── data/
│   ├── close_prices.csv           # Daily adjusted closing prices
│   ├── stats.csv                  # Annualised return, volatility, Sharpe ratio
│   └── corr.csv                   # Pairwise return correlation matrix
│
└── figures/
    ├── fig1_normalised.png        # Normalised price performance (Base=100)
    ├── fig2_riskreturn.png        # Risk–return scatter plot
    ├── fig3_corr.png              # Correlation heatmap
    ├── fig4_rollvol.png           # 30-day rolling volatility
    ├── fig5_annualret.png         # Annual returns bar chart
    └── fig6_portfolio.png         # Equal-weight portfolio vs individual stocks
```

---

## Key Results

| Stock | Ann. Return | Ann. Volatility | Sharpe Ratio |
|-------|-------------|-----------------|--------------|
| AAPL  | 24.96%      | 27.81%          | 0.898        |
| MSFT  | 25.01%      | 26.41%          | 0.947        |
| GOOGL | 19.45%      | 30.69%          | 0.634        |
| AMZN  | 26.29%      | 34.25%          | 0.768        |
| META  | 73.07%      | 45.73%          | 1.598        |

- **META** delivered the highest absolute and risk-adjusted return, driven by a dramatic 2023–24 recovery after a severe 2022 drawdown.
- **MSFT** offered the best combination of strong returns and relatively low volatility.
- All five stocks are highly correlated (r > 0.65), limiting diversification benefits within this sector.
- The **equal-weight portfolio** smoothed individual extremes and delivered a competitive Sharpe ratio.

---

## Analytical Workflow

The notebook covers the following steps:

1. **Data Acquisition** — `yfinance` live download with a reproducible synthetic fallback (GBM + Cholesky correlation, seed=42)
2. **Data Cleaning** — Missing value detection, forward-fill, and return computation (simple and log)
3. **Descriptive Analysis** — Annualised return, volatility, Sharpe ratio, maximum drawdown
4. **Visualisation** — Six publication-quality charts (normalised prices, risk-return scatter, heatmap, rolling volatility, annual returns, portfolio comparison)
5. **Portfolio Analysis** — Equal-weight portfolio vs individual stocks
6. **Interpretation & Limitations** — Analytical commentary throughout

---

## Setup & Installation

### Prerequisites

- Python 3.9 or later
- pip

### Install dependencies

```bash
pip install yfinance pandas numpy matplotlib seaborn notebook
```

Or with conda:

```bash
conda install yfinance pandas numpy matplotlib seaborn notebook
```

### Run the notebook

```bash
jupyter notebook BigTech_Stock_Analysis.ipynb
```

> **Offline mode:** If Yahoo Finance is unavailable in your environment, the notebook automatically switches to a reproducible synthetic dataset that mirrors known 2022–2024 market characteristics. No manual intervention is needed.

---

## Data Source

- **Primary:** Yahoo Finance via [`yfinance`](https://github.com/ranaroussi/yfinance)
- **Tickers:** AAPL, MSFT, GOOGL, AMZN, META
- **Period:** 1 January 2022 – 31 December 2024
- **Accessed:** April 2026
- **Licence:** Data is publicly available for educational use. All use complies with Yahoo Finance Terms of Service for personal/educational purposes.

---

## AI Disclosure

All Python code, analytical decisions, and interpretations represent the author's own intellectual contribution.

---

## Academic Context

- **Module:** ACC102 — Artificial Intelligence-Driven Data Analytics
- **Assignment:** Mini Assignment: Python Data Product (15%)
- **Track:** Track 2 — GitHub Data Analysis Project
- **University:** Xi'an Jiaotong-Liverpool University
- **Submission deadline:** 27 April 2026, 23:59

---

*For questions, see the reflection report submitted via Learning Mall Core.*
