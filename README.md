# 🏠 Bangalore House Price Prediction

A Machine Learning project that predicts house prices in Bangalore using Multilinear Regression and other regression techniques.

This project demonstrates the complete ML workflow:
- Data cleaning
- Feature engineering
- Model training
- Model evaluation
- Model export using Pickle


## 📌 Problem Statement

Predict the price of residential properties in Bangalore based on features such as:

- Location
- Total square footage
- Number of bedrooms (BHK)
- Number of bathrooms
- Area type


## 🔍 Project Workflow

### 1️⃣ Data Cleaning
- Removed unnecessary columns
- Handled missing values
- Converted string ranges (e.g., "2100 - 2850") into numerical averages
- Removed extreme outliers
- Standardized categorical features

### 2️⃣ Feature Engineering
- Created `price_per_sqft`
- One-hot encoded location
- Reduced dimensionality of rare locations

### 3️⃣ Model Training
Multiple models were tested:
- Linear Regression
- Ridge Regression
- Lasso Regression

### 4️⃣ Model Evaluation
Models were evaluated using:
- R² Score
- Cross-validation
- Error comparison
