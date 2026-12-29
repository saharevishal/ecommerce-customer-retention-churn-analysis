# E-Commerce Customer Retention & Churn Analysis

An end-to-end customer analytics project using Python, machine learning, and Power BI to understand purchasing behaviour, segment customers, identify churn risk, and estimate revenue at risk.

## Business Problem

The business needed to understand customer retention, identify its most valuable customers, and estimate potential revenue loss from customers who might stop purchasing.

## Project Objectives

- Measure repeat purchasing behaviour and monthly cohort retention.
- Segment customers using Recency, Frequency, and Monetary (RFM) analysis.
- Predict customer churn risk using classification models.
- Estimate customer lifetime value (CLV) and potential revenue at risk.
- Recommend targeted retention actions for different customer segments.

## Tools & Technologies

- **Python:** Pandas, NumPy
- **Machine Learning:** Scikit-learn, Logistic Regression, Random Forest
- **Business Intelligence:** Power BI, DAX
- **Analytics:** RFM segmentation, cohort analysis, churn modelling, CLV

## Key Findings

| Metric | Result |
|---|---:|
| Customers analysed | 5,878 |
| First-month repeat customer retention | 21.13% |
| Best churn model | Random Forest |
| Random Forest ROC-AUC | 0.81 |
| Estimated revenue at risk | £4.43M |

*Figures are based on the project dashboard and analysis. Revenue-at-risk is an estimate derived from customer churn probabilities and historical CLV, not realised revenue loss.*

## Dashboard

The Power BI dashboard is organised into three analytical views:

### 1. Executive Overview
- Total revenue and customer base
- Monthly revenue and active buyer trends
- Revenue at risk by customer segment
- Priority customer re-engagement queue

### 2. Cohort Retention
- Monthly customer cohort retention matrix
- Retention decay curve
- First-month repeat purchase analysis

### 3. RFM & Churn Risk
- Customer distribution across six RFM segments
- Recency versus monetary value analysis
- Random Forest feature importance
- Monthly CLV run-rate by customer persona

## Retention Strategy

The analysis supports differentiated actions such as VIP outreach for high-value customers, personalised re-engagement for at-risk customers, and targeted campaigns for customers who need attention.

## Repository Contents

- **[Python Notebook](notebooks/ecommerce_customer_retention_analysis.ipynb)** — data preparation, customer analysis, and churn modelling.
- **[Dashboard PDF](dashboard/ecommerce_customer_retention_dashboard.pdf)** — exported dashboard views and findings.
- **[Power BI File](powerbi/ecommerce_customer_retention_dashboard.pbix)** — interactive Power BI report.

## Data

This project uses the UCI Online Retail II dataset covering transactions from 2009 to 2011. Customer and transaction records are used for aggregate analysis and modelling.

Dataset source: [UCI Machine Learning Repository - Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii)

## Notes

This is a portfolio project for analytical demonstration. The findings are specific to the historical dataset and should not be interpreted as current commercial forecasts.
