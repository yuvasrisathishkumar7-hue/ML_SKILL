# WEEK 1: SALES PREDICTION USING SIMPLE LINEAR REGRESSION

---

## DESCRIPTION

This task focuses on implementing a Linear Regression model to predict sales using the Superstore Dataset – Final. The project uses Python, Pandas, NumPy, Matplotlib, and Scikit-learn to explore the dataset, select input features, train a machine learning model, make predictions, and evaluate model performance.

---

## OBJECTIVES

- Load the Superstore dataset using Pandas.
- Inspect the dataset using `head()`, `shape`, `info()`, and `describe()`.
- Select **Quantity** and **Discount** as input features.
- Select **Sales** as the target variable.
- Split the dataset into training and testing sets.
- Build and train a Linear Regression model.
- Predict sales values using the trained model.
- Evaluate model performance using Mean Absolute Error (MAE) and R2 Score.
- Visualize actual and predicted sales values.
- Predict sales for new input values.

---

## WORKFLOW

```mermaid
flowchart TD
    A[LOAD DATASET] --> B[DATA INSPECTION]
    B --> C[SELECT INPUT FEATURES]
    C --> D[SELECT TARGET VARIABLE]
    D --> E[TRAIN TEST SPLIT]
    E --> F[BUILD LINEAR REGRESSION MODEL]
    F --> G[MODEL TRAINING]
    G --> H[SALES PREDICTION]
    H --> I[MODEL EVALUATION]
    I --> J[DATA VISUALIZATION]
    J --> K[NEW SALES PREDICTION]
```

---

## MODEL DEVELOPMENT

- **Input Features (X)** – Quantity and Discount.
- **Target Variable (y)** – Sales.
- **Algorithm** – Linear Regression.
- **Training Data** – 80% of the dataset.
- **Testing Data** – 20% of the dataset.
- **Random State** – 42.

---

## MODEL EVALUATION

- **Mean Absolute Error (MAE)** – Measures the average absolute difference between actual and predicted sales values.
- **R2 Score** – Measures how well the model explains the variation in sales values.
- **Coefficients** – Represent the relationship between input features and predicted sales.
- **Intercept** – Represents the model's constant value.

---

## VISUALIZATIONS

- Actual vs Predicted Sales plot.

---
