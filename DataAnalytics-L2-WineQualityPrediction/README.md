# Wine Quality Prediction Using Machine Learning

\<p align="center">   \<strong>Oasis Infobyte Data Analytics Internship | Level 2 – Task 2\</strong> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/Python-3.x-blue?logo=python](https://img.shields.io/badge/Python-3.x-blue?logo=python)" />   \<img src="[https://img.shields.io/badge/Machine%20Learning-Classification-orange](https://img.shields.io/badge/Machine%20Learning-Classification-orange)" />   \<img src="[https://img.shields.io/badge/Scikit--learn-Models-f7931e?logo=scikitlearn](https://img.shields.io/badge/Scikit--learn-Models-f7931e?logo=scikitlearn)" />   \<img src="[https://img.shields.io/badge/Status-Completed-success](https://img.shields.io/badge/Status-Completed-success)" /> \</p>

## 📌 Project Overview

This project focuses on predicting wine quality categories using Machine Learning classification algorithms based on physicochemical properties.

The analysis uses the Red Wine Quality dataset from the UCI Machine Learning Repository. It explores relationships between chemical characteristics and wine quality, handles class imbalance, and evaluates three classification algorithms to identify their predictive performance.

## 🎯 Objectives

- Analyze the physicochemical properties of red wine.
- Perform Exploratory Data Analysis (EDA).
- Identify class imbalance in wine quality scores.
- Transform quality scores into meaningful classification categories.
- Train and evaluate multiple Machine Learning classifiers.
- Compare model performance using evaluation metrics.
- Identify important features influencing model predictions.

## 🛠️ Tech Stack

| Technology       | Purpose                   |
| ---------------- | ------------------------- |
| Python           | Programming language      |
| Pandas           | Data manipulation         |
| NumPy            | Numerical operations      |
| Matplotlib       | Data visualization        |
| Seaborn          | Statistical visualization |
| Scikit-learn     | Machine Learning          |
| Jupyter Notebook | Development environment   |

## 📂 Dataset

**Dataset:** Red Wine Quality Dataset

**Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/186/wine+quality)

The dataset contains physicochemical measurements of red wine samples, including:

- Fixed Acidity
- Volatile Acidity
- Citric Acid
- Residual Sugar
- Chlorides
- Free Sulfur Dioxide
- Total Sulfur Dioxide
- Density
- pH
- Sulphates
- Alcohol

**Target Variable:** Wine Quality

The original quality scores range from 3 to 8.

## 🔍 Exploratory Data Analysis (EDA)

The following analyses were performed:

- Dataset structure and statistical summary.
- Missing value and duplicate record analysis.
- Wine quality score distribution.
- Chemical feature distribution using histograms.
- Correlation analysis using a heatmap.
- Identification of relationships between chemical properties and wine quality.

## ⚖️ Class Imbalance Analysis

The dataset contains an imbalanced distribution of quality scores.

Quality scores 5 and 6 represent approximately 81.83% of the dataset, while scores 3 and 8 are significantly underrepresented.

To address this challenge:

- Quality scores were grouped into three categories.
- Class weighting was applied to the classification models.
- Stratified train-test splitting was used to preserve class proportions.

## ⚙️ Feature Engineering

The original wine quality scores were transformed into three classification categories.

| Category | Quality Scores |
| -------- | -------------- |
| Low      | 3–4            |
| Medium   | 5–6            |
| High     | 7–8            |

**Why 3-Class Classification?**

Three-class classification was selected to preserve meaningful quality levels while simplifying the prediction problem. It also provides more detailed information than a binary Good/Bad classification.

## 🧹 Data Preprocessing

The following preprocessing steps were implemented:

1. Checked missing values and duplicate records.
2. Removed duplicate records.
3. Separated independent features and target variable.
4. Split the dataset into training and testing sets.
5. Applied stratified sampling.
6. Standardized features for SGD and SVC models.

**Train-Test Split:** 80% Training | 20% Testing

**Random State:** 42

## 🤖 Machine Learning Models

Three classification algorithms were implemented and evaluated:

### 1. Random Forest Classifier

An ensemble learning algorithm that combines multiple decision trees to improve classification performance.

### 2. Stochastic Gradient Descent (SGD) Classifier

A linear classification algorithm that optimizes model parameters using stochastic gradient descent.

### 3. Support Vector Classifier (SVC)

A classification algorithm that identifies decision boundaries between different classes using support vectors.

## 📊 Model Evaluation

The models were evaluated using:

- Accuracy Score
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Macro F1-Score
- Weighted F1-Score

### Model Performance Comparison

| Model          | Accuracy | Macro F1-Score | Weighted F1-Score |
| -------------- | -------: | -------------: | ----------------: |
| Random Forest  |   81.99% |         0.4167 |            0.7803 |
| SGD Classifier |   74.26% |         0.5538 |            0.7690 |
| SVC            |   70.96% |         0.5681 |            0.7471 |

### Key Findings

- Random Forest achieved the highest accuracy of **81.99%**.
- SVC achieved the highest Macro F1-Score of **0.5681**.
- SGD achieved a Macro F1-Score of **0.5538**.
- Random Forest struggled to identify the minority Low category.
- SVC provided better balanced performance across the three categories according to Macro F1-Score.

## 📈 Feature Importance Analysis

Random Forest feature importance was used to identify the most influential features in the model.

**Top 3 Important Features:**

1. Sulphates
2. Alcohol
3. Volatile Acidity

These features received the highest relative importance scores in the Random Forest model.

## 📊 Visualizations

The notebook includes the following visualizations:

- Wine Quality Score Distribution
- Chemical Feature Distribution
- Correlation Heatmap
- Quality Category Distribution
- Confusion Matrices for All Three Models
- Random Forest Feature Importance
- Model Performance Comparison

## 📁 Project Structure

```text
DataAnalytics-L2-Wine-Quality-Prediction/
│
├── dataset/
│   └── winequality-red.csv
│
├── Screenshots/
│   ├── Quality_Distribution.png
│   ├── Correlation_Heatmap.png
│   ├── Confusion_Matrix.png
│   ├── Feature_Importance.png
│   └── Model_Comparison.png
│
├── RahulJaiswal_L2_Task2.ipynb
│
└── README.md
```

## 🏁 Conclusion

This project demonstrates the use of Machine Learning classification algorithms to predict wine quality based on physicochemical properties.

Among the three models, Random Forest achieved the highest overall accuracy, while SVC achieved the highest Macro F1-Score.

SVC is a promising candidate when balanced performance across classes is important. However, all three models show limitations in predicting minority categories.

Further hyperparameter tuning, validation, and improvements in minority-class prediction would be necessary before deployment.

## 👨‍💻 Author

**Rahul Jaiswal**

B.Sc. Information Technology

Data Analytics Intern – Oasis Infobyte (OIBSIP)

---

\<p align="center">
&#x20; \<strong>Oasis Infobyte Internship | Task 2 – Wine Quality Prediction\</strong>
\</p>
