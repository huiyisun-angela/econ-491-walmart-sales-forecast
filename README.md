# Walmart Sales Forecast Based on Category

**ECON 491: Data Analysis — Problem Solving** · University of Illinois Urbana-Champaign  
**Team:** Harry Lyu, Huiyi Sun, Mingjiao Diao, Lidan Yu  
**Date:** April 27, 2025

## Overview

This project forecasts daily Walmart unit sales across three product categories — **Foods**, **Hobbies**, and **Household** — using the M5 Forecasting Competition dataset (2011–2016). The analysis compares linear regression, regularized regression (Ridge & Lasso), and Random Forest models to identify the best approach for each category.

## Goal

Build accurate sales forecasting models that capture seasonality, calendar events, pricing, and lagged demand patterns to support inventory planning and promotional strategy for large-scale retail operations.

## Methods

- Data cleaning and merging of M5 files (`sales_train`, `sales_test`, `calendar`, `sell_prices`, `weights_validation`)
- Exploratory analysis of weekly/monthly seasonality and holiday effects by category
- Benchmark linear regression with price and calendar dummies
- Improved models with lagged sales (1, 7, 14 days) and event features
- **Ridge & Lasso** regression via `cv.glmnet()` in R
- **Random Forest** (500 trees) for non-linear interactions

## Key Results

| Model | Foods RMSE | Hobbies RMSE | Household RMSE |
|-------|-----------|--------------|----------------|
| Lasso | 2288.6 (0.27%) | 349.6 (0.30%) | 904.6 (0.32%) |
| Random Forest | 2799.96 (0.34%) | 394.12 (0.34%) | **868.98 (0.31%)** |

- **Lasso** achieved the lowest RMSE for Foods and Hobbies
- **Random Forest** performed best for Household category

## Report

📄 [Econ 491 Final Report (PDF)](./Econ-491-Final-Report.pdf)  
📄 [Final Model (PDF)](./Final-Model.pdf)

## Code

- [`final-model1.Rmd`](./final-model1.Rmd) — Improved linear regression model with lag features, selected holiday dummies, and actual vs. predicted sales plots for Foods, Hobbies, and Household (requires `clean_data.csv` from the M5 preprocessing step)

## Skills

R · Python · Linear Regression · Ridge & Lasso · Random Forest · Time Series · M5 Dataset · RMSE Evaluation
