# PowerCo Customer Churn — Case Study Practice

This repository contains an exploratory notebook for customer churn analysis, feature engineering, classification, and a hypothetical retention scenario.

## Data provenance — read before interpreting results
The current notebook generates synthetic demonstration data in code for its client and price tables. It does not load the original PowerCo/Forage case-study datasets. Consequently, every model metric and chart from the notebook describes synthetic data only. The discount scenario uses assumptions; it is not a measured causal effect or verified return on investment.

## Notebook
- [PowerCo churn analysis](BCG_X_PowerCo_ChurnPrediction.ipynb)

## Workflow
1. Generate synthetic customer and price observations.
2. Explore churn distribution, customer attributes, and price trends.
3. Engineer illustrative price-sensitivity and tenure features.
4. Encode categorical variables and prepare a modeling table.
5. Split into stratified training and test sets.
6. Train a Random Forest classifier and inspect classification metrics and feature importance.
7. Demonstrate a hypothetical discount-impact calculation using explicitly assumed inputs.

## Run
Clone the repository, install pandas, NumPy, Matplotlib, Seaborn, and scikit-learn, then run the notebook in Jupyter or Colab.

## Limitations
Do not present the synthetic model score as verified performance on real PowerCo customers. Replace the generated data with authorized case-study data and rerun the analysis before drawing company-specific conclusions.
