---

# 📊 Apple (AAPL) Stock Performance & Volatility Analysis Dashboard

## 📌 Project Overview

This project presents an interactive **Power BI dashboard** designed to analyze Apple Inc. (AAPL) stock performance using historical market data. The objective of this analysis is to evaluate price behavior, trading activity, volatility patterns, and technical indicators across different fiscal periods to support data-driven investment insights.

The dashboard integrates both **daily trading data** and **quarterly aggregated metrics** to provide a comprehensive view of market performance while enabling trend monitoring, risk assessment, and performance comparison over time.

This project demonstrates practical applications of **data cleaning, transformation, data modeling, DAX calculations, and business-focused visualization design** within a financial analytics context.

---

## 🎯 Business Objective

Financial markets generate large volumes of time-series data that can be difficult to interpret without structured analytical tools.

The goal of this project is to:

* Analyze historical stock price performance
* Identify volatility and risk patterns
* Monitor trading volume behavior
* Evaluate technical indicators such as RSI
* Provide actionable insights for investment decision-making

---

## 🛠 Tools & Technologies

* **Power BI Desktop**
* **Power Query (Data Cleaning & Transformation)**
* **DAX (Data Analysis Expressions)**
* Financial Market Dataset (AAPL Historical Data)
* Data Modeling & Relationship Management

---

## 📂 Dataset Description

The analysis utilizes two primary datasets:

### 1. Daily Stock Dataset (`aapl_master_enriched`)

Contains detailed trading information including:

* Date
* Open, High, Low, Close prices
* Trading Volume
* RSI (Relative Strength Index)
* 20-Day Volatility Metrics
* Fiscal Year & Quarter information

### 2. Quarterly Summary Dataset (`aapl_quarterly_summary`)

Pre-aggregated quarterly performance metrics including:

* Fiscal Year
* Fiscal Quarter
* Average Closing Price
* Mean Volatility
* Average Volume
* Quarterly Performance Indicators

Using quarterly aggregated data improves analytical efficiency and prevents unnecessary recalculation from daily records.

---

## 🧹 Data Cleaning & Preparation

Data transformation was performed using **Power Query Editor** to ensure analytical accuracy and model efficiency.

Key cleaning steps included:

* Removal of unnecessary or duplicate columns to reduce model complexity
* Standardization of column data types (Date, Text, Decimal Number)
* Handling inconsistent formatting across fiscal period fields
* Creation of a unified **Year-Quarter field** for time-based analysis
* Validation of numeric fields used for aggregation and DAX measures

Proper data preparation ensured reliable aggregation and accurate visual reporting.

---

## 🔗 Data Modeling

A structured data model was implemented following star-schema best practices.

* Daily and quarterly datasets were connected using fiscal period fields.
* Relationships were configured to enable synchronized filtering across visuals.
* Pre-aggregated quarterly metrics were prioritized for performance optimization.
* Redundant tables were excluded from active analysis to maintain model clarity.

Effective data modeling ensured accurate cross-table analysis and improved dashboard responsiveness.

---

## 📐 DAX Measures Implemented

The following measures were created to support analytical insights:

```DAX
Average Close Price = AVERAGE(aapl_master_enriched[close])

Total Volume = SUM(aapl_master_enriched[volume])

Average RSI = AVERAGE(aapl_master_enriched[rsi_14])

Average Volatility = 
AVERAGE(aapl_quarterly_summary[volatility_20d_mean])
```

These measures enable dynamic aggregation based on filters and slicer selections.

---

## 📊 Dashboard Pages & Visualizations

### 📈 Page 1 — Stock Performance Overview

**Purpose:** Monitor overall price behavior and trading activity.

Visuals include:

* Closing Price Trend (Line Chart)
* Trading Volume Distribution
* Average Price KPI Cards
* Time-based performance slicers

This page provides a high-level understanding of stock movement trends.

---

### ⚡ Page 2 — Volatility Analysis

**Purpose:** Evaluate investment risk across fiscal periods.

Visuals include:

* Average Quarterly Volatility (Column Chart)
* Volatility Trend Analysis
* Risk Comparison by Quarter
* Supporting KPI indicators

Helps identify periods of increased market uncertainty.

---

### 📉 Page 3 — Technical Indicator (RSI) Analysis

**Purpose:** Assess market momentum and potential reversal zones.

Visuals include:

* RSI Trend Over Time
* Average RSI by Quarter
* Momentum comparison visuals
* Interactive filtering by fiscal period

Supports identification of overbought and oversold market conditions.

---

### 📊 Page 4 — Quarterly Performance Insights

**Purpose:** Compare performance across fiscal quarters.

Visuals include:

* Quarterly Average Closing Price
* Volume Trend by Quarter
* Performance comparison charts
* Interactive slicers for trend exploration

Provides strategic performance evaluation across time periods.

---

## 🔍 Key Insights

* Apple’s stock demonstrates sustained long-term growth despite short-term volatility fluctuations.
* Certain fiscal quarters exhibit higher volatility, indicating elevated investment risk during those periods.
* Significant price movements frequently coincide with increased trading volume, suggesting strong investor participation.
* RSI trends highlight recurring momentum shifts that may signal potential buying or selling opportunities.
* Quarterly aggregation reveals changing market behavior across fiscal periods.

---

## ✅ Recommendations

* Investors should monitor historically high-volatility quarters before committing large capital investments.
* RSI indicators can support improved timing for entry and exit decisions when combined with trend analysis.
* Price movements supported by strong trading volume should be considered more reliable market signals.
* Portfolio diversification strategies may help mitigate risk during periods of elevated volatility.
* Long-term investment strategies should prioritize sustained trend performance rather than short-term fluctuations.

---

## 🚀 Project Outcomes

This project strengthened practical skills in:

* Data Cleaning & Transformation
* Data Modeling in Power BI
* Financial Data Analysis
* DAX Measure Development
* Dashboard Storytelling
* Business Insight Communication

---

## 📷 Dashboard Preview
<img width="1366" height="768" alt="Screenshot 2026-03-04 153357" src="https://github.com/user-attachments/assets/695d1e1c-5b9e-4bd4-9d6c-9a936abb1ed4" />
<img width="1366" height="768" alt="Screenshot 2026-03-04 212632" src="https://github.com/user-attachments/assets/b8680c96-0ae1-462f-9659-2f72f0158063" />


<img width="1366" height="768" alt="Screenshot 2026-02-23 092942" src="https://github.com/user-attachments/assets/07c0752c-866c-4921-b40c-da99f10db1cd" />
<img width="1366" height="768" alt="Screenshot 2026-03-04 212659" src="https://github.com/user-attachments/assets/598ed477-eda4-4ba8-a4e6-0dd39f8b406d" />

---

## 📁 Repository Contents

```
📦 apple_project__
 ┣ 📊 AAPL_Dashboard.pbix
 ┣ 📂 Dataset
 ┣ 📷 Dashboard Screenshots
 ┗ README.md
```

---

## 👨‍💻 Author

**Michael Okposo**
Data Analyst | Pharmacist Transitioning into Data Analytics

* LinkedIn: https://www.linkedin.com/in/michael-okposo-b0b99224a


---

## ⭐ Project Purpose

This project forms part of my data analytics portfolio showcasing practical application of Power BI in financial performance and risk analysis.

---
