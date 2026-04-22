# acc102-appl-tsla-analysis
Python analysis of Apple &amp; Tesla stock &amp; financial perpormance
Student ID:2468737
Name:Yanzhu Xie

## 1. Project Overview 
This project conducts a comparative data analysis of stock performance and key financial metrics between Apple Inc. (AAPL) and Tesla Inc. (TSLA) from 2020 to 2026. The goal is to identify differences in return, volatility, growth patterns, and financial health, and to explain their market valuation differences.

Target users: Investors, finance students, and anyone interested in tech company performance analysis.

## 2. Dataset Description
- Data sources: Yahoo Finance (stock prices via `yfinance`), WRDS (financial indicators via Compustat)
- Time range: 2020 – 2026 (or latest available quarter)
- Frequency: Daily stock prices, quarterly financial statements
- Main variables:
  - Adjusted closing price
  - Daily return
  - Revenue, net income, gross margin, EPS
  - Volatility and cumulative return

## 3. Methodology
1. Data collection using `yfinance` and WRDS (requires institutional access)
2. Data cleaning: missing value handling, outlier removal
3. Calculation of daily returns and volatility
4. Visualization of stock trends and financial ratios
5. Comparative analysis and interpretation

## 4. Key Findings
1. Apple shows stable, low-volatility stock performance with consistent profit growth.
2. Tesla has higher returns but significantly higher volatility and price fluctuations.
3. Apple maintains higher gross margin and profitability ratios.
4. Tesla shows stronger top-line revenue growth but inconsistent net income.
5. The two companies represent value-tech (AAPL) and growth-tech (TSLA) styles.

## 5. How to Run the Code

### 5.1 Requirements
Install required packages:
```bash
pip install -r requirements.txt
```

requirements.txt should include:

-yfinance
-pandas
-numpy
-matplotlib
-seaborn
-wrds
-psycopg2
-jupyter

5.2 WRDS Configuration (Important)

· You need an active WRDS account (usually via university subscription)
· Set up .pgpass file or environment variables for WRDS connection
· Alternatively, pre-download WRDS data and load from local CSV

5.3 Run the Analysis

1. Open analysis.ipynb in Jupyter Lab / VS Code
2. Run cells sequentially from data loading to visualization
3. All figures will be saved to the /figures folder

6. Limitations & Improvements

· Limitations: Does not include macroeconomic factors; relatively short time range; WRDS access not available to all users.
· Improvements: Add risk-adjusted return ratios (Sharpe, Sortino); include peer comparison (e.g., Microsoft, Nvidia); extend data period.

7. Demo Video

[Replace with your YouTube / Google Drive / university cloud link]

8. AI Disclosure

Part of the code structure, visualization logic, and README writing were assisted by AI tools (e.g., code suggestions, formatting). All data analysis, interpretation, and project design were completed independently by the author.
