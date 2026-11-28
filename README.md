# Customer Churn Prediction and Customer Analytics using Machine Learning
## Project Overview
This project explores the application of machine learning techniques to customer analytics using an e-commerce customer behaviour dataset containing **50,000 records and 25 variables.**
The primary objective is to identify customers who are likely to leave an e-commerce platform, understand their purchasing behaviour, estimate their Customer Lifetime Value (CLV), and identify meaningful customer segments.

The project follows the **CRISP-DM methodology** and implements three major machine learning approaches:

# 1. Customer Churn Prediction – Classification

Developed and compared four classification models to predict whether a customer is likely to churn:
- Logistic Regression
- Random Forest
- Support Vector Machine (SVM)
- K-Nearest Neighbors (KNN)

Applied data preprocessing, feature engineering, feature scaling, SMOTE for class imbalance handling, and hyperparameter optimisation.
Models were evaluated using:
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Confusion Matrix

Best-performing model: Tuned Random Forest achieved **91.70% accuracy, 92.25% precision, 77.82% recall, and 84.42% F1-score.**

# 2. Customer Lifetime Value Prediction – Regression

Developed regression models to estimate customer lifetime value and understand the factors influencing long-term customer spending.

Algorithms implemented:
- Linear Regression
- Ridge Regression
- Lasso Regression
- Random Forest Regressor

Models were evaluated using 
- MAE, MSE, RMSE, and R².

Best-performing model: Random Forest Regressor achieved an **R² score of 0.9323.**

# 3. Customer Segmentation – Clustering

Applied unsupervised learning techniques to identify customer groups based on behavioural patterns, engagement, purchasing activity, and customer value.

Algorithms implemented:
- K-Means Clustering
- DBSCAN
- Hierarchical Clustering (Agglomerative)

Evaluated clustering performance using 
- Silhouette Score and Davies-Bouldin Index.

The analysis explored customer segments with different churn behaviours to support **more targeted customer retention strategies.**

# Technologies and Libraries
- Python
- Pandas
- NumPy
- Scikit-learn
- Imbalanced-learn (SMOTE)
- Matplotlib
- Seaborn

# Key Learning Outcomes
- Understanding and applying the CRISP-DM methodology.
- Performing exploratory data analysis and data preprocessing.
- Handling missing values and class imbalance.
- Developing classification, regression, and clustering models.
- Performing hyperparameter tuning and model comparison.
- Evaluating model performance using appropriate metrics.
- Interpreting feature importance and customer behaviour.
- Translating machine learning findings into business recommendations.

# Business Objective
The overall goal is to demonstrate how machine learning can support e-commerce businesses in improving customer retention, understanding customer value, and developing data-driven marketing strategies.

## Project Type: Academic AI / Machine Learning Project
## Author: Kendra Casey
