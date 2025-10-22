Predicting Low Food Inspection Scores in San Francisco

Project Overview：

This project applies data science methods to predict low restaurant inspection scores in San Francisco (scores below 85).
The goal is to support data-driven prioritization for public health inspections — helping inspectors focus on higher-risk restaurants more efficiently.

Dataset：

Source: San Francisco Health Department (2016–2019)

Rows: 53,973 inspections

Features: ~20 columns including restaurant info, location, inspection type, score, and risk category

Unit of Analysis: Each row represents one inspection record (restaurants may appear multiple times)

Problem Definition：

A binary classification task
Predict whether an inspection will result in a Low Score (<85).

Challenges include:

Missing values (GPS, score, violations)

Class imbalance (low scores ≈ 36%)

Temporal drift (yearly changes in inspection outcomes)

Non-IID panel data (same restaurant inspected multiple times)

Data Splitting & Preprocessing：

Split strategy: Time-based (Train: 2016–2017; Test: 2018–2019)
→ prevents data leakage from future to past

Numeric features: median imputation + standard scaling

Categorical features: most-frequent imputation + one-hot encoding

Datetime: used only for splitting (not fed to model)

Final dimensions:

4 raw input columns → 19 processed model features

19,787 training samples, 34,186 testing samples

📈 Modeling & Evaluation

Baseline model: Logistic Regression

Metrics:

Accuracy: 0.764

Precision: 0.616

Recall: 0.237

F1-score: 0.343

Insight:
High accuracy but low recall — the model misses many low-score inspections.
Future improvements will focus on recall, using class-weighting, resampling (e.g., SMOTE), and adding time/space-aware features.

Key EDA Insights

Score Distribution: Most scores are 85–95, but 36% are below 85 → clear low-score tail.

Yearly Trends: Low-score rate fluctuates (24–28%) → temporal drift across years.

Risk Imbalance: High-risk category is a minority → accuracy alone can be misleading.

Future Steps:

Experiment with advanced models (Random Forest, XGBoost, or LightGBM)

Handle class imbalance using resampling or weighted loss

Incorporate temporal and spatial features for improved stability

Author

Zhengyuan He
University Project | October 2025
GitHub: mikehe77