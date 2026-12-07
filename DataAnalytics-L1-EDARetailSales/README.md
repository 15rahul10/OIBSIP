# Retail Sales Exploratory Data Analysis (EDA)

**Oasis Infobyte – Data Analytics Internship | Task 1**

## 1. Project Overview
This project performs Exploratory Data Analysis (EDA) on retail sales data to identify sales trends, customer purchasing behaviour, product performance and actionable business insights.

## 2. Objectives
- Analyze monthly and quarterly sales trends.
- Understand customer demographics.
- Identify top 10 products by revenue.
- Analyze revenue across product categories.
- Explore correlations between numerical variables.
- Provide actionable business recommendations.

## 3. Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## 4. Datasets
Two datasets were used for separate analyses:

**Dataset 1: Retail Sales Dataset**
- 1,000 transactions
- Customer ID, Gender, Age and Date
- Product Category, Quantity and Price per Unit
- Total Amount

**Dataset 2: Superstore Sales Dataset**
- Product Name
- Product Category and Sub-Category
- Sales
- Customer and Order information

The datasets were analyzed separately and their sales figures were not combined.

## 5. Analysis Performed
1. Data loading and inspection
2. Missing-value analysis
3. Descriptive statistics
4. Monthly sales trend analysis
5. Quarterly sales trend analysis
6. Customer age group distribution
7. Gender distribution
8. Revenue by product category
9. Top 10 products by revenue
10. Correlation heatmap
11. Sales comparison by gender

## 6. Key Findings
- May 2023 recorded the highest monthly revenue in the first dataset.
- Q4 2023 recorded the highest complete-quarter revenue of 126,190.
- Customers aged 46–55 formed the largest age group.
- Electronics generated the highest category revenue.
- Female customers generated slightly higher revenue than male customers.
- Price per Unit and Total Amount showed a strong positive correlation of approximately 0.85.
- Canon imageCLASS 2200 Advanced Copier ranked first in the Superstore product revenue analysis.

## 7. Business Recommendations
- Develop promotional campaigns during low-performing sales periods.
- Maintain sufficient inventory for high-revenue categories.
- Target customer segments based on purchasing behaviour.
- Optimize product pricing strategies.
- Analyze customer demand for high-revenue products.

## 8. Project Structure

```text
DataAnalytics-L1-EDARetailSales/
│
├── README.md
├── RahulJaiswal_Task1.ipynb
├── retail_sales_dataset.csv
├── superstore_sales.txt
│
└── Screenshots/
    ├── README.md
    ├── monthly_sales.png
    ├── quarterly_sales.png
    ├── age_distribution.png
    ├── gender_distribution.png
    ├── category_revenue.png
    ├── correlation_heatmap.png
    └── top_10_products.png
```

## 9. How to Run
1. Install Python and Jupyter Notebook.
2. Install the required libraries:
   `pip install pandas numpy matplotlib seaborn`
3. Download or clone the project repository.
4. Keep both datasets in the same directory as the notebook.
5. Open `RahulJaiswal_Task1.ipynb` in Jupyter Notebook.
6. Run all cells.

## 10. Conclusion
This project demonstrates the application of Python-based exploratory data analysis to understand retail sales performance, customer demographics and product revenue.

The findings provide useful insights for improving inventory planning, marketing strategies and business decision-making.

**Project completed as part of the Oasis Infobyte Data Analytics Internship.**
