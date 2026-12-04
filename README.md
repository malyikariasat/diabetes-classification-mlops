# Diabetes Classification Using Scikit-learn, Git & DVC

## Project Overview

I developed this machine learning project to perform diabetes classification using Python and Scikit-learn. Throughout this project, I implemented a complete workflow, starting from dataset exploration and preprocessing to model training, evaluation, and data version control using Git and DVC.

My objective was to build and evaluate multiple classification models while maintaining proper version control of datasets, processed files, and trained models.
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

## What I Implemented

### 1. Dataset Exploration
- I worked with a synthetic diabetes dataset containing 5,000 records and 15 input features.
- I inspected the dataset structure, columns, data types, and target variable.
- I checked for missing values and confirmed that the dataset contained no missing values.
- I identified `diabetes` as the binary target variable (0 and 1).

### 2. Data Preprocessing
- I separated the input features and target variable.
- I split the dataset into 80% training data and 20% testing data.
- I used stratified sampling to maintain the original class distribution.
- I applied Min-Max Scaling to normalize the feature values.
- I fitted the scaler on training data and used it to transform testing data.

### 3. Handling Class Imbalance Using SMOTE
- I applied SMOTE (Synthetic Minority Over-sampling Technique) to the scaled training data only.
- I balanced both target classes to 2,584 samples each.
- I kept the original test dataset unchanged to ensure fair model evaluation.

### 4. Model Training
I trained the following three machine learning classification models:

- Logistic Regression
- Random Forest Classifier
- Decision Tree Classifier

I trained all three models using the SMOTE-balanced training dataset.

### 5. Model Evaluation
I evaluated each trained model using the original scaled test dataset.

I used three performance metrics:

- Accuracy
- Precision
- Recall

**My Model Comparison Results:**

| Model | Accuracy | Precision | Recall |
|---|---:|---:|---:|
| Logistic Regression | 0.96 | 0.9856 | 0.952 |
| Random Forest | 1.00 | 1.0000 | 1.000 |
| Decision Tree | 1.00 | 1.0000 | 1.000 |

I also saved the model comparison results in a CSV file named `model_comparison.csv`.

*These results represent performance on the synthetic dataset's test split and do not establish equivalent performance on real-world clinical data.*

### 6. Model Saving
I saved all three trained models as pickle files:

- `logistic_regression.pkl`
- `random_forest.pkl`
- `decision_tree.pkl`

I also saved the fitted scaler and processed datasets for future use.

### 7. Data and Model Version Control Using DVC
I integrated DVC into my project to track datasets, processed data, and trained machine learning models.

I performed the following tasks:

- Initialized a DVC repository.
- Added the original dataset to DVC tracking.
- Tracked the processed datasets and trained models.
- Configured Google Drive as my DVC remote storage.
- Successfully pushed 13 files to the remote storage.
- Verified that the local cache and remote storage were synchronized.

### 8. Git and GitHub
I used Git and GitHub to manage and publish my project.

I performed the following tasks:

- Initialized a Git repository.
- Configured Git user identity.
- Added project files to Git staging.
- Created commits to maintain project history.
- Created a GitHub repository.
- Pushed my project notebook, README, results, and DVC tracking files to GitHub.

## Tools and Technologies I Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Imbalanced-learn (SMOTE)
- Joblib / Pickle
- Git and GitHub
- DVC
- Google Colab
- Google Drive

## Project Structure

```text
diabetes-classification-ml/
│
├── data/
│   ├── raw/
│   ├── processed.dvc
│
├── models.dvc
├── results/
│   └── model_comparison.csv
│
├── Diabetes_Classification_DVC.ipynb
├── README.md
├── .gitignore
├── .dvcignore
└── .dvc/
```

## GitHub Repository

[View My Diabetes Classification Project](https://github.com/malyikariasat/diabetes-classification-mlops)

---

**Project Focus:** Machine Learning | Diabetes Classification | Data Preprocessing | Model Training | Model Evaluation | Git | DVC
