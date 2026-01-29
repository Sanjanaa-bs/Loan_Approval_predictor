# Loan Approval Prediction System

## Overview
This project implements a Machine Learning solution to automate the loan approval process. By analyzing applicant details such as income, education, work experience, and credit history, the system predicts whether a loan application should be approved or rejected.

It serves as a classic binary classification problem solution, demonstrating typical data science workflows including data cleaning, feature engineering, and model training.

## Key Features
*   **Data Preprocessing**: Handling missing values (Imputation) and categorical variable encoding.
*   **Feature Engineering**: Processing attributes like 'Dependents' and 'Education' for model compatibility.
*   **Predictive Modeling**: Utilizes **Logistic Regression** for reliable classification.
*   **Exploratory Data Analysis**: Jupyter notebook included for detailed data insights and visualization.

## Technologies Used
*   **Language**: Python
*   **Libraries**:
    *   `pandas` (Data manipulation)
    *   `scikit-learn` (Model training & preprocessing)
    *   `numpy` (Numerical operations)
    *   `matplotlib` / `seaborn` (Visualization)

## Project Structure
```
loan_approval_prediction/
├── data/               # Dataset files (train.csv, test.csv)
├── models/             # Saved model artifacts
├── notebook/           # Analysis and Code
│   ├── main.ipynb      # Main Jupyter Notebook
│   └── test1.py        # Python script for model training
└── README.md
```

## Dataset
The dataset includes the following key features:
*   **Gender, Marital Status, Dependents**: Demographic info.
*   **Education, Self_Employed**: Applicant's professional background.
*   **ApplicantIncome, CoapplicantIncome**: Financial status.
*   **LoanAmount, Loan_Amount_Term**: Loan details.
*   **Credit_History**: Past credit behavior (strongly correlated with approval).
*   **Property_Area**: Urban/Semiurban/Rural.

## Getting Started

1.  **Clone the repository**.
2.  **Install dependencies**:
    ```bash
    pip install pandas scikit-learn numpy jupyter
    ```
3.  **Run the analysis**:
    *   Launch Jupyter Notebook:
        ```bash
        jupyter notebook notebook/main.ipynb
        ```
    *   Or run the Python script (ensure data paths are correct):
        ```bash
        python notebook/test1.py
        ```

## Model Pipeline
1.  **Load Data**: Reads `train.csv`.
2.  **Clean Data**: Fills missing values with Mode (categorical) or Median (numerical).
3.  **Encode**: Converts text labels (Male/Female, Graduate/Not Graduate) to numbers using Label Encoding.
4.  **Train**: Fits a Logistic Regression model on the processed data.
5.  **Predict**: Outputs the Loan Status (Y/N).
