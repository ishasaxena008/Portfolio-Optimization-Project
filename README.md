# Portfolio Optimization & Robo-Advisor

A Python-based robo-advisor that screens a set of North American equities, converts USD holdings to CAD, and constructs two rule-based portfolios under real-world budget, fee, stock-weight (≤15%), and sector-weight (≤40%) constraints.

## Strategies
- **Client A — Growth ($1,000,000 CAD):** Uses a **Growth at a Reasonable Price (GARP)** scoring model combining 1-year and 6-month momentum, 50-day trend, profitability (`ROE`), valuation (`P/E`, `P/B`), and volatility to select 12 stocks.
- **Client B — Low Risk ($750,000 CAD):** Uses **Modern Portfolio Theory (MPT)** via `PyPortfolioOpt` to minimize portfolio volatility, applying **Ledoit-Wolf covariance shrinkage** (`risk_models.CovarianceShrinkage`) and **L2 regularization** (`gamma`) across 16 stocks.

## Key Features
- **Automated Eligibility Screening:** Filters tickers via `yfinance` for equity type, US/Canadian exchanges, CAD/USD currencies, price recency, and minimum average daily volume (≥5,000 shares).
- **FX & Transaction Fees:** Converts USD prices and fees to CAD using `CAD=X`, iteratively solving for fractional share allocations so total purchases plus fees stay strictly under budget.
- **Equal-Weight Backtesting & Benchmarks:** Compares both portfolios against equal-weight (`1/n`) versions of the same holdings, the **S&P 500 (CAD)**, and the **S&P/TSX Composite**.
- **Programmatic Validation:** Automated checks verify ticker eligibility, stock count (10–20), weight caps (≤15% stock / ≤40% sector), weight normalization, fee rules, and budget reconciliation before exporting CSVs.

## Results

### Client A — Growth ($1,000,000 CAD)
<img width="722" height="385" alt="Screenshot 2026-12-28 at 2 58 25 PM" src="https://github.com/user-attachments/assets/d1e4159a-532e-46ff-8737-33376b742178" />

- **1-year return (growth weights vs. equal weights):** **`+4.02` percentage points**
- **2-year return (growth weights vs. equal weights):** **`+6.07` percentage points**

### Client B — Low Risk ($750,000 CAD)
<img width="733" height="375" alt="Screenshot 2026-12-28 at 2 58 42 PM" src="https://github.com/user-attachments/assets/48c3a827-c6d4-453e-abd3-f8d04e7f5bdd" />

- **Effect of weighting (vs. equal weights on the same stocks):** `-0.73` percentage points of return, **`-1.05` percentage points of volatility**.
- **Effect of stock selection (vs. all eligible stocks, both equal weight):** **`+2.45` percentage points of return**, **`-2.27` percentage points of volatility**.

## Tech Stack
- **Language:** Python
- **Libraries:** `PyPortfolioOpt`, `pandas`, `NumPy`, `numpy_financial`, `yfinance`, `Matplotlib`
- **Environment:** Jupyter Notebook

## Repository Structure
- `portfolio_optimization.ipynb` — Main robo-advisor pipeline, backtests, plots, and validation checks.
- `Tickers.csv` — Input ticker universe.
- `requirements.txt` — Python dependencies.

## How to Run
```bash
git clone [https://github.com/ishasaxena008/Portfolio-Optimization-Project.git](https://github.com/ishasaxena008/Portfolio-Optimization-Project.git)
cd Portfolio-Optimization-Project
pip install -r requirements.txt
jupyter notebook portfolio_optimization.ipynb
```

## Meet the Team

- Isha Saxena
- Ella Yan
- Zac Vinizki
- Vicky Chen

Developed as a team project for CFM 101 (Computing & Financial Management) at the University of Waterloo. 
