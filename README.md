# California Housing Price Prediction Using Multiple Linear Regression

## Project Overview

This project focuses on predicting median house values in California using **Multiple Linear Regression**, a supervised machine learning algorithm.

The model uses different housing and geographical features such as longitude, latitude, housing median age, total rooms, population, households, and median income to predict the median house value.

The project also compares Single Linear Regression and Multiple Linear Regression to understand the difference in their prediction performance.

## Objectives

- To understand Multiple Linear Regression.
- To analyse the California Housing dataset.
- To perform data cleaning and preprocessing.
- To explore relationships between input features and house prices.
- To build a Multiple Linear Regression model.
- To compare single-feature and multiple-feature regression models.
- To evaluate model performance using different metrics.

## Dataset Information

**Dataset Name:** California Housing Prices

**Source:** Kaggle

**Dataset Link:** https://www.kaggle.com/datasets/camnugent/california-housing-prices

**Target Variable:** `median_house_value`

### Input Features

1. Longitude
2. Latitude
3. Housing Median Age
4. Total Rooms
5. Total Bedrooms
6. Population
7. Households
8. Median Income

## Technologies and Libraries Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Statsmodels
- KaggleHub

## Project Workflow

1. Import the required Python libraries.
2. Download the California Housing dataset using KaggleHub.
3. Load and inspect the dataset.
4. Check missing values, duplicate records, and data types.
5. Perform Exploratory Data Analysis (EDA).
6. Create scatter plots and correlation heatmaps.
7. Perform manual Multiple Linear Regression calculations using the normal equation.
8. Split the dataset into training and testing sets (80:20).
9. Handle missing values using Simple Imputer.
10. Apply Standard Scaler for feature scaling.
11. Train a Single Linear Regression model.
12. Train a Multiple Linear Regression model.
13. Compare actual and predicted house values.
14. Evaluate both models.
15. Analyse residuals and multicollinearity using VIF.
16. Predict house prices for new input values.

## Machine Learning Algorithm

### Multiple Linear Regression

Multiple Linear Regression is a supervised machine learning algorithm used to predict a continuous numerical value based on two or more independent variables.

The general equation is:

`Y = b0 + b1X1 + b2X2 + ... + bnXn`

Where:

- Y = Predicted house value
- b0 = Intercept
- b1, b2, ..., bn = Regression coefficients
- X1, X2, ..., Xn = Input features

## Model Evaluation Metrics

The project evaluates model performance using:

| Metric | Description |
|---|---|
| MAE | Mean Absolute Error |
| MSE | Mean Squared Error |
| RMSE | Root Mean Squared Error |
| R² Score | Coefficient of Determination |
| Adjusted R² | R² adjusted for the number of input features |

## Visualizations

The notebook includes:

- Feature vs Median House Value Scatter Plots
- Correlation Heatmap
- Actual vs Predicted Values
- Residuals vs Predicted Values
- Residual Distribution
- Training Features Correlation Heatmap
- VIF Analysis
- Single vs Multiple Regression Model Comparison

## How to Run the Project

**Step 1:** Clone the repository.

```bash
git clone YOUR_GITHUB_REPOSITORY_LINK
```

**Step 2:** Open Google Colab.

https://colab.research.google.com/

**Step 3:** Upload the notebook:

`Activity_1_Multiple_Linear_Regression.ipynb`

**Step 4:** Run all cells in sequence.

**Step 5:** The dataset will be downloaded automatically using KaggleHub.

**Step 6:** View the model results, evaluation metrics, and visualizations.

## Project Structure

```text
California-Housing-Price-Prediction/
│
├── Activity_1_Multiple_Linear_Regression.ipynb
│
└── README.md
```

## Conclusion

This project demonstrates the practical implementation of Multiple Linear Regression for predicting California housing prices.

It provides an understanding of data preprocessing, exploratory data analysis, regression model building, prediction, and model evaluation.

By comparing Single Linear Regression and Multiple Linear Regression, the project helps understand how multiple independent variables can be used to predict house values.

## Disclaimer

This project is developed for educational purposes as part of a Machine Learning activity. The predictions are based on the available dataset and should not be considered professional property valuations.

## Project Category

Machine Learning | Supervised Learning | Regression | Python
