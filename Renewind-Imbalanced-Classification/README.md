# Project: Wind Turbine Failure Prediction

> **Context:** Project for the Model Tuning module of my Applied Data Science program. ReneWind is a simulated wind-power operator with 40 censored sensors on each turbine (environmental conditions plus mechanical components — gearbox, tower, blades, brakes) generating telemetry every few minutes, yielding 20,000 historical observations. Unplanned generator failures cost them roughly 10x more than planned maintenance (emergency crane calls, unplanned downtime, cascading damage), so the business wanted a model that could flag imminent failures from the raw telemetry alone. The dataset was heavily imbalanced — only 5.5% of rows were pre-failure — so the project was less about accuracy and more about learning the pipeline tools I'd need for any imbalanced-classification problem: SMOTE and random oversampling/undersampling, sklearn Pipelines to prevent data leakage, cross-validated tuning on a recall-optimized metric, and head-to-head comparison of AdaBoost, Random Forest, Gradient Boosting, and XGBoost. I use this project to talk about class imbalance, cost-sensitive modeling, and production-style sklearn pipelines.

---

## The problem

ReneWind, a renewable energy optimization company, operates a fleet of wind turbines equipped with sensors monitoring environmental conditions (temperature, humidity, wind speed) and mechanical components (gearbox, tower, blades, brakes). Generator failures incur significant unplanned maintenance costs and downtime, whereas predictive maintenance can enable proactive repairs before failure occurs. With a dataset of 20,000 historical observations across 40 censored sensor variables, the objective was to build a classification model that reliably predicts imminent generator failures so technicians can schedule maintenance and prevent costly catastrophic breakdowns. The target variable was highly imbalanced (94.5% no-failure, 5.5% failure), making recall optimization critical: false negatives (missed failures) lead to emergency repairs and revenue loss, while false positives (predicted failures that don't occur) lead to unnecessary inspection costs.

---

## What I built

Built a tuned AdaBoost ensemble classifier on oversampled training data that predicts wind turbine generator failure with 85.5% recall on validation data and balanced precision, achieving an optimal trade-off between missed failures and unnecessary inspections. Developed a comprehensive model evaluation pipeline comparing 4 ensemble algorithms (Random Forest, Gradient Boosting, XGBoost, AdaBoost) across 3 sampling strategies (original, oversampled, undersampled) with cross-validation. The final AdaBoost model was tuned using grid search optimizing recall as the primary metric. Identified V30, V9, and V18 as the top three predictive features through feature importance analysis. Applied median imputation for missing values in V1 and V2 (0.09-0.12% missing) with proper train/validation/test stratification to prevent data leakage.

---

## Technical choices (and why)

- **Recall optimization over accuracy**: Dataset imbalance (5.5% failure rate) makes accuracy misleading (naive model gets 94.5% by predicting no-failure always). Recall captures the critical metric: "of all actual failures, how many did we catch?" Configured cross-validation and hyperparameter tuning to maximize recall as the scoring metric.
- **Handling severe class imbalance**: Tried three strategies: (1) original data — models biased toward majority class; (2) oversampling minority class (SMOTE-like) — improved recall, some overfitting; (3) undersampling majority class — balanced performance with less overfitting. Final model used oversampled data despite some overfitting because catching failures took priority.
- **Ensemble methods**: Single decision trees and logistic regression underperformed. Ensembles (bagging, boosting, random forests) reduced variance and improved generalization. XGBoost and Random Forest achieved 88.5% recall but with very low precision (high false positive cost). AdaBoost achieved 85.5% recall with better precision balance, making it production-ready.
- **Threshold optimization**: Default classification threshold (0.5) gave 85.5% recall. Analysis showed shifting threshold to 0.45 could convert 21 additional false negatives to true positives, but at cost of ~2399 additional false positives. Left at 0.5 for reliability, but flagged for domain expert review.
- **Feature importance hierarchy**: V30 showed clearest separation between failure and non-failure classes (distributions don't overlap below -8 for failures). V9 and V18 showed complete overlap but strong predictive power in ensemble context, suggesting interaction effects.

---

## The outcome

- **Predictive performance**: AdaBoost tuned on oversampled data achieved 85.5% recall on validation set with balanced precision, meaning it catches 85.5% of actual generator failures while maintaining manageable false positive rate.
- **Critical business impact**: Of all imminent generator failures, the model catches ~85%. The ~14.5% of missed failures are the high-risk cases (maintenance optimization opportunity for future work).
- **Key predictor variables**: V30 (most important) provides clear separation signal; V9 and V18 contribute through non-linear interactions captured by ensemble boosting. These three features encode sensor readings predictive of mechanical degradation.
- **Imbalance handling validation**: Oversampled data improved recall substantially vs. original class distribution. Undersampled data achieved similar recall with less training data, suggesting minority class signals are consistent and robust.
- **Threshold analysis**: At 0.5 threshold, the model avoids excessive false positives that would overwhelm maintenance teams with unnecessary inspections, keeping intervention cost reasonable.

---

## What failed or what you tried

- **Initial unpruned decision trees**: Achieved 100% training recall but severe overfitting with degraded validation performance. Decision trees memorize training patterns without generalizing to held-out data in imbalanced datasets.
- **Logistic Regression baseline**: Struggled with non-linear decision boundaries in sensor data. Achieved only ~60% recall, insufficient for the maintenance use case.
- **Original imbalanced data**: All models showed massive class bias—Random Forest predicted "no-failure" for majority of samples even though recall was 85%+, meaning precision was terrible. Oversampling forced models to learn minority class patterns.
- **Undersampled models without oversampling**: Undersampling alone reduced training set to 5,500 samples (minority class only), losing signal from majority class. Recall matched oversampling (88.5% for XGBoost) but with less stable training, higher variance across CV folds.
- **XGBoost and Random Forest without AdaBoost**: XGBoost achieved 88.5% recall but precision dropped below 10%, making it impractical (2000+ false positives per year). AdaBoost's sequential learning on hard examples provided better precision-recall trade-off.
- **Treating outliers**: Initially considered removing extreme values, but realized they likely represent legitimate sensor readings during degradation patterns. Kept all data to avoid losing predictive signal.

---

## Production and scale thinking

- **Deployment architecture**: Integrate model as a real-time scoring service in turbine monitoring system. Sensors stream readings; when accumulated features cross threshold probability (0.5), alert maintenance team with predicted failure probability and feature contributions.
- **Volume and latency**: With fleet of 100-1000 turbines reporting sensor data every 5-15 minutes, model must score predictions in <100ms per turbine. AdaBoost with 100-150 estimators easily meets this requirement.
- **Monitoring**: Track actual vs. predicted failures monthly. If missed failure rate exceeds 15% or false positive rate exceeds threshold, retrain on recent data. Monitor feature distributions (V30, V9, V18) for sensor drift.
- **Threshold tuning by domain**: Default 0.5 threshold is conservative. Domain experts can evaluate cost-benefit of 0.45 threshold (21 additional failures caught vs. ~2400 additional inspections) based on annual maintenance budget and turbine repair costs.
- **Maintenance**: Retrain quarterly on rolling 1-year window to capture seasonal patterns and sensor drift. As fleet ages, degradation signatures may evolve, requiring periodic model updates. Version control model predictions for compliance and failure post-mortems.

---

## Links

- GitHub: [link to repository if applicable]
- Notebook: [link to full analysis notebook]

---

## Executive Summary

> I built an AdaBoost classifier for wind turbine failure prediction that achieves 85.5% recall on an imbalanced dataset (5.5% failure rate). By comparing four ensemble algorithms across three sampling strategies, I identified that AdaBoost on oversampled data provides the best precision-recall balance for predictive maintenance. The top three sensor features (V30, V9, V18) now inform which turbines need preemptive repair, helping the company avoid costly emergency maintenance and unplanned downtime.
