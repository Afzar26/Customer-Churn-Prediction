# Customer Churn Prediction Using Machine Learning

## Project Overview
Customer churn is a major challenge for subscription-based businesses. This project uses machine learning classification algorithms to predict whether a telecommunications customer is likely to leave the company.

The goal is to identify potential churners and help businesses improve customer retention strategies.

## Problem Statement
To develop a machine learning model that predicts customer churn based on customer demographics, subscription details, services, and billing information.

## Dataset
- Domain: Telecommunications
- Target variable: `Churn`
- Features include customer demographics, tenure, services, contract type, payment method, and billing information.

## Technologies Used
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Imbalanced-learn (SMOTE)
- XGBoost
- Jupyter Notebook

## Project Workflow
1. Data loading and inspection
2. Data cleaning and preprocessing
3. Exploratory Data Analysis
4. Feature preparation
5. Train-test splitting
6. Handling class imbalance
7. Model training and comparison
8. Hyperparameter tuning
9. Final model evaluation

## Machine Learning Models
- Logistic Regression
- Support Vector Machine (SVM)
- K-Nearest Neighbors (KNN)
- Decision Tree
- Random Forest
- XGBoost

## Final Model Performance
The tuned XGBoost model achieved the following results:

| Metric | Score |
|---|---:|
| Accuracy | 74.66% |
| Precision | 51.45% |
| Recall | 80.75% |
| F1-score | 62.85% |
| ROC-AUC | 84.67% |

---

## Key Observation
The tuned XGBoost model achieved 80.75% recall, making it useful for identifying customers who are likely to churn. Recall is particularly important in this project because missing potential churners can result in lost business opportunities.

## Project Files
- `customer_churn_prediction.ipynb` – Data analysis, preprocessing, model training, and evaluation.
- `README.md` – Project documentation.

## Project Visualizations

### 1. Model Performance Comparison
![Model Comparison](images/model_comparison.png)

### 2. Confusion Matrix
![Confusion Matrix](images/confusion_matrix.png)

### 3. ROC Curve
![ROC Curve](images/ROC_AUC_curve.png)

## Conclusion
This project demonstrates how machine learning can support customer retention by identifying customers who may be likely to leave a telecommunications service. The results can help businesses plan targeted retention strategies.

## Author

**Afzar**

- GitHub: [@Afzar26](https://github.com/Afzar26)
- Project: [Customer Churn Prediction](https://github.com/Afzar26/Customer-Churn-Prediction)
