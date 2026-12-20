# 💳 PayPulse – Digital Payment Analytics

An end-to-end data analytics project exploring India's digital payment trends using Python, SQL, Excel, Power BI and Streamlit.

## 🌐 Live Dashboard

[Explore the PayPulse Interactive Dashboard](https://paypulse-analytics.streamlit.app/)

## Project Overview

PayPulse analyzes aggregated digital payment statistics across Indian states and union territories using the publicly available PhonePe Pulse dataset.

The project demonstrates data extraction, data processing, SQL analysis, spreadsheet analytics and interactive business intelligence dashboards.

## Technology Stack

- **Programming:** Python
- **Data Analysis:** Pandas, Excel
- **Database:** MySQL
- **Query Language:** SQL
- **Business Intelligence:** Microsoft Power BI
- **Visualization:** Streamlit, Plotly
- **Tools:** VS Code, Git, GitHub

## Project Features

### 1. Python Data Processing
- Extracted transaction statistics from PhonePe Pulse JSON files.
- Transformed raw data into structured CSV datasets.
- Processed state-level and quarterly transaction records.

### 2. SQL Analytics
- State-wise transaction analysis.
- Quarterly transaction comparisons.
- Transaction growth analysis using SQL.
- Database storage and data validation using MySQL.

### 3. Excel Analysis
Workbook: `PayPulse_Analysis.xlsx`

Includes:
- State Performance – transaction volume and value by state.
- Quarterly Trends – transaction activity over time.
- State Rankings – state-wise transaction value rankings.
- PivotTables and interactive slicers.

### 4. Power BI Dashboard
Report: `PayPulse_Dashboard.pbix`

**Page 1 – Executive Overview**
- Total Transactions KPI.
- Total Transaction Value KPI.
- Average Transaction Value KPI.
- States Covered KPI.
- Quarterly Digital Payment Growth.
- Top 10 States by Transaction Volume.
- Year and State slicers.

**Page 2 – State Analysis**
- State-wise Transaction Value.
- State-wise Transaction Volume.

### 5. Streamlit Dashboard
- Interactive year and state filters.
- Transaction KPIs.
- Quarterly trends.
- State comparisons.
- Automatically generated business insights.

## Dataset Summary

- 1,224 state-quarter records.
- 36 states and union territories.
- Coverage: 2018 Q1–2026 Q2.
- 2026 represents a partial year in the current dataset.

## Data Source

[PhonePe Pulse Public Dataset](https://github.com/PhonePe/pulse)

The project uses aggregated state-level transaction statistics. It does not contain individual customer transactions or personally identifiable payment records.

## Data Pipeline

1. Extract data from PhonePe Pulse JSON files.
2. Transform and clean data using Python and Pandas.
3. Store and validate analytical data using MySQL.
4. Perform business analysis using SQL and Excel.
5. Build interactive reports using Power BI and Streamlit.

## Running the Streamlit Dashboard Locally

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

Run:

```bash
python -m streamlit run dashboard.py
```

Open `http://localhost:8501`.

## Limitations

- The dataset represents published PhonePe Pulse statistics, not the complete Indian UPI ecosystem.
- The data is aggregated and does not support individual customer-level analysis.
- 2026 data is incomplete in the current dataset.
- Transaction trends should be interpreted within the dataset's coverage and limitations.

## Project Purpose

PayPulse demonstrates practical data analytics skills across Python, SQL, Excel and Power BI, with an emphasis on transforming raw data into meaningful business insights.

## Author

**Sumaiya**  
B.Tech – Computer Science & Engineering (AI & Data Science)