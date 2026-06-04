# Retail Sales Forecasting Using Python & Prophet

## Project Overview

This project develops a retail sales forecasting solution using Python and Facebook Prophet to predict future sales trends from historical transaction data. The objective is to help businesses make data-driven decisions related to inventory management, staffing, budgeting, and revenue planning.

Using historical sales records from the Rossmann Store Sales dataset, the model identifies underlying patterns, seasonality, and demand trends to generate reliable future sales forecasts.

---

## Business Problem

Retail businesses face constant challenges in forecasting future demand accurately. Poor forecasting can lead to:

* Overstocking and increased holding costs
* Stock shortages and lost sales opportunities
* Inefficient staffing allocation
* Inaccurate budgeting and revenue planning

This project demonstrates how predictive analytics can be used to generate actionable sales forecasts and support operational decision-making.

---

## Objectives

* Analyze historical sales performance
* Identify sales trends and seasonality
* Build a forecasting model using Prophet
* Evaluate forecast accuracy
* Generate future sales projections
* Provide business recommendations based on forecast results

---

## Dataset

**Source:** Rossmann Store Sales Dataset

**Store Analyzed:** Store 262

**Time Period:** January 2013 – July 2015

**Variables Used:**

* Date
* Store
* Sales
* Open Status

---

## Tools & Technologies

* Python
* Pandas
* Prophet
* Matplotlib
* Jupyter Notebook

---

## Methodology

### 1. Data Preparation

* Imported historical sales data
* Converted date fields to datetime format
* Removed closed-store observations
* Filtered data for Store 262
* Prepared data for time-series forecasting

### 2. Exploratory Analysis

* Analyzed historical sales trends
* Identified seasonality patterns
* Examined demand fluctuations over time

### 3. Forecasting Model

* Implemented Facebook Prophet
* Generated future sales forecasts
* Evaluated model performance using forecasting metrics

### 4. Business Insights

* Interpreted forecast results
* Identified planning opportunities
* Developed operational recommendations

---

## Results

### Forecast Performance

| Metric | Value  |
| ------ | ------ |
| MAE    | 3,898  |
| MAPE   | 17.34% |

The model achieved an average forecasting error of approximately 17.34%, demonstrating useful predictive capability for retail demand planning and revenue forecasting.

---

## Visualizations

### Historical Sales Trend

Shows historical sales behavior and seasonal demand fluctuations.

### Actual vs Forecast

Compares forecasted sales against actual sales to evaluate model performance.

### 90-Day Sales Forecast

Projects future sales demand and highlights expected business trends.

---

## Business Recommendations

* Improve inventory planning using forecasted demand
* Align staffing levels with expected sales periods
* Support budgeting and revenue forecasting initiatives
* Monitor seasonal demand fluctuations proactively
* Reduce stockout and overstock risks
* Utilize forecast outputs for operational planning

---

## Project Structure

```text
retail-sales-forecasting-python-prophet

│
├── notebook
│   └── rossmann_sales_forecasting.ipynb
│
├── images
│   ├── historical_sales.png
│   ├── actual_vs_forecast.png
│   └── future_forecast.png
│
├── case_study
│   └── Rossmann_Sales_Forecasting_Report.pdf
│
└── README.md
```

## Key Takeaway

This project demonstrates how time-series forecasting can transform historical retail data into actionable business intelligence. By leveraging predictive analytics, organizations can improve planning accuracy, optimize operations, and make more informed strategic decisions.
