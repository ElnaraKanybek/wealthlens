# 📊 WealthLens — Smart Stock Screener 
 
By [Elnara Kanybek](https://github.com/ElnaraKanybek)
 
Not sure which stocks to invest in? WealthLens looks at real market data for you and sorts stocks into three easy-to-follow strategies, so you get a clear shortlist instead of a wall of numbers.
 
##  Overview
- [Why I Built This](#why-i-built-this)
- [What It Does](#what-it-does)
- [Built With](#️-built-with)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [The Three Strategies, Explained](#-the-three-strategies-explained)
- [Troubleshooting](#troubleshooting)
- [Credits](#credits)

## Why I Built This
I wanted to understand how investors actually pick stocks, and the best way for me to learn something is to build it. WealthLens turned the strategies I was reading about into code I could run on real market data.

## What It Does
 
-  **Split your money evenly** — picks the 10 biggest companies and tells you how many shares to buy of each with the amount you want to invest
-  **Find "cheap" stocks** — compares companies using standard valuation checks to highlight stocks that may be underpriced relative to their earnings and growth
-  **Find steady income stocks** — ranks companies by how much and how reliably they pay dividends (cash paid out to shareholders)
-  **Always up to date** — pulls live prices and company data automatically, no manual updating needed
-  **Handles missing data** — if a company is missing a number, it fills the gap with a fair average instead of breaking
## 🛠️ Built With
 
- Python 3
- [pandas](https://pandas.pydata.org/) / [NumPy](https://numpy.org/) — for organizing and calculating the data
- [yfinance](https://pypi.org/project/yfinance/) — pulls live stock prices and company financials
- [SciPy](https://scipy.org/) — used for ranking stocks against each other
- Jupyter Notebook — where the code runs, step by step
## Project Structure
 
```
wealthlens/
├── 01_equal_weights.ipynb          # Splits your money evenly across the top 10 companies
├── 02_value_investing.ipynb        # Ranks companies by how "cheap" they look
├── 03_dividend_based_investing.ipynb  # Ranks companies by dividend income potential
└── top_50_us_canadian_tickers.csv  # The list of 50 companies being screened
```
 
## Getting Started
 
1. Clone the repo:
```
git clone https://github.com/ElnaraKanybek/wealthlens.git
cd wealthlens
```
 
2. Install what you need to run it:
```
pip install pandas numpy yfinance scipy jupyter
```
 
3. Open Jupyter Notebook:
```
jupyter notebook
```
 
4. Open any of the three notebook files and run all cells from top to bottom.
   - `01_equal_weights.ipynb` will ask you to type in how much money you want to invest.
## 📈 The Three Strategies, Explained
 
**Equal Weights (keep it simple)** — Takes the 10 biggest companies from the list and splits your investment evenly across them. Tells you exactly how many shares of each you could buy.
 
**Value Investing (find a good deal)** — Looks at how a company's stock price compares to its earnings, assets, sales, and profits. Companies that look "cheap" relative to these numbers rank higher — the idea being you're getting more value for your money.
 
**Dividend-Based Investing (steady income)** — Looks at how much cash a company pays back to shareholders, how consistently it's paid that out over time, and whether the company is still growing. Combines these into one score, weighted like this:
 
| What's Being Measured | How Much It Counts |
|---|---|
| Dividend Yield (cash paid back vs. share price) | 30% |
| Dividend Rate (dollar amount paid per share) | 20% |
| Payout Ratio (how much of profit is paid out) | 20% |
| 5-Year Average Dividend Yield (consistency) | 20% |
| Earnings Growth (is the company growing) | 10% |
 
## Troubleshooting
 
- If a stock shows up with missing/blank data, it may no longer be actively traded, or that information just isn't available for it.
- If you get errors fetching data, it's likely Yahoo Finance limiting requests — wait a minute and try running the notebook again.
- Keep `top_50_us_canadian_tickers.csv` in the same folder as the notebooks, since they read the file directly from there.
## Credits
 
Market data provided by [Yahoo Finance](https://finance.yahoo.com/) via the [`yfinance`](https://pypi.org/project/yfinance/) library.
