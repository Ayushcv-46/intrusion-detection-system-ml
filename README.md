# Intrusion Detection System Using Machine Learning

A machine learning based Intrusion Detection System (IDS) built using ensemble learning techniques on the CICIDS2017 dataset.

## About The Project

This project focuses on detecting malicious network traffic using multiple machine learning models combined through a soft voting ensemble approach.

The system was trained and evaluated on the CICIDS2017 dataset and uses preprocessing, feature selection, class balancing, and explainability techniques to improve performance and interpretability.

## Models Used

- Decision Tree
- Random Forest
- Extra Trees Classifier
- XGBoost
- Soft Voting Ensemble

## Features

- Data preprocessing and cleaning
- Log transformation and normalization
- SMOTE for handling class imbalance
- Feature selection using correlation and importance ranking
- Hyperparameter tuning with GridSearchCV
- SHAP explainability analysis
- Ensemble learning for improved detection accuracy

## Dataset

Dataset used:
CICIDS2017

Dataset source:
https://www.unb.ca/cic/datasets/ids-2017.html

## Results

The ensemble model achieved:

- Accuracy: 98.76%
- F1 Score: 98.67%
- ROC-AUC: 0.996

The model showed strong performance on both majority and minority attack classes.

## Technologies Used

- Python
- Scikit-learn
- XGBoost
- Pandas
- NumPy
- SHAP
- Matplotlib

## How To Run

1. Clone the repository

```bash
git clone https://github.com/your-username/IDS-Using-ML.git
