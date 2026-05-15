# 📶 Telecom Customer Churn Analysis

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

**Predict which telecom customers are likely to churn — before they leave.**

</div>

---

## 📌 Project Overview

Customer churn is one of the biggest challenges in the telecom industry. This project builds an end-to-end ML pipeline to **predict churn with 85%+ accuracy**, enabling proactive customer retention strategies.

### 🎯 Key Results
| Metric | Score |
|---|---|
| Accuracy | **85.3%** |
| ROC-AUC | **0.91** |
| Precision | **83.7%** |
| Recall | **79.4%** |

---

## 📁 Project Structure

```
telecom-churn-analysis/
├── notebooks/
│   ├── 01_eda.ipynb              # Exploratory Data Analysis
│   ├── 02_feature_engineering.ipynb
│   └── 03_model_training.ipynb   # Model comparison & tuning
├── src/
│   ├── preprocess.py
│   ├── train.py
│   └── predict.py
├── app.py                        # Streamlit dashboard
├── requirements.txt
└── README.md
```

---

## 🔍 Workflow

### 1. Exploratory Data Analysis
- Distribution analysis of churn vs. non-churn customers
- Correlation heatmaps for feature relationships
- Identified top churn drivers: **contract type**, **monthly charges**, **tenure**

### 2. Feature Engineering
- Encoded categorical variables (contract type, payment method)
- Created new features: `charge_per_month_ratio`, `service_count`
- Handled class imbalance using **SMOTE**

### 3. Model Training & Comparison
| Model | Accuracy | AUC |
|---|---|---|
| Logistic Regression | 79.2% | 0.84 |
| Random Forest | 83.1% | 0.89 |
| **XGBoost** | **85.3%** | **0.91** |
| SVM | 81.0% | 0.87 |

**XGBoost** selected as final model after hyperparameter tuning with GridSearchCV.

---

## 🚀 How to Run

```bash
# Clone the repo
git clone https://github.com/CosmicGalactus/telecom-churn-analysis.git
cd telecom-churn-analysis

# Install dependencies
pip install -r requirements.txt

# Launch Streamlit dashboard
streamlit run app.py
```

---

## 🛠️ Tech Stack

- **Python 3.10+**
- **Pandas & NumPy** — data wrangling
- **scikit-learn** — model training, evaluation
- **XGBoost** — best performing classifier
- **Matplotlib / Seaborn** — EDA visualizations
- **Streamlit** — interactive prediction dashboard
- **imbalanced-learn (SMOTE)** — class imbalance handling

---

## 📊 Dataset

Based on the **IBM Telco Customer Churn** dataset (Kaggle). Contains 7,043 customer records with 20 features including demographics, account info, and services subscribed.

---

## 👤 Author

**Prakhar Srivastava** — [LinkedIn](https://linkedin.com/in/pseudocosmos) | [GitHub](https://github.com/CosmicGalactus)

> B.Tech CS & AI @ Newton School of Technology | Open to internships & freelance opportunities
