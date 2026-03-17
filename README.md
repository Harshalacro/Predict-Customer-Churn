 📊 Customer Churn Prediction (Kaggle Playground S6E3)

This project focuses on predicting customer churn using a structured dataset from a Kaggle Playground competition. The goal is to identify customers who are likely to leave a service based on their usage patterns and account information.

---

## 🚀 Project Overview

Customer churn prediction is a common real-world problem in industries like telecom, banking, and SaaS. In this project, I built an end-to-end machine learning pipeline to:

* Clean and preprocess real-world-like data
* Perform feature engineering
* Train multiple models
* Evaluate using ROC-AUC
* Generate predictions for Kaggle submission

---

## 📂 Dataset

The dataset is provided by Kaggle and contains customer-related features such as:

* Demographics (Gender, SeniorCitizen, etc.)
* Account information (Contract, PaymentMethod)
* Usage patterns (tenure, MonthlyCharges, TotalCharges)
* Target variable: **Churn (Yes/No)**

---

## ⚙️ Approach

### 1. Data Preprocessing

* Handled missing values (notably `TotalCharges`)
* Converted categorical variables to appropriate formats
* Cleaned and transformed target variable

### 2. Feature Engineering

* Created tenure groups
* Calculated average charges per tenure
* Derived service count features
* Added interaction features like charges per service

### 3. Modeling

* **LightGBM** as primary model
* **XGBoost** as secondary model
* Used **Stratified K-Fold (10 folds)** for robust validation

### 4. Ensembling

* Combined predictions from multiple models
* Weighted averaging to improve performance

---

## 📊 Evaluation

* Metric: **ROC-AUC**
* Achieved a competitive score on the Kaggle leaderboard

---

## 📈 Key Insights

* Customers with **shorter tenure** are more likely to churn
* **Month-to-month contracts** show higher churn rates
* Higher **monthly charges** correlate with increased churn

---

## 🛠️ Tech Stack

* Python
* Pandas, NumPy
* Scikit-learn
* LightGBM
* XGBoost
* Matplotlib, Seaborn

---

## 📌 How to Run

1. Clone the repository
2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```
3. Run the notebook or script:

   ```bash
   python main.py
   ```
4. Submission file will be generated as:

   ```
   submission.csv
   ```

---

## 📎 Kaggle Competition

You can find the competition here:
https://www.kaggle.com/competitions/playground-series-s6e3

---

## 💡 Future Improvements

* Advanced feature engineering
* Hyperparameter tuning (Optuna)
* Model stacking
* Better handling of categorical encodings

---

## 🤝 Connect

If you have suggestions or ideas to improve this project, feel free to connect or open an issue.

---

⭐ If you found this useful, consider giving the repo a star!
