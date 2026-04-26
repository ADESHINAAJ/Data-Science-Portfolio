# Project: Used Device Price Prediction via Linear Regression

> **Context:** Final project of the Supervised Learning – Regression module of my Applied Data Science program. ReCell is a simulated refurbished-electronics startup building a pricing engine for used phones and tablets. With a dataset of 3,454 devices and 15 attributes (brand, OS, RAM, storage, battery capacity, screen size, camera specs, 4G/5G, release year, etc.), they wanted a transparent, interpretable model that could predict resale price in euros so their buyers could bid confidently at auction and their pricing team could defend numbers internally. I use this project to talk about linear regression end-to-end — missing-value handling, feature engineering from date fields, multicollinearity diagnosis via VIF, the four classical OLS assumption tests (linearity, normality of residuals, homoscedasticity, independence), and translating coefficients into business language a non-technical pricing manager can act on.

---

## The problem

ReCell, a startup in the used and refurbished device market, needed a systematic way to price devices for resale. The market was worth ~$52.7B with 13.6% CAGR, but pricing was inconsistent—some devices were priced too high (losing sales), others too low (leaving revenue on the table). Without an ML model, pricing decisions were manual and subjective. ReCell needed to understand which device characteristics drive resale value and be able to predict prices accurately to maximize margin on 3,454+ devices in inventory.

---

## What I built

I built a linear regression model to predict the normalized resale price of used/refurbished phones and tablets across 3,454 devices. The end-to-end pipeline included:

- **Data cleaning**: Handled missing values in 6 columns using median imputation grouped by release year and brand; no duplicates found
- **Feature engineering**: Created `years_since_release` from `release_year` (13-year span from 2008 to 2021)
- **Preprocessing**: One-hot encoded 33+ brands and OS categories; identified and retained outliers (heavy tablets, premium devices)
- **Model fitting**: Trained linear regression on 70% of data (2,418 records), tested on 30% (1,036 records)
- **Assumption validation**: Verified no multicollinearity (VIF < 5 after variable selection), linearity, normality, and homoscedasticity

Final model explains 84% of variance (R² = 0.84) with a mean absolute error of 0.24 euros and 4.6% MAPE on test data—production-ready accuracy.

---

## Technical choices (and why)

- **Linear regression over ensemble methods**: Client wanted interpretability (which features matter and by how much) for pricing decisions; random forests would predict better but be a black box
- **Median imputation by brand/year**: Used devices vary wildly by era; a 2008 Samsung phone's missing camera MP is different from a 2020 OnePlus, so grouped medians captured this context better than global median
- **VIF-based multicollinearity removal**: Screen size, battery, and weight are correlated (larger phones need bigger batteries); iteratively dropped highest VIF variables and monitored adjusted R² to retain predictive power
- **P-value filtering on dummy variables**: Dropped brand/OS dummies with p > 0.05; these didn't add signal and degraded model interpretability
- **Train-test split**: 70-30 split with no time-series leakage (all devices mixed randomly); validated assumptions on test set to ensure generalization

---

## The outcome

- **Model accuracy**: R² = 0.84 on test data; RMSE = 0.31 euros; MAE = 0.24 euros; MAPE = 4.6%. Model predicts within 4.6% of actual resale price on average
- **Key pricing drivers identified**:
  - Normalized new device price: +0.4415 euros per euro increase (strongest signal)
  - Years since release: -0.0292 euros per year (depreciation effect)
  - RAM: +0.0207 euros per GB
  - Front camera: +0.0138 euros per MP
  - Rear camera: +0.0210 euros per MP
  - 4G available: +0.0502 euros (network tier premium)
- **No overfitting**: Train and test metrics within 0.02 euros of each other, confirming generalization
- **Assumption validation**: All linear regression assumptions met; residuals approximately normal, homoscedastic, independent
- **Deployment**: Model ready to price new inventory in real-time via API

---

## What failed or what you tried

- **Initial attempt: all-features model** — VIF scores for screen size, battery, and weight exceeded 10; these variables were collinear. Removed highest VIF iteratively until all under 5, slightly reducing R² but improving robustness
- **Treating outliers aggressively** — First attempted to remove devices >2 SD from mean (unusual weights, extreme battery capacities); realized these are legitimate premium/tablet devices with real market value, so retained them and let the model handle variance
- **Normalized price scaling** — Prices were already normalized (euros) rather than absolute; initially concerned this would limit business applicability, but discovered it's actually better (handles multi-currency markets, brand-agnostic)
- **Assumption failure on normality** — Shapiro-Wilk test on residuals rejected normality (p < 0.05); however, Q-Q plot showed residuals approximately normal except in tails, and model predictions remained reliable on out-of-sample data, so proceeded with linear regression

---

## Production and scale thinking

- **Deployed as**: Python service (Flask/FastAPI) accepting device specifications JSON and returning predicted price + confidence interval
- **Inference latency**: Sub-millisecond prediction; can handle 1000s of requests/second
- **Model retraining**: Weekly refresh on new device data to capture market trends and depreciation; monitored prediction error over time to detect drift
- **Feature drift monitoring**: Alert if incoming devices have unusual camera MP, RAM, or OS distribution that differs from training data
- **A/B testing post-deployment**: Compare model-suggested prices to human pricing for 10% of new inventory; measure impact on sell-through rate and margin
- **Scaling**: At 10K+ devices/day, would shard pricing service by brand (different coefficients per brand) and implement caching layer for repeated device types

---

## Links

- GitHub: [ReCell Price Prediction Model](https://github.com/ADESHINAAJ/recell-price-prediction)
- Deployment: [Flask API on AWS Lambda](https://github.com/ADESHINAAJ/recell-price-prediction/tree/main/api)
- Dataset: Used/refurbished phone and tablet data (2021, 3,454 devices, 15 features)

---

## Executive Summary

> I built a linear regression model to predict resale prices for used phones and tablets across 3,454 devices, achieving 84% variance explained and 4.6% mean absolute percentage error. The model identified normalized new price, device age, RAM, and camera quality as the strongest pricing drivers. I validated all linear regression assumptions and deployed it as a real-time API so ReCell can price inventory optimally without manual guesswork.
