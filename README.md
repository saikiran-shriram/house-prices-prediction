# House Prices Prediction Using Machine Learning

## Project Overview

This project focuses on predicting house sale prices using machine learning regression algorithms. The dataset is taken from Kaggle's **House Prices: Advanced Regression Techniques** competition.

The project covers the complete machine learning workflow, including data exploration, data cleaning, exploratory data analysis, feature preprocessing, model training, evaluation, and hyperparameter tuning.

## Objectives

- Understand and explore the house prices dataset.
- Handle missing values and preprocess the data.
- Identify important features affecting house prices.
- Train and compare multiple regression algorithms.
- Improve model performance through hyperparameter tuning.
- Generate predictions for unseen house data.

## Dataset

**Source:** [Kaggle - House Prices: Advanced Regression Techniques](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/data)

- Training dataset: 1,460 records.
- Test dataset: 1,459 records.
- Target variable: `SalePrice`.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Project Workflow

### 1. Data Loading and Exploration
Loaded the dataset and examined its structure, data types, statistical information, and missing values.

### 2. Data Cleaning and Preprocessing
Handled missing values, treated categorical and numerical features, and prepared the dataset for machine learning.

### 3. Exploratory Data Analysis (EDA)
Used visualizations and correlation analysis to understand relationships between house features and sale prices.

### 4. Feature Engineering and Encoding
Selected relevant features and applied One-Hot Encoding to categorical variables.

### 5. Model Training and Evaluation
Trained and evaluated three regression algorithms:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor

Evaluation metrics included:
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

### 6. Hyperparameter Tuning
Applied RandomizedSearchCV with 5-fold cross-validation to optimize the Random Forest Regressor.

### 7. Model Analysis
Compared model performance, examined feature importance, and used actual-versus-predicted and residual plots to analyze predictions.

## Model Results

The tuned Random Forest Regressor achieved the following validation results:

| Metric | Result |
|---|---:|
| MAE | 17,416.18 |
| RMSE | 28,681.36 |
| R² Score | 0.89275 |

The Random Forest model performed best among the three baseline models, and hyperparameter tuning produced a marginal improvement in MAE.

**Important Features:** OverallQual and GrLivArea were the two most influential features according to the tuned Random Forest model.

## Kaggle Competition Submission

The final tuned Random Forest model was retrained using the complete training dataset and used to generate predictions for the official Kaggle test dataset.

- Competition: House Prices - Advanced Regression Techniques
- Predictions generated: 1,459
- Public leaderboard RMSLE: **0.14642**

## Conclusion

This project demonstrates how machine learning regression algorithms can be used to predict house sale prices. Through data cleaning, exploratory analysis, model comparison, and hyperparameter tuning, the Random Forest Regressor achieved the best overall performance. Feature importance analysis highlighted overall material and finish quality and above-ground living area as major factors influencing house prices.

## Author

**Sai Shriram**

GitHub: [saikiran-shriram](https://github.com/saikiran-shriram)
