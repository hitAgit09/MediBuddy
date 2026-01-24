📘 *MediBuddy Insurance EDA & Prediction Project*

📌 Project Type

Exploratory Data Analysis (EDA) + Machine Learning (Regression)

📝 Description

This project analyzes MediBuddy insurance data to understand how demographic, health, and lifestyle factors influence insurance charges. The analysis includes data cleaning, exploratory data analysis, business insights, and predictive modeling to estimate insurance charges using machine learning.

The goal of this project is to support data-driven insurance pricing, risk assessment, and policy design decisions using customer data.

🧾 Dataset Overview

The project is based on two datasets:

Medical Dataset:
Contains medical and policy-related attributes such as age, BMI, and insurance charges collected from pre-health checkups.

Personal Details Dataset:
Includes personal and lifestyle details such as gender, smoking status, number of dependents, and geographic region.

Both datasets were merged using a common policy identifier to create a single consolidated dataset for analysis.

🛠 Tools Used

Python

Pandas

NumPy

Matplotlib

Seaborn

Scikit-learn

Google Colab

🔍 Project Scope

Dataset understanding

Data cleaning and wrangling

Exploratory Data Analysis (EDA)

Business insights

Predictive modeling

Model validation and tuning

Feature importance analysis

📊 Exploratory Data Analysis (EDA)

EDA was performed to answer key business questions related to insurance pricing and policy decisions.

Key EDA Insights

Gender does not significantly impact insurance charges.

Smoking status is a major factor influencing insurance costs.

Higher BMI values are associated with higher insurance charges.

Insurance charges increase with age.

Customers with more dependents tend to incur higher insurance costs.

Insurance charges vary across geographic regions.

Individuals with normal BMI show lower insurance charges and can be offered discounts.

🎯 Business Objective

The business objective is to identify key demographic, health, and lifestyle factors influencing insurance charges and use these insights to design fair, risk-based insurance policies.

🤖 Model Training – Insurance Charges Prediction
Objective

The objective of the model training phase is to predict insurance charges (in INR) using customer demographic, health, and lifestyle features and to identify the most important factors influencing insurance costs.

Models Implemented
1. Linear Regression (Baseline Model)

A Linear Regression model was trained as a baseline to establish a reference performance level for predicting insurance charges.

Evaluation Metrics Used:

Mean Absolute Error (MAE)

Root Mean Squared Error (RMSE)

R² Score

2. Random Forest Regressor

A Random Forest Regressor was trained to capture non-linear relationships between features and insurance charges.

Why Random Forest?

Handles non-linear patterns effectively

Reduces overfitting through ensemble learning

Provides feature importance for business insights

Model Validation

Cross-validation was performed using 5-fold validation to evaluate model stability and generalization performance.

Technique Used:

cross_val_score with R² scoring

Hyperparameter Tuning

Hyperparameters of the Random Forest model were optimized using GridSearchCV to improve prediction accuracy.

Parameters Tuned:

Number of trees (n_estimators)

Maximum depth (max_depth)

Minimum samples split (min_samples_split)

Minimum samples leaf (min_samples_leaf)

Best Model Selection

The hyperparameter-tuned Random Forest model achieved the best performance based on R² score and RMSE and was selected as the final prediction model.

Feature Importance

Feature importance analysis was performed to understand which variables contribute most to predicting insurance charges.

Top Predictors Identified:

Smoking status

BMI

Age

Number of dependents

Key Insights from Model Training

- Random Forest significantly outperformed Linear Regression, indicating the presence of non-linear relationships.

- Smoking status emerged as the strongest predictor of insurance charges.

- BMI and age were among the top predictors, confirming the impact of health factors.

- Cross-validation confirmed that the model generalizes well and is not overfitting.

- Hyperparameter tuning improved overall model performance.

🧠 Conclusion

This project demonstrates how exploratory data analysis and machine learning can support informed insurance policy decisions.

The analysis identified smoking status, BMI, age, number of dependents, and geographic location as major factors influencing insurance charges, while gender showed minimal impact.

The hyperparameter-tuned Random Forest model achieved the best performance in predicting insurance charges, with smoking status, BMI, and age emerging as the strongest predictors.

These insights can help MediBuddy optimize insurance pricing, improve risk assessment, and introduce health-based incentives to reduce long-term claim costs.
