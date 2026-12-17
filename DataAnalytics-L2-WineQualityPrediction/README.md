# 🍷 Wine Quality Prediction Using Machine Learning

## 📌 Project Overview

This project focuses on predicting wine quality based on its physicochemical properties using Machine Learning classification algorithms.

The objective is to analyze the Wine Quality dataset, perform Exploratory Data Analysis (EDA), engineer quality categories, and train and compare three classification models.

## 🎯 Objective

To predict wine quality categories (Low, Medium, and High) using chemical properties such as acidity, alcohol, density, sulphates, and other physicochemical features.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## 📂 Dataset

**Source:** UCI Machine Learning Repository – Wine Quality Dataset

**Dataset Used:** Red Wine Quality Dataset (`winequality-red.csv`)

The dataset contains physicochemical properties of red wine samples and their corresponding quality scores.

## ⚙️ Project Workflow

1. Dataset Loading and Inspection
2. Data Cleaning and Duplicate Removal
3. Exploratory Data Analysis (EDA)
4. Quality Score Distribution Analysis
5. Class Imbalance Analysis
6. Feature Engineering – Quality Binning
7. Train-Test Split with Stratification
8. Feature Scaling
9. Model Training
10. Model Evaluation
11. Feature Importance Analysis
12. Model Comparison and Conclusion

## 🧠 Feature Engineering

Original wine quality scores were grouped into three categories:

| Category | Quality Score |
|---|---|
| Low | 3–4 |
| Medium | 5–6 |
| High | 7–8 |

Three-class classification was selected to preserve meaningful quality levels while simplifying the prediction task.

## 🤖 Machine Learning Models

Three classification algorithms were implemented:

- Random Forest Classifier
- Stochastic Gradient Descent (SGD) Classifier
- Support Vector Classifier (SVC)

## 📊 Model Performance Comparison

| Model | Accuracy | Macro F1-Score |
|---|---:|---:|
| Random Forest | 81.99% | 0.4167 |
| SGD Classifier | 74.26% | 0.5538 |
| SVC | 70.96% | 0.5681 |

**Key Findings:**
- Random Forest achieved the highest accuracy.
- SVC achieved the highest Macro F1-score.
- Class imbalance affected the prediction of minority categories.
- Sulphates, alcohol, and volatile acidity were the most important features according to Random Forest feature importance.

## 📈 Visualizations

The project includes:

- Wine Quality Distribution
- Chemical Feature Distributions
- Correlation Heatmap
- Quality Category Distribution
- Confusion Matrices
- Random Forest Feature Importance
- Model Performance Comparison

## 📁 Project Structure

```text
DataAnalytics-L2-Wine-Quality-Prediction/
│
├
│── winequality-red.csv
│
├── Screenshots/
│   ├── Quality_Distribution.png
│   ├── Correlation_Heatmap.png
│   ├── Confusion_Matrix.png
│   |── Feature_Importance.png
|   |── Model Performance Comparison.png
│
├── RahulJaiswal_L2_Task2.ipynb
└── README.md
```

## 🏁 Conclusion

The project demonstrates the application of machine learning classification techniques to wine quality prediction.

Random Forest achieved the highest accuracy of 81.99%, while SVC achieved the highest Macro F1-score of 0.5681.

SVC is a promising candidate when balanced performance across classes is important. However, further hyperparameter tuning and validation are required before considering deployment.

## 👨‍💻 Author

**Rahul Jaiswal**

B.Sc. Information Technology

Data Analytics Intern – Oasis Infobyte (OIBSIP)

## 🔗 Dataset Reference

[UCI Machine Learning Repository – Wine Quality Dataset](https://archive.ics.uci.edu/dataset/186/wine+quality)
