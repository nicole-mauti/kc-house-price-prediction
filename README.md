# KC House Price Prediction

## Project Overview

This project develops a machine learning model to predict residential house prices using the King County housing dataset. The objective is to explore the factors that influence house prices and build a predictive model capable of estimating property values based on selected housing features.

The project follows a complete machine learning workflow, including data exploration, preprocessing, model training, evaluation, and interpretation of results.

---

## Problem Statement

Accurately estimating house prices is important for  real estate agents, and investors. Manual valuation can be time-consuming and subjective. This project demonstrates how machine learning can assist in predicting house prices using historical housing data.

---

## Dataset

The dataset contains residential property sales from King County, Washington, USA.

Typical features include:

* Number of bedrooms
* Number of bathrooms
* Living area (sq ft)
* Lot size
* Number of floors
* Waterfront status
* View rating
* Property condition
* Grade
* Year built
* Year renovated
* Zip code
* Latitude and longitude
* Living area of neighboring homes
* Sale price (Target Variable)

> **Dataset Source:** "https://raw.githubusercontent.com/franciscadias/data/master/kc_house_data.csv"
---

## Objectives

* Explore housing data and identify key trends.
* Clean and prepare the dataset for modelling.
* Select relevant features for prediction.
* Train a Multiple Linear Regression model.
* Evaluate model performance using appropriate regression metrics.
* Interpret results and generate business insights.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-learn
* Google Colab

---

## Project Workflow

### 1. Data Exploration

* Loaded the dataset
* Examined data types
* Generated descriptive statistics
* Checked for missing values
* Explored feature distributions

### 2. Data Preprocessing

* Removed unnecessary columns
* Selected relevant numerical features
* Prepared feature matrix and target variable
* Split the data into training and testing sets

### 3. Model Development

A Multiple Linear Regression model was trained using Scikit-learn to learn the relationship between housing characteristics and house prices.

### 4. Model Evaluation

The model was evaluated using:

* Mean Absolute Error (MAE)
* R² Score

**Model Performance**

| Metric                    | Result                    |
| ------------------------- | ------------------------- |
| Mean Absolute Error (MAE) | 160877.2984 |
| R² Score                  | 0.5764 |

---

## Key Findings

* House prices are strongly influenced by structural and location-related characteristics.
* Larger homes generally command higher market prices.
* Multiple features contribute jointly to predicting house prices more effectively than relying on a single variable.
* The regression model provides a useful baseline for estimating property values.

---

## Business Value

A predictive pricing model can support:

* Property valuation
* Investment decision-making
* Market analysis
* Pricing strategy
* Real estate advisory services

---

## Project Structure

```text
kc-house-price-prediction/
│
├── kc_house_price_prediction.ipynb
├── README.md
├── data/
│   └── kc_house_data.csv
└── images/
```

---

## Future Improvements

Potential enhancements include:

* Feature engineering
* Hyperparameter tuning
* Cross-validation
* Comparing Linear Regression with tree-based models such as Random Forest and XGBoost
* Building an interactive dashboard for predictions
* Deploying the model as a web application

---

## Author

Nicole Mauti

Data Science Student | Data Analyst & Machine Learning Practitioner

---

## License

This project is intended for educational and portfolio purposes.
