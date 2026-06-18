# Maternal Health Risk Prediction

**Machine Learning-Based Risk Assessment for Maternal Health Complications**

---

## Project Overview

This project analyzes and predicts **maternal health risk levels** (Low, Medium, High) during pregnancy using clinical and demographic features. Built primarily in **R** with Quarto, the analysis includes comprehensive exploratory data analysis, statistical modeling, and machine learning classification.

The goal is to support early identification of high-risk pregnancies to enable timely medical interventions and improve maternal and fetal outcomes.

**Key Output**: A complete, reproducible Quarto HTML report with interactive elements and high-quality visualizations.

---

## Objectives

- Explore patterns and risk factors in maternal health data
- Identify key predictors of maternal risk levels
- Build and evaluate classification models (Logistic Regression, Random Forest, etc.)
- Provide clear visualizations and statistical insights
- Generate an accessible, publication-ready report

---

## Dataset

**Maternal Health Risk Data** (commonly used public dataset)

- **Records**: ~1,000 pregnant women
- **Target Variable**: Risk Level (Low / Medium / High)
- **Features**:
  - `Age` — Age of the mother
  - `SystolicBP` — Systolic blood pressure
  - `DiastolicBP` — Diastolic blood pressure
  - `BS` — Blood glucose level
  - `BodyTemp` — Body temperature
  - `HeartRate` — Heart rate
  - Other clinical indicators

**Class Distribution**: Imbalanced with varying proportions of risk levels.

---

## Methodology

### 1. Exploratory Data Analysis (EDA)
- Distribution of risk levels
- Age vs. Risk relationship
- Blood pressure and glucose level analysis
- Correlation between variables
- Boxplots and joint distributions

### 2. Statistical Analysis
- Correlation matrices
- Variable importance
- Forest plots for key predictors

### 3. Modeling
- Classification models (including Logistic Regression and ensemble methods)
- Model evaluation using confusion matrices and performance metrics
- Predicted probability distributions

### 4. Visualization
- 10+ high-quality figures (age-risk, boxplots, class distribution, correlation heatmap, confusion matrix, variable importance, etc.)

---

## Key Findings

- **Age** shows a strong association with higher risk levels
- Elevated **Blood Sugar (BS)** and **Blood Pressure** are major risk indicators
- **Heart Rate** and **Body Temperature** also contribute to risk stratification
- The models effectively distinguish between risk categories, with good performance on the confusion matrix
- High-risk pregnancies are often linked to combinations of hypertension and hyperglycemia

**Clinical Insight**: Early monitoring of blood pressure, glucose, and age-related factors can significantly aid in risk mitigation.

---


