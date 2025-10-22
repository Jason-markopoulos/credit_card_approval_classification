--------- Overview ---------

This project predicts whether a credit card application will be approved or denied based on applicant characteristics such as income, employment, and credit history.

--------- Objective ---------

Goal: Predict approval outcome (1 = Approved, 0 = Denied)

Problem Type: Binary classification

Dataset Source: UCI Machine Learning Repository – Australian Credit Approval Dataset

Dataset Size: 690 applications × 15 anonymized features

Difficulty: Missing data across both numeric and categorical features

--------- EDA ---------

Target variable (approval) is roughly balanced (55/45) → fair for model training

Numeric features show class separability in pairwise plots

Categorical features (e.g., A9, A10) display strong correlation with approval outcomes

Missing data visualizations guided preprocessing decisions

Example visualizations included in the notebook:

Target distribution (pie chart)

Pairwise numeric relationships (scatter + KDE)

Categorical feature distributions (countplots)

Missing data proportions (barplot)

--------- Preprocessing ---------

Numeric Features

Handled missing data using KNN imputation (k=3)

Standardized with StandardScaler for consistent magnitude

Categorical Features

Added explicit “missing” category for incomplete entries

Transformed via OneHotEncoder into binary indicators

Final dataset:

690 rows × 52 columns after preprocessing

No data leakage (fit preprocessing only on training set)

--------- Data Splitting ---------

60% Training, 20% Validation, 20% Testing

Stratified split preserved 55/45 approval ratio across all sets

--------- Model ---------

Coming Soon!
