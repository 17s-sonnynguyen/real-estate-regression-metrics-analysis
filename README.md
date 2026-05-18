# Real Estate Price Prediction using Linear Regression

## Project Overview

This project applies a simple Linear Regression model to predict real estate prices using property characteristics such as:

- Property size
- Construction year
- Sea view availability

The main focus of the project is not advanced machine learning techniques, but rather the interpretation and comparison of regression evaluation metrics.

The project demonstrates how different evaluation metrics provide different perspectives on model performance in a real-world regression problem.

---

# Objectives

The objectives of this project are:

- Predict real estate prices using a regression model
- Understand the workflow of a basic machine learning regression project
- Evaluate model performance using multiple regression metrics
- Interpret the meaning of each evaluation metric in a business context

---

# Dataset Information

The dataset contains 100 real estate records with the following variables:

| Feature | Description |
|---|---|
| `price` | Property price (target variable) |
| `size` | Property size |
| `year` | Construction year |
| `view` | Sea view availability |

The dataset is clean and contains:
- No missing values
- Numerical and categorical variables
- A suitable structure for regression analysis

---

# Technologies Used

- Python
- JupyterLab
- pandas
- NumPy
- scikit-learn
- matplotlib
- seaborn

---

# Project Structure

## 1. Problem Statement
Defines the regression problem and project objectives.

## 2. Dataset Overview
Explores the dataset structure, variables, and summary statistics.

## 3. Data Preparation
Prepares the dataset for machine learning by:
- encoding categorical variables,
- defining features and target variables,
- and splitting the dataset into training and testing sets.

## 4. Simple Regression Model
Builds and trains a Linear Regression model.

## 5. Evaluation Metrics
Calculates and analyzes:
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

## 6. Metric Comparison and Interpretation
Compares evaluation metrics and discusses their practical meaning in real estate price prediction.

## 7. Conclusion
Summarizes project findings and the importance of regression evaluation metrics.

---

# Model Performance

| Metric | Value |
|---|---|
| MAE | 16,700.82 |
| MSE | 430,545,835.96 |
| RMSE | 20,749.60 |
| R² | 0.918 |

---

# Key Insights

- The model achieved strong predictive performance using a simple Linear Regression approach.
- Property size had the strongest influence on price prediction.
- Sea view availability significantly increased predicted property prices.
- The high R² score indicates that the model explains most of the variation in housing prices.
- MAE and RMSE provided the most practical interpretation of prediction errors.

---

# Conclusion

This project demonstrates that evaluation metrics are essential for understanding regression model performance.

Rather than relying on a single metric, multiple evaluation metrics should be analyzed together because each metric highlights different aspects of prediction quality.

The project also shows that even a simple Linear Regression model can produce strong results when the dataset contains meaningful predictive features.

---

# How to Run the Project

1. Open the notebook in JupyterLab
2. Install required libraries if necessary
3. Run the notebook cells sequentially
4. Review the evaluation metric interpretations and conclusions

---

# Requirements

Install the required libraries using:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```