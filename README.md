# Predicting Online Shoppers' Purchasing Intention Using Machine Learning

## Project Overview

This project investigates whether online shopping sessions will result in a purchase based on browsing behavior and session characteristics using machine learning classification techniques.

**University:** Effat University  
**Department:** Computer Science  
**Course:** CS3072 – Data Science Using Python  
**Semester:** Fall 2026

## Research Question

Can we predict whether an online shopper will make a purchase based on their browsing behavior and session characteristics?

## Dataset

- Source: UCI Machine Learning Repository
- Original observations: 12,330
- Observations after cleaning: 12,205
- Original predictors: 17
- Predictors used: 16
- Target variable: Revenue
- Problem type: Binary classification

Dataset: https://doi.org/10.24432/C5F88Q

## Data Codebook

| Variable | Description | Type |
|---|---|---|
| Administrative | Number of administrative pages visited | Integer |
| Administrative_Duration | Time spent on administrative pages | Numerical |
| Informational | Number of informational pages visited | Integer |
| Informational_Duration | Time spent on informational pages | Numerical |
| ProductRelated | Number of product-related pages visited | Integer |
| ProductRelated_Duration | Time spent on product-related pages | Numerical |
| BounceRates | Average bounce rate of visited pages | Numerical |
| ExitRates | Average exit rate of visited pages | Numerical |
| PageValues | Average transaction-related page value | Numerical |
| SpecialDay | Closeness to a special shopping day | Numerical |
| Month | Month of the session | Categorical |
| OperatingSystems | Operating system identifier | Categorical |
| Browser | Browser identifier | Categorical |
| Region | Geographic region identifier | Categorical |
| TrafficType | Website traffic source identifier | Categorical |
| VisitorType | New, returning, or other visitor | Categorical |
| Weekend | Whether the session occurred during a weekend | Boolean |
| Revenue | Whether a purchase was completed | Binary |

PageValues was excluded from model training to reduce the risk of information leakage.

## Machine Learning Models

- Logistic Regression
- K-Nearest Neighbors
- Decision Tree
- Random Forest
- Majority-class baseline

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion matrix
- Precision-recall curve
- Permutation feature importance

## Tools and Libraries

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## How to Run

1. Download or clone this repository.
2. Install the required Python libraries.
3. Open the Jupyter notebook.
4. Ensure the dataset is available in the data folder.
5. Run all notebook cells in order.

## Conclusion

The project demonstrates how machine learning can identify patterns associated with online purchasing behavior. Random Forest was selected based on cross-validation F1-score. The findings also highlight the importance of appropriate evaluation metrics when working with imbalanced datasets.
