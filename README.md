# Stopping the 300-Day Exit

Churn analysis and retention proposal for a US wireless carrier, built for the GCI World 2026 final assignment (Matsuo-Iwasawa Lab, UTokyo).

**Author:** Muhammad Zaky Taj Aldien

## Overview

100,000 customers, 100 fields (usage, billing, handset, plan, household), labeled by whether they left 31 to 60 days after the observation date. Goal: find who will leave and whether a retention offer pays off.

## Key Findings

- Churn is about 40% when the handset is 300 days old or less, and about 56% above that.
- Tenure of 11 to 12 months is a second churn peak.
- LightGBM with 8 engineered features reaches ROC-AUC 0.70 and accuracy 0.64. The riskiest 10% of customers churn at about 80%, against a 50% average.

## Proposal

Each month, send a low-cost digital upgrade offer to the riskiest 6% of customers before they hit the 300-day mark, with a random holdout group to measure the effect. Base case: +$19k a year per 100,000 customers (range -$3k to +$737k), so an 8-week pilot comes first.

## Approach

Data audit and cleaning, EDA, feature engineering, comparison of five models (dummy, logistic regression, random forest, XGBoost, LightGBM), then a profit simulation re-weighted to 2% real monthly churn.

## Files

- `ZakyAldien.ipynb`: analysis notebook
- `ZakyAldien.pdf`: final presentation slides

The dataset comes from the GCI World 2026 course materials and is not included.

## Tech Stack

Python, Jupyter, pandas, scikit-learn, XGBoost, LightGBM, matplotlib.
# Telco_Churn_Retention_GCI_World_2026
