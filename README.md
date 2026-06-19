# Heart Failure Mortality Prediction using Machine Learning and Explainable AI

## Overview

This project focuses on predicting the mortality risk of heart failure patients using Machine Learning (ML) and Explainable Artificial Intelligence (XAI) techniques. The objective is to assist in identifying high-risk patients by leveraging clinical records and predictive analytics.

The project includes data preprocessing, exploratory data analysis (EDA), class imbalance handling using SMOTE, model development using Support Vector Machine (SVM) and Artificial Neural Network (ANN), and model interpretability using SHAP and LIME.

---

## Dataset

**Dataset:** Heart Failure Clinical Records Dataset

* Number of Patients: 299
* Features: 12 Clinical Attributes
* Target Variable: `DEATH_EVENT`

  * 0 = Survived
  * 1 = Deceased

### Key Features

* Age
* Anaemia
* Creatinine Phosphokinase
* Diabetes
* Ejection Fraction
* High Blood Pressure
* Platelets
* Serum Creatinine
* Serum Sodium
* Sex
* Smoking
* Follow-up Time

---

## Project Workflow

1. Data Collection and Loading
2. Exploratory Data Analysis (EDA)
3. Data Preprocessing
4. Feature Scaling using StandardScaler
5. Class Balancing using SMOTE
6. Train-Test Split
7. SVM Model Development and Hyperparameter Tuning
8. ANN Model Development
9. Model Evaluation
10. Explainable AI using SHAP and LIME

---

## Technologies Used

### Programming Language

* Python

### Libraries

* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn
* TensorFlow / Keras
* Imbalanced-learn (SMOTE)
* SHAP
* LIME

---

## Exploratory Data Analysis

The following analyses were performed:

* Target variable distribution analysis
* Correlation heatmap
* Pairwise feature relationships
* Feature-wise box plots
* Statistical summary of clinical variables

---

## Data Preprocessing

### Feature Scaling

StandardScaler was used to normalize numerical features and improve model performance.

### Class Imbalance Handling

SMOTE (Synthetic Minority Oversampling Technique) was applied to balance the dataset and improve minority-class prediction capability.

---

## Machine Learning Models

### 1. Support Vector Machine (SVM)

* Kernel: RBF
* Hyperparameter Tuning: GridSearchCV
* Probability Estimation Enabled

#### Performance

| Metric    | Score  |
| --------- | ------ |
| Accuracy  | 86.89% |
| Precision | 82.61% |
| Recall    | 93.44% |
| F1-Score  | 87.69% |

---

### 2. Artificial Neural Network (ANN)

Architecture:

* Dense Layer (16 Neurons, ReLU)
* Batch Normalization
* Dropout (0.2)
* Dense Layer (8 Neurons, ReLU)
* Output Layer (Sigmoid)

Early Stopping was used to prevent overfitting.

#### Performance

| Metric    | Score  |
| --------- | ------ |
| Accuracy  | 80.33% |
| Precision | 80.33% |
| Recall    | 80.33% |
| F1-Score  | 80.33% |

---

## Explainable AI (XAI)

### SHAP (SHapley Additive exPlanations)

SHAP was used to:

* Measure feature importance
* Understand global model behavior
* Analyze the impact of clinical variables on mortality prediction

### LIME (Local Interpretable Model-Agnostic Explanations)

LIME was used to:

* Explain individual patient predictions
* Identify features influencing specific model decisions
* Improve model transparency and interpretability

---

## Key Findings

* The SVM model outperformed the ANN model across all evaluation metrics.
* Recall of 93.44% indicates strong capability in identifying high-risk patients.
* Clinical variables such as serum creatinine, ejection fraction, age, and follow-up time were found to be significant predictors of mortality.
* Explainable AI techniques enhanced trust and interpretability of model predictions.

---

## Results Summary

| Model | Accuracy | Precision | Recall | F1-Score |
| ----- | -------- | --------- | ------ | -------- |
| SVM   | 86.89%   | 82.61%    | 93.44% | 87.69%   |
| ANN   | 80.33%   | 80.33%    | 80.33% | 80.33%   |

---


