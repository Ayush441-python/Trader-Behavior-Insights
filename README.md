# Trader Performance vs Market Sentiment Analysis

## Objective
Analyze how trader behavior and profitability change under different market sentiment regimes (Fear vs Greed).

---

## Dataset
1. Market Sentiment Data
   - timestamp, value, classification

2. Trader Execution Data
   - Account, Coin, Execution Price, Size USD, Side,
     Closed PnL, Timestamp IST, etc.

---

## Methodology

### 1. Data Preparation
- Converted timestamps to daily level
- Aggregated trader activity per account per day
- Created key metrics:
  - Daily PnL
  - Win Rate
  - Average Trade Size
  - Trades per Day
  - Long/Short Ratio
  - Leverage Proxy

### 2. Sentiment Alignment
- Aggregated sentiment to daily level
- Merged with trader daily metrics

### 3. Analysis
- Compared PnL & win rate across Fear vs Greed
- Studied behavioral shifts (leverage, trade frequency, bias)
- Segmented traders:
  - High vs Low leverage
  - Frequent vs Infrequent traders
  - Consistent vs Volatile traders

### 4. Predictive Modeling (Bonus)
- RandomForest model to predict next-day profitability
- Evaluated feature importance

---

## Key Insights

1. Traders underperform during extreme Fear when leverage is high.
2. Trade frequency increases during Greed regimes.
3. Consistent low-leverage traders show more stable profitability.
4. High-leverage traders exhibit larger PnL variance.

---

## Strategy Recommendations

1. Reduce leverage by 25–40% during Fear regimes.
2. Allow higher trade frequency during Greed but cap position size.
3. Prefer consistent trader profiles for capital allocation.

---

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook