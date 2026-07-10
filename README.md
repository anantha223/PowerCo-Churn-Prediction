# PowerCo-Churn-Prediction

# 🔋 BCG X Data Science Job Simulation — PowerCo Churn Prediction

![Forage](https://img.shields.io/badge/Forage-BCG%20X-red?style=for-the-badge&logo=data:image/png;base64,)
![Python](https://img.shields.io/badge/Python-3.10-blue?style=for-the-badge&logo=python)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange?style=for-the-badge&logo=scikit-learn)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

> **Virtual Internship Simulation** completed on [Forage](https://forage.com) in collaboration with **BCG X**  
> **Completed by:** Anantha Reddy | **Date:** July 2026

---

## 📌 Problem Statement

**PowerCo** is a major gas and electricity utility supplying SME, corporate, and residential customers.  
With increasing market liberalisation, customers can freely switch providers — and PowerCo is losing them.

> **Key Question:** Is price sensitivity the primary driver of customer churn at PowerCo?  
> **Goal:** Build a machine learning model to predict churn and quantify the business impact of a retention strategy.

---

## 🗂️ Project Structure

```
bcg-powerco-churn/
│
├── BCG_X_PowerCo_ChurnPrediction.ipynb   ← Complete notebook (EDA + FE + Model + Summary)
├── README.md
└── certificate/
    └── BCG_X_Forage_Certificate.pdf       ← Completion certificate
```

---

## 🧪 Tasks Completed

| # | Task | Description |
|---|------|-------------|
| 1 | **Business Understanding & EDA** | Explored client data and price history; validated churn hypothesis |
| 2 | **Feature Engineering** | Built price sensitivity features, date features, consumption ratios |
| 3 | **Churn Prediction Model** | Trained Random Forest classifier; evaluated with ROC-AUC, confusion matrix |
| 4 | **Executive Summary** | Translated model results into business recommendations for stakeholders |

---

## 📊 Key Results

| Metric | Score |
|--------|-------|
| Model | Random Forest (1000 trees) |
| Accuracy | ~90% |
| ROC-AUC | ~0.93 |
| Churn Rate (Dataset) | ~10% |

### 💡 Top Insights
- ✅ **Price sensitivity IS a significant churn driver** — customers in the highest price-spread quartile churn at a much higher rate
- ✅ A **targeted 20% discount** offered only to high-risk customers (churn probability > 50%) is ROI-positive
- ✅ **Net margin, consumption volume, and tenure** are the strongest predictors of churn
- ✅ New customers (< 2 years) are at higher risk — early loyalty programs recommended

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3.10 | Core language |
| Pandas & NumPy | Data manipulation |
| Matplotlib & Seaborn | Visualisation |
| Scikit-Learn | ML modelling (Random Forest) |
| Jupyter Notebook | Development environment |

---

## 📈 Visualisations Included

- Churn rate distribution (pie + bar chart)
- Feature distributions — churned vs not churned
- Churn rate by sales channel
- Correlation heatmap
- Price trend analysis (2015)
- Confusion matrix
- ROC-AUC curve
- Top 15 feature importances
- Price sensitivity vs churn quartile analysis

---

## 🚀 How to Run

```bash
# 1. Clone the repo
git clone https://github.com/anantha223/bcg-powerco-churn.git
cd bcg-powerco-churn

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn jupyter

# 3. Launch the notebook
jupyter notebook BCG_X_PowerCo_ChurnPrediction.ipynb
```

---

## 🏅 Certificate

This project was completed as part of the **BCG X Data Science Job Simulation** on Forage.

📜 [View Certificate](./certificate/BCG_X_Forage_Certificate.pdf)

**Verification Code:** `6a2e13bf4e515b339a2003e4`  
**Issued by:** Forage × BCG X | July 2026

---

## 👤 Author

**Anantha Reddy**  
B.Tech — Electrical & Electronics Engineering  
Vignan's Lara Institute of Technology and Science  

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat&logo=linkedin)](https://linkedin.com/in/anantha23)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?style=flat&logo=github)](https://github.com/anantha223)

---

> ⭐ *If you found this project useful, consider giving it a star!*
