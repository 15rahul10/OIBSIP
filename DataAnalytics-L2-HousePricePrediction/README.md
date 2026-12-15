# 🏡 House Price Prediction Using Linear Regression

### Oasis Infobyte Internship – Data Analytics | Level 2 · Task 1

## 📌 Project Overview

This project focuses on predicting residential property prices using Machine Learning techniques, primarily Linear Regression and Ridge Regression.

The project uses the Melbourne Housing dataset to explore the factors influencing property prices, perform data cleaning and preprocessing, develop predictive models, and evaluate their performance using standard regression metrics.

The objective is to build an end-to-end regression workflow using Python and Scikit-learn.

## 🎯 Objectives

- Perform Exploratory Data Analysis (EDA) on housing data.
- Identify important features influencing property prices.
- Handle missing values and prepare data for modelling.
- Apply One-Hot Encoding to categorical variables.
- Build a Linear Regression model.
- Evaluate model performance using regression metrics.
- Analyse model coefficients and residuals.
- Compare Linear Regression with Ridge Regression.

## 📂 Dataset

**Dataset:** Melbourne Housing Dataset  
**File:** `Melbourne_housing_FULL.csv`

The dataset contains information about residential properties in Melbourne, including:

- Property location and suburb
- Number of rooms and bedrooms
- Bathrooms and car spaces
- Land size
- Property distance from the city
- Property type
- Sale date and price

**Target Variable:** `Price`

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine Learning |
| Jupyter Notebook | Development environment |

## ⚙️ Project Workflow

### 1. Data Loading and Exploration
- Loaded the Melbourne Housing dataset.
- Examined dataset structure and data types.
- Analysed descriptive statistics.
- Checked missing values and duplicate records.

### 2. Data Cleaning and Preprocessing
- Removed duplicate records.
- Handled invalid construction-year values.
- Converted zero BuildingArea values into missing values.
- Investigated suspicious property records.
- Handled missing numerical and categorical values using imputation.
- Applied One-Hot Encoding to categorical features.

### 3. Exploratory Data Analysis
- Analysed the distribution of house prices.
- Investigated numerical feature distributions.
- Examined outliers and unusual records.
- Generated a correlation heatmap.
- Studied relationships between property features and prices.

### 4. Feature Selection

Selected features included:

- Suburb
- Rooms
- Type
- Method
- Distance
- Bedroom2
- Bathroom
- Car
- Landsize
- CouncilArea
- Regionname
- Latitude and Longitude
- Propertycount
- SaleYear and SaleMonth

PropertyAge was investigated as a potential feature but excluded from the final model because YearBuilt contained a substantial proportion of missing values.

### 5. Model Development

Two regression algorithms were implemented:

- **Linear Regression:** Baseline predictive model.
- **Ridge Regression:** Regularized regression model to reduce the effect of large coefficients.

The dataset was divided into:
- Training data: 80%
- Testing data: 20%

### 6. Model Evaluation

The models were evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

### 7. Model Visualization and Interpretation

- Actual vs Predicted Price scatter plot
- Residual plot
- Correlation heatmap
- Regression coefficient analysis
- Ridge Regression comparison

## 📊 Model Performance

| Evaluation Metric | Linear Regression | Ridge Regression |
|---|---:|---:|
| MAE | ₹239,832.08 | ₹236,351.51 |
| MSE | 155,168,321,117.11 | 153,285,932,147.77 |
| RMSE | ₹393,914.10 | ₹391,517.47 |
| R² Score | 0.6369 | 0.6413 |

**Best Model:** Ridge Regression (Alpha = 10)

Ridge Regression achieved an R² score of approximately 64.13% on the test dataset.

## 🔍 Key Findings

- Property location and suburb are important factors in house price prediction.
- Rooms, bedrooms and bathrooms show positive relationships with property prices.
- Ridge Regression slightly improved the baseline Linear Regression performance.
- Residual analysis helped identify prediction errors and possible patterns.
- Model coefficients provided insights into the relative contribution of selected features.

## 📁 Repository Structure


```text
OIBSIP/
└── DataAnalytics-L2-HousePricePrediction/
    │
    ├── RahulJaiswal_L2_Task1.ipynb
    │
    ├── README.md
    │
    ├── Melbourne_housing_FULL.csv
    │
    └── screenshots/
        ├── README.md
        ├── 01-Price-Distribution.png
        ├── 02-Correlation-Heatmap.png
        ├── 03-Actual-vs-Predicted.png
        ├── 04-Residual-Plot.png
        ├── 05-Model-Performance.png
        └── 06-Coefficient-Analysis.png
```


## ▶️ How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

3. Ensure the dataset `Melbourne_housing_FULL.csv` is available in the notebook's working directory.
4. Open Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `RahulJaiswal_L2_Task1.ipynb`.
6. Run the notebook cells sequentially.

## 🎓 Learning Outcomes

Through this project, I gained practical experience in:

- Data cleaning and preprocessing.
- Exploratory Data Analysis.
- Feature selection and engineering.
- Regression modelling using Scikit-learn.
- Model evaluation and interpretation.
- Regularization and cross-validation.
- Data visualization and analytical reporting.

## 👨‍💻 Author

**Rahul Jaiswal**  
Data Analytics Intern  
Oasis Infobyte Internship Program

---

