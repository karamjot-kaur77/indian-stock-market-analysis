# indian-stock-market-analysis
Return and risk analysis of 5 Indian large-cap stocks vs Nifty 50 using Python and Power BI
# Indian Large-Cap Stocks vs Nifty 50: Return and Risk Analysis

![Dashboard](Screenshot%202026-12-14%20085145.png)

## Objective
How did five large Indian stocks perform against the Nifty 50 over five years, and did combining them into one portfolio reduce risk?

## Data
- **Source:** Yahoo Finance (NSE), accessed with Python (`yfinance`)
- **Period:** Dec 2021 to Dec 2026 (about 1,240 trading days)
- **Stocks:** Reliance, TCS, HDFC Bank, Infosys, ITC
- **Benchmark:** Nifty 50 index
- Prices are adjusted for splits and dividends.

## What I did
1. Pulled daily closing prices for five stocks and the Nifty 50 with Python (pandas, yfinance).
2. Filled one missing index value with the previous day's price and calculated daily returns.
3. Calculated total return, annual return, volatility, maximum drawdown, and correlation for each stock.
4. Built an equal-weight portfolio of the five stocks (20% each, rebalanced daily) and compared it with the Nifty 50.
5. Built a Power BI dashboard with a growth chart, return and risk bar charts, and a risk-vs-return scatter plot.

## Results

| Name | Annual return | Volatility | Max drawdown |
|---|---|---|---|
| ITC | 11.63% | 19.75% | -45.04% |
| Nifty 50 | 8.76% | 13.91% | -16.47% |
| HDFC Bank | 4.30% | 21.34% | -31.74% |
| Equal-weight portfolio | 4.03% | 15.22% | -34.93% |
| Reliance | 3.52% | 22.54% | -27.18% |
| TCS | -2.80% | 23.26% | -53.39% |
| Infosys | -3.23% | 26.54% | -48.17% |

## Key findings
- ITC returned about 11.6% a year, the best of the five, and was the only stock to beat the Nifty 50 (8.8% a year). It also fell as much as 45% from its peak.
- TCS and Infosys lost money over the period. TCS fell as much as 53% from its peak.
- The Nifty 50 was the least risky, with 13.9% volatility against 20-27% for single stocks.
- TCS and Infosys move together (correlation 0.74), while ITC moves mostly on its own (0.18 to 0.31 with the others), which helps diversification.
- The equal-weight portfolio had 15.2% volatility, lower than any single stock, but returned only 4.0% a year against 8.8% for the Nifty 50. Its worst fall (-34.9%) was still deeper than Reliance's or HDFC Bank's, so diversification reduced everyday swings but did not protect against the largest fall.

## Limits
- Past returns do not predict future returns, and this covers only five years.
- "Return per risk" is annual return divided by volatility. It is a simple measure and is not the Sharpe ratio, because it does not use a risk-free rate.
- Five stocks are a small sample, and results depend heavily on the start and end dates.
- This is a learning project, not investment advice.

## Tools
Python (pandas, yfinance), Power BI, Google Colab

## Files
- `Screenshot 2026-12-14 085145.png`: dashboard picture
- `Stock Market Portfolio Analysis.pbix`: Power BI dashboard file (open with the free Power BI Desktop)
- `stock_analysis_nifty50.ipynb`: the Python code and calculations
- `stock_growth.csv`: daily value of 100 invested in each stock, the Nifty 50, and the portfolio
- `stock_summary.csv`: return, volatility, drawdown, and return-per-risk for each
