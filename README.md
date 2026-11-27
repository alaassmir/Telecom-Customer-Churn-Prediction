# Telecom Customer Churn Prediction

## Project Overview
This project aims to predict customer churn in a telecommunications company using Machine Learning classification algorithms.

The goal is to identify customers who are likely to leave the company and help the business take proactive actions to improve customer retention.

## Business Problem
Customer churn is a major challenge for telecom companies. Losing customers affects revenue and business growth.

By analyzing customer behavior and usage patterns, machine learning models can help predict which customers are at risk of leaving.

## Dataset
The dataset contains customer information, including:

- Call Failure
- Complaints
- Subscription Length
- Charge Amount
- Seconds of Use
- Frequency of Use
- Frequency of SMS
- Distinct Called Numbers
- Age
- Customer Value
- Churn (Target Variable)

**Target Variable:** `Churn`
- `0`: Customer Stayed
- `1`: Customer Churned

## Tools & Technologies
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Machine Learning

## Project Workflow

### 1. Data Cleaning
- Checked missing values.
- Removed duplicate records.
- Prepared the dataset for analysis.

### 2. Exploratory Data Analysis (EDA)
- Analyzed customer churn distribution.
- Explored the relationship between customer complaints and churn.
- Studied customer usage patterns.
- Analyzed correlations between features.

### 3. Feature Engineering
- Separated features and target variable.
- Applied One-Hot Encoding to categorical features.
- Split the dataset into training and testing sets.
- Applied feature scaling where required.

### 4. Machine Learning Models
The following classification algorithms were trained and evaluated:

- Logistic Regression
- Decision Tree
- Random Forest
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)

### 5. Model Evaluation
Models were evaluated using:
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC

## Model Performance

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Random Forest | 96.03% | 89.36% | 84.85% | 87.05% |
| KNN | 95.24% | 86.32% | 82.83% | 84.54% |
| Decision Tree | 94.29% | 81.19% | 82.83% | 82.00% |
| SVM | 85.87% | 52.81% | 94.95% | 67.87% |
| Logistic Regression | 83.49% | 48.59% | 86.87% | 62.32% |

### Final Model
Random Forest achieved the best overall F1-score among the tested models.

After excluding the `Status` feature, the model achieved:

- Accuracy: 95%
- Precision: 87%
- Recall: 81%
- F1-Score: 84%

The final model was evaluated without using the Status feature.

## Business Recommendations
Based on the analysis, the following actions can help reduce customer churn:

1. Contact customers who frequently submit complaints.
2. Offer special packages to customers with low service usage.
3. Provide attractive offers to new customers.
4. Identify high-risk customers early.
5. Create personalized retention campaigns.

## Conclusion
This project demonstrates how Machine Learning can help telecom companies predict customer churn.

Random Forest achieved the best overall performance among the tested models. The final model can support customer retention strategies by identifying customers who may be at risk of leaving.

## Project Files
- `Telecom_Customer_Churn.ipynb` — Complete analysis and machine learning workflow.
- `README.md` — Project documentation.
- `Dataset` — Add the dataset file or its original source link here.

## Author
**Alaa Samir Gaber**

GitHub: https://github.com/alaassmir

LinkedIn: https://www.linkedin.com/in/alaa-samir1/
