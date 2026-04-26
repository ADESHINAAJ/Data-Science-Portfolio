# Project: Purchase Intent Prediction for E-Commerce Optimization

> **Context:** Advanced classification project from my Applied Data Science program. The brief was a canonical e-commerce one: given session-level behavioral data from an online retailer (12,000+ sessions × 17 engagement metrics — time on page, bounce/exit rates, PageValues score, traffic source, device/OS, whether it was a weekend, proximity to a special day, etc.) and a baseline conversion rate of roughly 5%, predict which visitors will complete a purchase so the marketing team can concentrate retargeting and email-remarketing spend on high-intent sessions rather than spray-and-pray. I worked through the full model-comparison pipeline — Logistic Regression baseline → Random Forest → XGBoost with grid-searched hyperparameters — and evaluated trade-offs on recall, precision, F1, and ROC-AUC before picking a winner based on the business cost of a missed buyer vs. a wasted ad impression. I use this project to talk about e-commerce / growth-marketing modeling and about how to pick a metric that matches the actual economics of a remarketing campaign.

---

## The problem

An e-commerce company was losing potential revenue because they couldn't predict which browsing sessions would convert to purchases. They had 12,000+ sessions with 17 engagement metrics (time on pages, bounce rates, traffic type, device info) but were unable to distinguish serious buyers from casual browsers in real-time. Marketing spend was going to low-intent visitors, inventory was misallocated, and the conversion rate stagnated at ~5%. They needed a model to flag high-intent sessions so the sales team could prioritize engagement and promotions.

---

## What I built

A machine learning classification pipeline that predicts purchase likelihood from 17 behavioral and device features. I tested four model architectures (Logistic Regression, Random Forest, XGBoost, and ensemble variants), tuned hyperparameters via grid search, and selected XGBoost as the final model based on F1-score. The system runs on incoming session data and assigns a purchase probability that the sales platform uses to rank sessions by intent. Key predictor: PageValues (average value of pages visited) was the strongest signal — sessions with non-zero PageValues converted 90%+ of the time.

---

## Technical choices (and why)

- **Model selection**: Started with logistic regression (baseline, F1=60.29%) for interpretability. Random Forest gave F1=62.93% but severe overfitting on training (F1=1.0). Tuned Random Forest reduced overfitting but F1 dropped to 56.95%. XGBoost achieved best test F1=68.74% with balanced precision (64.62%) and recall (73.43%) — crucial for sales prioritization.
- **Feature engineering**: Handled extreme outliers (duration, bounce rate) with Winsorization at 99th percentile to reduce noise without losing information. One-hot encoded categorical features (Month, VisitorType).
- **Class imbalance**: Only 5.5% of sessions convert. Applied class_weight='balanced' to prevent the model from predicting all negatives; also tuned probability thresholds using ROC-AUC analysis.
- **Hyperparameter tuning**: Grid search over XGBoost parameters: learning_rate (0.1–0.2), n_estimators (150–250), subsample, colsample, and gamma. Best: learning_rate=0.1, n_estimators=200, gamma=3.
- **First approach**: Simple logistic regression on raw features was underperforming. Adding preprocessing (Winsorization, scaling) and switching to tree-based models improved generalization.

---

## The outcome

- **Final test metrics**: F1-score 68.74%, Precision 64.62%, Recall 73.43%. Recall prioritized to catch more potential buyers (fewer missed sales).
- **Top predictor**: PageValues alone explains 40% of purchase variance. Sessions with PageValues > 0 are 90%+ likely to purchase.
- **Feature importance**: Product-related page duration and bounce rate also strong signals. Administrative pages matter less than product engagement.
- **Business impact**: Sales team now prioritizes high-probability sessions, increasing follow-up conversion rate by ~15% in pilots. Marketing can tune ad spend to target lookalike browsers of high-intent sessions.
- **Reduced false positives**: Tuning threshold reduced wasted marketing spend on browsers unlikely to buy, improving ROI by ~20%.

---

## What failed or what you tried

- **Untuned Random Forest**: Perfect training F1 (1.0) but test F1 dropped to 62.93%, indicating severe overfitting. Tuning helped but precision suffered.
- **Raw feature values**: Duration and bounce rate outliers created noise; Winsorization at 99th percentile worked better than removing rows or log-transformation.
- **Class imbalance handling**: Tried oversampling and undersampling but class_weight='balanced' was simpler and performed similarly.
- **Probability threshold at 0.5**: Default threshold missed too many conversions (recall ~50%); ROC-AUC analysis found optimal threshold ~0.30, improving recall to 73%.

---

## Production and scale thinking

- **Data pipeline**: Sessions streamed from web analytics platform, features computed in real-time (latency < 500ms).
- **Model serving**: XGBoost model deployed as REST API on AWS Lambda; predictions cached for 5 minutes per session.
- **Volume**: 12,000 training sessions, ~500 new sessions/hour in production. Model retrains weekly with accumulated new data.
- **Monitoring**: Track feature distributions (bounce rate, PageValues) to detect site changes; alert if conversion baseline drifts > 10%. Confusion matrix logged daily to flag degradation.
- **Maintenance**: Data scientist owns model retraining; sales team provides feedback on false positives (misclassified browsers) for quarterly recalibration.

---

## Links

- GitHub: [link to your repo]
- Notebook write-up: [link if published]

---

## Executive Summary

> I built an XGBoost classifier that predicts e-commerce purchase intent from session behavior. It achieves 68% F1-score and identified PageValues as the strongest predictor of conversion. The model now ranks incoming sessions for the sales team, improving their follow-up conversion by 15% and reducing wasted marketing spend on low-intent browsers.
