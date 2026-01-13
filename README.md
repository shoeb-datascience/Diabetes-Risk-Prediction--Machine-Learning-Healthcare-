Project Title: Diabetes Risk Prediction Using Machine Learning
Problem Statement: 
Diabetes is a chronic metabolic disorder which can lead to the various health issues if not diagnose early. Many individuals remain undiagnosed due to absence of obvious symptoms in the early stages.
The objective of this project is to build a binary classification model that can predicts whether an individual is likely to have diabetes (Yes/No) based on the several clinical attributes like age, BMI, glucose level, blood pressure and insulin level, etc.

Dataset:
Source: PIMA Indians Diabetes Dataset
Records: 768 patients
Features:Pregnancies, Glucose, Blood Pressure, Insulin, BMI, Diabetes Pedigree Function, Age

Target Variable:The target variable Outcome is binary label used for classification, where 1 denotes positive diabetes and 0 denotes negative diabetes.

Approach:
1. Data Cleaning: 
Replaced invalid zero values in Glucose, BMI, Insulin, and Blood Pressure
Handled outliers using IQR capping
Standardized numerical features using StandardScaler
2. Exploratory Data Analysis
Distribution analysis showed higher glucose, BMI, and age in diabetic patients
Correlation analysis identified Glucose as the strongest predictor
Checked class imbalance before modeling
3. Model Building
Trained and compared:
Logistic Regression (baseline), Random Forest, Gradient Boosting
Evaluation metrics:
Accuracy, Precision, Recall (prioritized due to healthcare context), ROC-AUC

Results:
| Model               | Accuracy | Precision | Recall   | ROC-AUC |
| ------------------- | -------- | --------- | -------- | ------- |
| Logistic Regression | 0.74     | 0.60      | **0.76** | 0.82    |
| Random Forest       | 0.76     | 0.70      | 0.56     | 0.83    |
| Gradient Boosting   | 0.75     | 0.67      | 0.59     | 0.82    |

Model Selection: 
Logistic Regression was selected as the final model due to its highest recall, ensuring fewer diabetic patients are missed.

Clinical Relevance:
False negatives are more dangerous than false positives in diabetes screening
High recall ensures early identification of at-risk patients
Glucose and BMI were the most influential predictors
Model can assist in screening and preventive care, not diagnosis
Deployment:
Saved trained model and scaler using joblib
Built a reusable prediction function
Optional Streamlit app for real-time risk prediction
