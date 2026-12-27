# AI Demand Forecasting & Inventory Optimization

![Python](https://img.shields.io/badge/Python-Programming-blue)
![Machine Learning](https://img.shields.io/badge/ML-Forecasting-orange)
![SQL](https://img.shields.io/badge/SQL-SQLite-green)
![Analytics](https://img.shields.io/badge/Business-Intelligence-purple)

## Overview

An advanced data science project for retail demand
forecasting and scenario-based inventory optimization
using real-world transaction data.

## Key Features

- Real-world retail data analysis
- SQL database integration
- Business KPI analysis
- Time-series feature engineering
- Automatic model selection
- 7, 15 and 30-day demand forecasting
- Safety stock estimation
- Reorder recommendations
- Automated inventory alerts
- Business intelligence dashboard

## Machine Learning Models

- Seasonal Naive
- Random Forest Regressor
- Histogram Gradient Boosting Regressor

## Model Performance

- Selected Model: Gradient Boosting
- MAE: 102.71
- RMSE: 214.49
- WAPE: 99.27%

## Dashboard

![Business Dashboard](Business_Dashboard.png)

## Dataset Source

Chen, D. (2015). Online Retail.
UCI Machine Learning Repository.

https://doi.org/10.24432/C5BW33

License: CC BY 4.0

## Installation

    pip install -r requirements.txt
    jupyter notebook

Download Online Retail.xlsx from UCI,
configure the dataset path and run the notebook.

## Limitations

Historical sales do not necessarily equal actual demand.
Inventory optimization uses configurable assumptions.
This is an offline analytical prototype.

## Author

**Abhay Chaudhary**

MCA - Generative AI

SRM Institute of Science and Technology

GitHub: https://github.com/chaudharyabhay516-png
