# 📝 README – Titanic Survival EDA Report

## 📌 Project Title

**Exploratory Data Analysis on Titanic Survival Dataset**

---

## 📁 Project Description

This project performs a comprehensive **Exploratory Data Analysis (EDA)** on the Titanic dataset to uncover patterns and insights related to passenger survival. The goal is to use statistical and visual exploration to identify which features most influenced whether a passenger survived the disaster.

---

## 🎯 Objectives

* Understand the structure and quality of the Titanic dataset
* Analyze distributions of key features (age, sex, class, fare, etc.)
* Investigate relationships between features and the target (`Survived`)
* Identify key predictors of survival for future modeling
* Create a clear and insightful PDF report with visuals and commentary

---

## 📦 Files Included

| File Name                                | Description                                        |
| -----------------------------------------| -------------------------------------------------- |
| `Titanic_EDA_Report.ipynb`               | Jupyter/Colab notebook containing full EDA         |
| `Titanic_EDA_Report.ipynb - Colab.pdf`   | PDF export of the notebook (for presentation)      |
| `Titanic_EDA_Report.pdf`                 | PDF Report (Made using Word)                       |
| `README.md`                              | This file — project overview and instructions      |
| `train.csv`                              | Dataset used for EDA (from Kaggle Titanic dataset) |
| `test.csv`                               | Dataset used for EDA (from Kaggle Titanic dataset) |
| `gender_submission.csv`                  | Dataset used for EDA (from Kaggle Titanic dataset) |
---

## 🧰 Tools & Libraries Used

* Python 3.x
* **Pandas**: Data manipulation
* **NumPy**: Numerical analysis
* **Matplotlib**: Plotting
* **Seaborn**: Statistical visualization
* **Google Colab**: Development environment

---

## 📊 Key Insights from the EDA

* **Sex** was the strongest predictor of survival: ~75% of females survived vs ~19% of males.
* **Passenger class (Pclass)** had a major impact: 1st class had highest survival rate (~63%).
* **Fare** and **Age** influenced survival positively.
* Passengers from **Cherbourg** had higher survival rates (likely linked to class).
* **Cabin** feature had too many missing values to be reliable.

---

## 📄 How to Use the Report

### 🔹 View the PDF:

Open `Titanic_EDA_Report.pdf` to read the full findings with visuals and commentary.

### 🔹 Run the Notebook:

1. Open `Titanic_EDA_Report.ipynb` in Google Colab or Jupyter Notebook.
2. Upload `train.csv` when prompted (or mount from your drive).
3. Run all cells to generate the analysis.

---

## ✅ How to Export as PDF from Colab

1. Open the notebook in Colab
2. Go to: `File → Print → Save as PDF`
3. Choose layout and click Save

---
## 🔗 Open Notebook in Google Colab
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1gHdO4ExOptuGv3j95ao0euGx_IjSIqaB?usp=sharing)

---

## 🤝 Credits

* Dataset Source: [Kaggle - Titanic: Machine Learning from Disaster](https://www.kaggle.com/competitions/titanic)
* Author: *Harikishan S.P*
* Email: hk9070689@gmail.com
* Date: September 29, 2025

---

## 🏁 Next Steps

* Build a predictive model using the key features found
* Experiment with feature engineering (e.g., combining SibSp and Parch into FamilySize)
* Handle missing values with advanced imputation techniques

---


