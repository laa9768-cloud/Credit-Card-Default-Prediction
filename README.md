# Predicting Credit Card Default Using Machine Learning

**Luke Amari**  
NYU Stern School of Business  
Data Bootcamp | Fall 2026

## Project Overview

This project explores how accurately a customer's financial
behavior and demographic characteristics can predict whether
they will default on their next credit card payment.

Using financial data from 30,000 credit card customers in Taiwan,
I conducted exploratory data analysis and compared five
classification model configurations.

## Project Files

## Project Files

- [Final Report](Final%20Project%20Write-up.pdf) – Complete project write-up, findings, interpretations, limitations, and next steps.

- [Exploratory Data Analysis](Final_Project_Intro.ipynb) – Data cleaning, descriptive statistics, visualizations, and correlation analysis.

- [Predictive Modeling](Final_Project_Modeling.ipynb) – Model training, evaluation, comparison, and feature importance analysis.

## Models Evaluated

- Logistic Regression
- K-Nearest Neighbors
- Decision Tree
- Random Forest
- Balanced Logistic Regression

## Key Findings

- 22.12% of customers defaulted on their next payment.
- Decision Tree achieved the highest accuracy at 81.72%.
- Random Forest achieved the highest ROC-AUC at 0.7529.
- Balanced Logistic Regression achieved the highest recall
  at 63.07%.
- Recent repayment history was particularly informative
  in predicting default.

## Data Sources

- [Hugging Face](https://huggingface.co/datasets/scikit-learn/credit-card-clients)
- [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients)

## Running the Notebooks

Both notebooks can be opened independently in Google Colab.
The dataset is loaded directly from Hugging Face, so no
separate dataset download is required.

Run all cells in order to reproduce the analysis.

## Tools and Libraries

Python, pandas, NumPy, Matplotlib, Seaborn, Scikit-learn,
and Hugging Face Datasets.
