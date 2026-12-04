
# Diabetes Classification Using Scikit-learn, Git and DVC

## Project Overview
This project implements a diabetes classification workflow using
Scikit-learn, Git and DVC.

## Dataset
- Total records: 5000
- Input features: 15
- Target column: diabetes
- Target classes: 0 and 1

## Data Preprocessing
- 80/20 stratified train-test split
- Min-Max scaling
- SMOTE applied only to training data
- Original test data kept untouched

## Machine Learning Models
Three classification algorithms were trained:

1. Logistic Regression
2. Random Forest Classifier
3. Decision Tree Classifier

## Model Evaluation

| Model | Accuracy | Precision | Recall |
|---|---:|---:|---:|
| Logistic Regression | 0.96 | 0.9856 | 0.952 |
| Random Forest | 1.00 | 1.0000 | 1.000 |
| Decision Tree | 1.00 | 1.0000 | 1.000 |

## Tools and Technologies
- Python
- Pandas
- Scikit-learn
- Imbalanced-learn (SMOTE)
- Git and GitHub
- DVC
- Google Colab

## DVC Tracking
DVC is used to track the original dataset, processed data,
and trained machine learning models.

The DVC remote storage is configured using Google Drive.

## Project Files
- Diabetes_Classification_DVC.ipynb: Complete workflow notebook
- data/: Original and processed datasets
- models/: Trained model files
- results/: Model comparison results
- src/: Source code folder
- models.dvc: DVC tracking metadata
- README.md: Project documentation
