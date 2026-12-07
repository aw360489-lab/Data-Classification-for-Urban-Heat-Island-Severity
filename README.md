# Data Classification for Urban Heat Island Severity

## Overview

This project applies supervised machine learning techniques to predict **Urban Heat Island (UHI) severity** using a synthetic city dataset. It covers data preprocessing, classification, hyperparameter optimisation, and model evaluation.

## Methodology

### Data Preprocessing

- Removal of irrelevant attributes and duplicate records.
- Handling of missing and invalid values.
- Standardisation of categorical data.

### Classification Models

Three machine learning classifiers are trained and tuned using stratified cross-validation:

- K-Nearest Neighbours (k-NN)
- Gaussian Naive Bayes (GNB)
- Decision Tree (DT)

### Model Evaluation

Model performance is evaluated using:

- Accuracy
- Precision
- Recall
- Macro F1-score
- Confusion Matrix

## Project Workflow

Data Cleaning → Preprocessing → Model Training → Hyperparameter Tuning → Model Evaluation → Prediction Export

## Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

## Repository Structure

```text
├── Notebook.ipynb    # Data preprocessing, training and evaluation
├── Answers.csv       # Classification predictions
└── README.md         # Project documentation
└── Report.pdf        # Project documentation
```

## Usage

Open `Notebook.ipynb` in Jupyter Notebook and execute the cells sequentially. The classification predictions are exported to `Answers.csv`.

## Results

Model performance and classification comparisons are presented in `Notebook.ipynb`, with the final predictions stored in `Answers.csv`.
