# Trader Performance vs Market Sentiment Analysis

## Objective

This project analyzes how Bitcoin market sentiment (Fear vs Greed) influences trader behavior and performance using historical trading data from Hyperliquid.

The goal is to identify patterns between market sentiment and trader activity to derive insights that could inform smarter trading strategies.

---

## Datasets

### 1. Bitcoin Market Sentiment Dataset
Contains daily market sentiment classifications such as:

- Fear
- Greed
- Extreme Fear
- Extreme Greed
- Neutral

Columns:
- timestamp
- value
- classification
- date

### 2. Hyperliquid Trader Dataset
Contains historical trading activity including:

- Account
- Coin traded
- Execution price
- Trade size
- Trade direction (BUY/SELL)
- Closed profit and loss (Closed PnL)
- Timestamp

---

## Methodology

The analysis was performed in the following steps:

1. Load and inspect datasets.
2. Perform data cleaning (check for missing values and duplicates).
3. Convert timestamps into daily date format.
4. Merge trader data with sentiment data using the Date column.
5. Create key metrics such as:
   - Daily PnL per trader
   - Trade frequency
   - Average trade size
   - Long vs short ratio
6. Analyze trader performance under different market sentiment conditions.
7. Segment traders based on trading behavior.

---

## Key Insights

1. Trader profitability varies significantly across market sentiment regimes, with the highest average PnL observed during **Extreme Greed periods**.

2. Trading activity tends to increase during strong sentiment regimes, indicating that trader behavior is influenced by overall market psychology.

3. Larger traders tend to achieve higher average profitability compared to smaller traders.

---

## Strategy Recommendations

**Strategy 1 — Momentum Trading During Greed**

When market sentiment is Greed or Extreme Greed, traders may benefit from momentum strategies and slightly larger position sizes due to strong bullish trends.

**Strategy 2 — Risk Management During Fear**

During Fear periods, traders should reduce position sizes and apply stricter risk management due to increased volatility.

**Strategy 3 — Reduced Activity During Neutral Markets**

Neutral sentiment periods tend to produce weaker trading opportunities, so reducing trading frequency may improve risk-adjusted performance.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Project Structure
