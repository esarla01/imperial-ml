# Imperial ML Assignment

Machine learning assignment covering regression and classification problems.

## Contents

- **`assignment-code.ipynb`** - Jupyter notebook containing all code implementations
- **`assignment-guide.pdf`** - Assignment instructions and guidelines
- **`assignment-report.pdf`** - Complete assignment report with analysis and results
- **`q1.csv`** - Air pollution monitoring dataset (Part 1)
- **`q2.csv`** - Network flow dataset for cyber attack detection (Part 2)

## Part 1: Air Pollution Monitoring System

Predicting CO(GT) concentration levels using sensor data and meteorological variables. The analysis includes:

- Data preprocessing and missing value imputation
- Exploratory data analysis and correlation analysis
- Linear regression models (OLS, Ridge, Lasso)
- Kernel Ridge Regression (Polynomial and RBF kernels)
- Model comparison and evaluation
- Cost-optimized sensor selection

**Dataset:** `q1.csv` contains air quality measurements including CO levels, various sensor readings (PT08.S1-S5), and meteorological data (temperature, relative humidity, absolute humidity).

## Part 2: Detecting Cyber Attacks from Network Flows

Binary classification task to distinguish between benign and malicious network traffic. The analysis includes:

- Exploratory data analysis and class distribution
- Logistic regression (standard and L1-regularized)
- Support Vector Machines (linear and RBF kernel)
- Feature selection and stability analysis
- Cost-sensitive threshold optimization

**Dataset:** `q2.csv` contains network flow features including flow duration, packet counts, packet lengths, inter-arrival times, and protocol information.

## Requirements

The code uses standard Python data science libraries:
- pandas
- numpy
- scikit-learn
- matplotlib
- seaborn
- statsmodels

## Results Summary

- **Part 1:** Best model achieved R² = 0.938 and RMSE = 0.355 using RBF Kernel Ridge Regression
- **Part 2:** Best model achieved accuracy = 0.961 and ROC-AUC = 0.967 using RBF SVM

