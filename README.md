# Student Score Predictor

## Project Overview

This machine learning project predicts student exam scores using various academic and lifestyle factors. The model is trained on the Student Performance Factors dataset and uses Linear Regression to estimate exam scores.

## Dataset

The dataset contains factors that may influence student performance, including:

* Hours Studied
* Attendance
* Previous Scores
* Sleep Hours
* Tutoring Sessions
* Physical Activity
* Internet Access
* Motivation Level
* Family Income

### Target Variable

* Exam Score

## Exploratory Data Analysis

The dataset was analyzed to understand score distribution, feature relationships, and overall data quality.

### Score Distribution

See:

`images/score_distribution.png`

## Model Used

* Linear Regression

### Train-Test Split

* Training Data: 80%
* Testing Data: 20%

## Model Performance

| Metric   | Value |
| -------- | ----- |
| MAE      | 0.452 |
| MSE      | 3.256 |
| RMSE     | 1.804 |
| R² Score | 0.770 |

## Actual vs Predicted Scores

See:

`images/actual_vs_predicted.png`

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-Learn
* Google Colab

## Project Structure

Student-Score-Predictor/

├── data/

├── notebooks/

├── models/

├── images/

├── requirements.txt

└── README.md

## Future Improvements

* Decision Tree Regressor
* Random Forest Regressor
* Cross Validation
* Hyperparameter Tuning
* Streamlit Web Application

## Author

Aurbagni Majumdar
