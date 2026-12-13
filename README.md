# Predicting NBA Salaries from Player Statistics

Final project for Data Science at The University of Tampa (December 2026), by Joseph Pascarella.

## Overview
This project uses each NBA player's 2025-26 season statistics to predict his 2026-27 salary. Four regression models (Multiple Linear Regression, Random Forest, XGBoost, and Support Vector Regression) are compared with and without PCA, each tuned with randomized search and 5-fold cross-validation and evaluated over 10 random train/test splits.

## Key Results
- **Best model:** XGBoost without PCA (average test RMSE of 8.56 million, R² of 0.66)
- **Most important features:** points per game, age, and minutes per game
- **PCA:** slightly helped SVR and Linear Regression, but hurt the tree-based models

## Files
- `Joseph_Pascarella_NBA_Salary_Regression_Final_Project.ipynb`: full notebook with code, results, and interpretation
- `Joseph_Pascarella_NBA_Salary_Regression_Final_Project.pdf`: PDF version of the notebook
- `per_game_2025_26.csv`, `advanced_2025_26.csv`, `contracts_2026_27.csv`: data from Basketball-Reference

## How to Run
Open the notebook in Google Colab, upload the three CSV files using the Files panel, then select **Runtime → Run all**.
