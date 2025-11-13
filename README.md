
> Capstone Project | Team Dynamos

🩺 Healthcare: Predicting Heart Disease Risk

📘 Overview

Heart disease remains one of the leading causes of death worldwide. This project leverages machine learning to predict whether a patient is at risk of heart disease based on clinical and lifestyle factors.

🎯 Objectives

Perform Exploratory Data Analysis (EDA) to uncover key risk factors.

Build and evaluate classification models to predict heart disease presence.

Compare model performance and interpret important features influencing risk.


🧩 Dataset

Source: Kaggle – Heart Disease Dataset

Original size: 1025 rows × 14 columns

After cleaning: 302 rows (723 duplicate rows removed)

Key features: age, sex, cp (chest pain type), chol (cholesterol), thalach (max heart rate), etc.

Target variable: target → 1 = heart disease, 0 = no heart disease


⚙️ Workflow

1. Data Cleaning – handled duplicates and missing values.


2. Exploratory Data Analysis (EDA) – visualized relationships between risk factors and outcomes.


3. Feature Engineering – separated categorical and numerical features for preprocessing.


4. Model Building – trained classification algorithms (e.g., Logistic Regression, Decision Tree, Random Forest, etc.).


5. Evaluation – assessed performance using accuracy, precision, recall, and confusion matrix.



📊 Key Insights

Higher cholesterol and chest pain type were among the strongest predictors of heart disease.

Certain non-invasive features alone can yield accurate early predictions.


🛠️ Technologies Used

Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn

Jupyter Notebook for analysis and visualization


🚀 Results

The final model achieved strong predictive performance and provided interpretable insights into the primary factors influencing heart disease risk.

🧠 This project was completed as our Capstone Project for TechCrush Cohort 3 – Data Science Program.
