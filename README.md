# Supply Chain Delivery Performance Analysis

## Overview
An end-to-end analysis of delivery performance for a global e-commerce supply chain, aimed at identifying why shipments deviate from scheduled delivery windows and quantifying the resulting business impact. The project covers exploratory data analysis, KPI reporting, bottleneck detection, root cause analysis, time-based trend analysis, and a predictive model for late-delivery risk.

## Business Problem
Actual shipping times frequently deviate from scheduled delivery windows, eroding customer trust, reducing order profitability, and limiting the company's ability to make reliable delivery commitments at the point of purchase.

## Objectives
- Understand the current state of delivery performance across all operational dimensions
- Quantify the financial impact of delivery delays on order profitability
- Identify the primary operational bottlenecks driving late deliveries
- Build a predictive model to flag at-risk orders before dispatch
- Deliver actionable recommendations to improve on-time delivery and profitability

## Dataset
- ~180,000 order records (2015–2018) across regions, product categories, shipping modes, and customer segments
- Source: public e-commerce supply chain dataset (Kaggle)
- Cleaned to ~172,000 records after removing duplicate/redundant columns, cancelled orders, and irrelevant fields (PII, product images, IDs, etc.)

## Tools & Technologies
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn (Random Forest), SMOTE (imbalanced-class handling)

## Methodology
1. **Data Cleaning & Feature Engineering** — removed redundant/irrelevant columns, converted date fields, engineered features including order processing time, scheduled delay, and time-based fields (order month/day/hour)
2. **KPI Reporting** — computed total orders, late delivery %, on-time delivery %, total profit, profit at risk, and 90th-percentile delay
3. **Profitability Analysis** — classified orders into profit/loss/breakeven and analyzed profit trends against delivery delay
4. **Bottleneck Detection** — measured delay percentage across region, customer segment, shipping mode, and department
5. **Root Cause Analysis** — identified top delay drivers within the highest-delay regions (e.g., shipping mode, order/payment status)
6. **Time-Based Analysis** — analyzed delay trends by month, day of week, and hour of order placement
7. **Predictive Modeling** — trained a Random Forest classifier (with SMOTE oversampling for class imbalance) to predict late-delivery risk at the time of order placement

## Key Findings
- **54.7%** of all orders were delivered late, costing an estimated **$2.1M** in eroded order profitability
- **First Class** shipping mode had a **100%** delay rate; delay rates were broadly consistent (55–59%) across all regions, indicating a systemic issue rather than a localized logistics failure
- Orders in **"Payment Review"** and **"Pending Payment"** status showed significantly elevated delay rates
- Delays peaked in **December** (seasonal/holiday volume) and on **Mondays**; orders placed in the evening had the highest delay rates
- A Random Forest model achieved **74% accuracy**, 78% precision, and 75% recall in predicting late deliveries using only order-time features

## Recommendations
- Audit First and Second Class shipping capacity
- Deploy a predictive alert system for at-risk orders at time of booking
- Automate escalation for payment reviews exceeding a defined time threshold
- Build seasonal capacity planning for peak-delay months
- Investigate high-delay departments and consider defaulting eligible orders to Standard Class
- Retrain the predictive model quarterly, incorporating carrier-level and warehouse-utilization data to improve recall


## Author
Manu Garg
