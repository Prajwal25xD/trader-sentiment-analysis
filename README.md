# 📊 Trader Performance vs Market Sentiment

## 🧠 Objective

The objective of this project is to analyze how market sentiment (Fear vs Greed) impacts trader behavior and performance. The goal is to uncover patterns that can inform better trading strategies.

---

## 📂 Datasets Used

1. **Bitcoin Market Sentiment Dataset**

   * Columns: Date, Classification (Fear / Greed)

2. **Historical Trader Data (Hyperliquid)**

   * Includes: Account, Execution Price, Size, Side, Timestamp, Closed PnL, etc.

---

## ⚙️ Project Workflow

1. **Data Loading & Exploration**

   * Checked dataset shapes, missing values, and duplicates

2. **Data Cleaning**

   * Standardized column names
   * Handled missing values
   * Converted timestamps to proper datetime format

3. **Data Merging**

   * Aligned both datasets on daily date level
   * Merged sentiment data with trader activity

4. **Feature Engineering**

   * Created win/loss indicator
   * Calculated daily PnL
   * Trade frequency
   * Long/Short ratio
   * Approximate leverage (derived from trade size)

---

## 📊 Analysis Performed

### 1. Sentiment vs Performance

* Compared PnL and win rates across Fear, Greed, and Neutral conditions

### 2. Trading Behavior

* Analyzed trade size, frequency, and directional bias (long/short)

### 3. Trader Segmentation

* High vs Low leverage traders
* Frequent vs Infrequent traders

---

## 🔍 Key Insights

* Traders take larger risks during Greed periods, increasing volatility
* Win rates are highest in Extreme Greed and lowest in Extreme Fear
* Fear conditions lead to more cautious and sometimes more accurate trading
* Trading activity increases with positive market sentiment

---

## 🎯 Strategy Recommendations

* Reduce position size and leverage during Fear periods to limit risk
* Avoid overexposure during Greed despite higher confidence
* Monitor trading frequency and leverage as indicators of market sentiment

---

## 🔁 Reproducibility

* The notebook follows a structured workflow:

  * Data Loading → Cleaning → Merging → Analysis → Insights
* Code is clean, modular, and can be run sequentially without errors

---

## 🚀 How to Run

1. Install required libraries:

   ```
   pip install pandas numpy matplotlib seaborn
   ```

2. Open the Jupyter Notebook:

   ```
   jupyter notebook
   ```

3. Run all cells sequentially

---

## 📌 Notes

* Leverage was approximated using trade size due to lack of direct leverage data
* This project focuses on analytical insights rather than predictive modeling

---

## 📬 Submission

This project was completed as part of the Data Science Intern assignment to analyze trader behavior using market sentiment.

---
