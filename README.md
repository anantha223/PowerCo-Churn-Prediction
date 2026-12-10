# PowerCo Customer Churn — BCG X Job Simulation Study

This repository contains a notebook exploring customer churn analysis, feature engineering, classification, and a retention-impact scenario.

## Important dataset note

The current notebook **generates synthetic demonstration data in code** for `client_data` and `price_data`. It does not load the original BCG/Forage PowerCo client and price datasets. Therefore, the notebook's model metrics and generated charts describe the synthetic data only and must not be presented as verified results on real PowerCo customers.

The notebook can be used to understand the workflow and practice the analysis steps. To reproduce a real case-study analysis, replace the synthetic data-generation cells with the authorized original case-study data and rerun the complete workflow.

## Notebook

- [PowerCo churn analysis notebook](BCG_X_PowerCo_ChurnPrediction.ipynb)

## Workflow in the notebook

1. Generate synthetic client and monthly price data for demonstration.
2. Explore churn distribution, customer attributes, channels, and price trends.
3. Engineer price-sensitivity, tenure, and consumption-ratio features.
4. Encode categorical variables and prepare the modeling table.
5. Split data into stratified training and test sets.
6. Train a Random Forest classifier and inspect accuracy, ROC-AUC, classification report, confusion matrix, and feature importance.
7. Demonstrate a hypothetical discount-impact calculation using explicitly assumed retention and revenue values.

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, Jupyter Notebook.

## Run

Clone the repository, install the libraries listed above, and open `BCG_X_PowerCo_ChurnPrediction.ipynb` in Jupyter or Google Colab.

## Interpretation and limitations

- Synthetic labels and generated features do not establish real-world churn drivers.
- Any accuracy or ROC-AUC produced by this notebook applies only to its generated data.
- The discount scenario uses assumptions; it is not a measured causal effect or verified ROI.
- Do not claim that price sensitivity is a confirmed driver for PowerCo based on the synthetic notebook alone.

## Author

Anantha Reddy Gorla  
[LinkedIn](https://linkedin.com/in/anantha23) · [GitHub](https://github.com/anantha223)
