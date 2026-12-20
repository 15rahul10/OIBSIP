# Credit Card Fraud Detection Using Machine Learning

## Project Overview

This project focuses on detecting fraudulent credit card transactions using Machine Learning techniques. The primary objective is to identify potentially fraudulent transactions from highly imbalanced transaction data while minimizing false alerts.

The project explores data analysis, preprocessing, class imbalance handling, model development, and performance evaluation using Logistic Regression and Random Forest classifiers.

## Project Objectives

- Analyze credit card transaction data to understand fraud patterns.
- Explore the impact of class imbalance on model performance.
- Apply data preprocessing and feature scaling techniques.
- Handle class imbalance using SMOTE.
- Build and compare two Machine Learning classification models.
- Evaluate models using Precision, Recall, F1-Score, and ROC-AUC.
- Analyze important features influencing fraud predictions.
- Understand the considerations involved in scaling fraud detection systems.

## Dataset Description

**Dataset:** Credit Card Fraud Detection

**Source:** [Kaggle – Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

The dataset contains credit card transactions made by European cardholders.

| Attribute | Description |
|---|---|
| Time | Seconds elapsed between the transaction and the first transaction in the dataset |
| V1–V28 | Anonymized features obtained through PCA transformation |
| Amount | Transaction amount |
| Class | Target variable (0 = Legitimate, 1 = Fraudulent) |

### Dataset Summary

| Description | Records |
|---|---:|
| Original Transactions | 284,807 |
| Original Fraudulent Transactions | 492 |
| Original Legitimate Transactions | 284,315 |
| Duplicate Records Removed | 1,081 |
| Final Dataset Records | 283,726 |
| Final Fraudulent Transactions | 473 |
| Final Legitimate Transactions | 283,253 |

The dataset is highly imbalanced, with fraudulent transactions representing approximately 0.17% of the original records.

## Technologies & Tools Used

- **Programming Language:** Python
- **Environment:** Jupyter Notebook
- **Libraries:**
  - Pandas – Data manipulation and analysis
  - NumPy – Numerical computations
  - Matplotlib – Data visualization
  - Seaborn – Statistical visualization
  - Scikit-learn – Machine Learning and model evaluation
  - Imbalanced-learn – SMOTE implementation

## Project Workflow

### 1. Data Loading and Exploration
- Loaded the credit card transaction dataset.
- Examined dataset dimensions, data types, and statistical summaries.
- Identified missing values and duplicate records.
- Analyzed the distribution of legitimate and fraudulent transactions.

### 2. Data Cleaning
- Removed 1,081 duplicate records.
- Checked for missing values.
- Prepared the cleaned dataset for further analysis.

### 3. Exploratory Data Analysis (EDA)
- Compared transaction amounts for fraudulent and legitimate transactions.
- Analyzed transaction amount distribution using visualizations.
- Applied logarithmic transformation for better visualization of skewed transaction amounts.
- Examined fraud patterns using elapsed transaction time.

**Note:** The Time feature represents elapsed seconds since the first transaction, not actual clock time. Therefore, the time-based analysis represents relative elapsed hours.

### 4. Data Preprocessing
- Separated independent variables and the target variable.
- Split the dataset into training and testing sets using an 80:20 ratio.
- Used stratified sampling to preserve class proportions.
- Applied StandardScaler to the Time and Amount features.
- Applied SMOTE only to the training dataset to address class imbalance.

### 5. Handling Class Imbalance Using SMOTE

Since fraudulent transactions represent a very small proportion of the dataset, the Synthetic Minority Over-sampling Technique (SMOTE) was applied to balance the training data.

| Class | Before SMOTE | After SMOTE |
|---|---:|---:|
| Legitimate (0) | 226,602 | 226,602 |
| Fraudulent (1) | 378 | 226,602 |

The test dataset was kept unchanged to ensure a realistic evaluation.

### 6. Model Building

Two classification algorithms were implemented:

- **Logistic Regression:** A baseline classification model used to identify fraudulent transactions.
- **Random Forest Classifier:** An ensemble learning algorithm that combines multiple decision trees to improve classification performance.

Both models were trained using the SMOTE-balanced training dataset and evaluated on the original, imbalanced test dataset.

## Model Evaluation

The models were evaluated using the following performance metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Score

### Model Performance Comparison

| Evaluation Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | 97.37% | 99.95% |
| Precision | 5.30% | 91.14% |
| Recall | 87.37% | 75.79% |
| F1-Score | 10.00% | 82.76% |
| ROC-AUC | 96.19% | 96.56% |

### Confusion Matrix Results

**Logistic Regression**

| | Predicted Legitimate | Predicted Fraud |
|---|---:|---:|
| Actual Legitimate | 55,169 | 1,482 |
| Actual Fraud | 12 | 83 |

**Random Forest**

| | Predicted Legitimate | Predicted Fraud |
|---|---:|---:|
| Actual Legitimate | 56,644 | 7 |
| Actual Fraud | 23 | 72 |

### Key Findings

- Logistic Regression achieved higher recall, detecting 83 out of 95 fraudulent transactions.
- However, it generated a comparatively large number of false positives.
- Random Forest achieved higher precision and F1-Score, with significantly fewer false positive predictions.
- Random Forest achieved a slightly higher ROC-AUC score.
- Accuracy alone is not sufficient for evaluating fraud detection models because of the highly imbalanced dataset.

**Conclusion:** Random Forest provided a better balance between precision and recall in this experiment. However, the choice of model depends on the business requirement and the cost of missed fraud versus false alerts.

## Feature Importance Analysis

Feature importance was examined using the Random Forest model to identify features that contributed most to its predictions.

The top influential features included:

| Feature | Importance |
|---|---:|
| V14 | 0.195575 |
| V10 | 0.113930 |
| V12 | 0.099809 |
| V4 | 0.092863 |
| V17 | 0.090137 |
| V11 | 0.058609 |
| V3 | 0.056193 |
| V16 | 0.055951 |
| V2 | 0.038128 |
| V9 | 0.026224 |

The analysis indicates that V14, V10, and V12 were among the most influential features in the Random Forest model.

Logistic Regression coefficients were also examined to understand the direction and magnitude of feature relationships. Since the anonymized PCA features have different scales, coefficient magnitudes should be interpreted cautiously.

## Scalability Considerations

For a large-scale fraud detection environment, the following technologies and approaches could be considered:

- **Apache Kafka:** For real-time transaction data ingestion.
- **Apache Spark:** For distributed data processing.
- **REST API:** For integrating the trained model into applications.
- **Monitoring:** To track prediction latency, false positives, and changes in data patterns.
- **Model Retraining:** To maintain performance as transaction behavior evolves.

These are proposed scalability approaches and would require further implementation and load testing before production use.

## Key Learnings

- Understanding and analyzing highly imbalanced datasets.
- Performing data cleaning and exploratory data analysis.
- Applying stratified train-test splitting.
- Understanding the importance of preventing data leakage.
- Implementing SMOTE for class imbalance handling.
- Building classification models using Scikit-learn.
- Evaluating models using multiple performance metrics.
- Understanding the trade-off between precision and recall.
- Interpreting feature importance and model coefficients.
- Exploring scalability considerations for fraud detection systems.

## Project Structure

```text
OIBSIP/
│
└── DataAnalytics-L2-Task3-FraudDetection/
    │
    ├── RahulJaiswal_L2_Task3.ipynb
    ├── README.md
    |
    │
    └── screenshots/
        ├── class_imbalance.png
        ├── amount_distribution.png
        ├── confusion_matrix.png
        ├── roc_curve.png
        └── feature_importance.png
```

## How to Run the Project

**1. Clone the repository**

```bash
git clone https://github.com/15rahul10/OIBSIP.git
```

**2. Navigate to the project directory**

```bash
cd OIBSIP/DataAnalytics-L2-Task3-FraudDetection
```

**3. Install the required libraries**

```bash
pip install -r requirements.txt
```

**4. Launch Jupyter Notebook**

```bash
jupyter notebook
```

**5. Open and run**

`RahulJaiswal_L2_Task3.ipynb`

Make sure the dataset is downloaded from Kaggle and its path is correctly configured in the notebook.

## References

- [Credit Card Fraud Detection Dataset – Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
- [Scikit-learn Documentation](https://scikit-learn.org/stable/)
- [Imbalanced-learn – SMOTE Documentation](https://imbalanced-learn.org/stable/references/generated/imblearn.over_sampling.SMOTE.html)
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [Matplotlib Documentation](https://matplotlib.org/stable/)
- [Seaborn Documentation](https://seaborn.pydata.org/)

---

## Acknowledgement

This project was completed as part of the **Oasis Infobyte Internship Program (OIBSIP)** under the Data Analytics track.

**Project:** Level 2 – Task 3: Fraud Detection

**Author:** Rahul Jaiswal

---

