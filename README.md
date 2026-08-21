# Credit Card Fraud Detection

A machine-learning classifier that detects fraudulent credit-card transactions on the
ULB dataset (284,807 transactions, only 0.17% fraud). Handles severe class imbalance
and compares multiple models.

## Results

| Model | Recall | Precision | F1 |
|-------|--------|-----------|-----|
| Logistic Regression (baseline) | 0.64 | 0.83 | 0.72 |
| Logistic Regression (balanced) | 0.92 | 0.06 | 0.11 |
| Random Forest (balanced)       | 0.76 | 0.96 | 0.85 |

**Best model:** Random Forest — catches 76% of fraud at 96% precision (F1 0.85).

## Key takeaway
On imbalanced data, accuracy is misleading (99.9% is trivial). Precision and recall
reveal the real performance. Random Forest gave the best precision/recall balance.

## Tech
Python · pandas · scikit-learn
