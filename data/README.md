# Trader Performance vs Market Sentiment  
Primetrade.ai – Round 0 Assignment  

## Objective
Analyze how Bitcoin Fear/Greed sentiment relates to trader behavior and performance on Hyperliquid.

---

## Dataset Overview

### 1. Bitcoin Market Sentiment
- Rows: 2,644
- Columns: timestamp, value, classification, date
- Normalized to: Fear / Greed

### 2. Hyperliquid Historical Trades
- Rows: 211,224
- Includes:
  - Account
  - Execution Price
  - Size USD
  - Side
  - Closed PnL
  - Fee
  - Timestamp

---

## Methodology

1. Cleaned and standardized timestamps.
2. Normalized sentiment labels.
3. Merged trade data with daily sentiment.
4. Created metrics:
   - Total PnL
   - Avg PnL per trade
   - Win rate
   - Number of trades
   - Number of active traders
   - Avg trade size
   - Long ratio
5. Compared Fear vs Greed regimes.

---

## Key Findings

### Fear Regime
- +169% more trades
- +97% more traders
- +146% higher total PnL
- -14% lower win rate
- -29% lower PnL per trade

Fear increases activity but reduces efficiency.

### Greed Regime
- Higher win rate
- Higher PnL per trade
- Lower volume

Greed shows cleaner trend structure.

---

## Strategy Recommendations

### During Fear:
- Reduce trade frequency
- Reduce position size
- Apply stricter risk management

### During Greed:
- Allow moderate scaling
- Favor trend-following setups

---

## How to Run

```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook

Run analysis.ipynb.

Outputs:
Figures → outputs/figures/
Tables → outputs/tables/


---