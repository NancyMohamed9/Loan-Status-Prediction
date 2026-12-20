# Loan Status Prediction

## Project Overview

This project aims to predict loan approval status using Machine Learning and Artificial Neural Networks (ANN). It includes data preprocessing, exploratory data analysis, model training, hyperparameter tuning, and performance evaluation.

## Project Objectives

- Clean and preprocess loan application data.
- Explore relationships between different features.
- Build and train multiple classification models.
- Optimize model performance using hyperparameter tuning.
- Compare models using different evaluation metrics.

## Dataset Features

The dataset includes several applicant and loan-related features:

- Gender
- Marital Status
- Dependents
- Education
- Self Employment
- Applicant Income
- Coapplicant Income
- Loan Amount
- Loan Amount Term
- Credit History
- Property Area

**Target Variable:** `Loan_Status`

- 1: Approved
- 0: Not Approved

## Data Preprocessing

The following preprocessing steps were applied:

- Handling missing values using the mode.
- Removing irrelevant features.
- Handling outliers using the IQR method.
- Label encoding.
- One-hot encoding.
- Feature scaling using MinMaxScaler and StandardScaler.

## Exploratory Data Analysis (EDA)

Data visualization was used to understand feature distributions and relationships through:

- Data distribution plots.
- Correlation heatmaps.
- Visualizations before and after data cleaning.

## Machine Learning Models

The following models were implemented:

- Artificial Neural Network (ANN)
- Random Forest
- Logistic Regression
- Support Vector Machine (SVM)

## Hyperparameter Tuning

GridSearchCV and 5-fold cross-validation were used to optimize the traditional machine learning models.

Early stopping was used during ANN training.

## Model Evaluation

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

## Model Comparison

| Model | Accuracy | Precision | Recall | F1 Score |
|---|---:|---:|---:|---:|
| ANN | 81.82% | 80.00% | 100.00% | 88.89% |
| Random Forest | 80.52% | 79.71% | 98.21% | 88.00% |
| Logistic Regression | 81.82% | 80.00% | 100.00% | 88.89% |
| SVM | 81.82% | 80.00% | 100.00% | 88.89% |

## Results

ANN, Logistic Regression, and SVM achieved the highest accuracy of 81.82%, with identical evaluation metrics in this experiment.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow
- Keras

## Project Structure

```text
Loan-Status-Prediction/
│
├── AI_project_last_version.ipynb
└── README.md
```

## How to Run

1. Clone the repository.
2. Install the required Python libraries.
3. Open the Jupyter Notebook or Google Colab.
4. Update the dataset file paths.
5. Run the notebook cells in order.

## Conclusion

This project demonstrates the application of machine learning and deep learning techniques to loan status prediction, including data preprocessing, model optimization, and performance comparison.
