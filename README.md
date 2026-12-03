# Statistics_Customer

# Customer Behaviour Analysis – Statistics Project

## Project Overview

The objective of this project is to analyse customer behaviour using statistical and mathematical tools in Python to identify factors affecting customer retention and churn.

This project explores customer purchasing patterns, spending behaviour, product categories, regional differences and email campaign performance.

## Dataset Description

**Dataset Name:** `customer_behavior.csv`

The dataset contains the following columns:

1. CustomerID
2. Gender
3. Region
4. PurchaseAmount
5. ProductCategory
6. Churn (Yes/No)
7. CampaignGroup (A/B)

## Project Objectives

The project aims to answer the following 10 statistical questions:

1. What is the average, median, and mode of PurchaseAmount?
2. Are there any outliers in the PurchaseAmount data?
3. Is there any skewness or kurtosis in the PurchaseAmount distribution?
4. Is there a significant difference in spending between male and female customers?
5. Is there a relationship between ProductCategory and customer churn?
6. Does PurchaseAmount vary significantly across different regions?
7. Which email campaign (A or B) performed better in terms of average PurchaseAmount?
8. Can we assume PurchaseAmount follows a normal distribution?
9. What insights can we gain by applying the Central Limit Theorem?
10. What is the 95% confidence interval for the average PurchaseAmount?

## Technologies and Libraries Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy

## Statistical Methods Used

- Descriptive Statistics
- Mean, Median and Mode
- Interquartile Range (IQR)
- Outlier Detection
- Skewness and Kurtosis
- Independent T-Test
- Chi-Square Test
- One-Way ANOVA
- Histogram
- Central Limit Theorem
- Confidence Interval (95%)

## Project Workflow

1. Import the required Python libraries.
2. Load the customer behaviour dataset.
3. Explore the dataset using Pandas.
4. Identify missing values and duplicate records.
5. Perform descriptive statistical analysis.
6. Detect outliers using the IQR method.
7. Analyse skewness and kurtosis.
8. Perform hypothesis testing.
9. Visualise data using graphs and plots.
10. Apply the Central Limit Theorem.
11. Calculate the 95% confidence interval.
12. Interpret the results and provide conclusions.

## Key Insights

- Analysed customer purchasing behaviour using descriptive statistics.
- Identified potential outliers in purchase amounts.
- Compared spending patterns between male and female customers.
- Investigated the relationship between product categories and customer churn.
- Compared customer spending across different regions.
- Evaluated the performance of two email campaigns.
- Examined the normality of purchase amount distribution.
- Applied the Central Limit Theorem to understand sampling distributions.
- Estimated the population mean using a 95% confidence interval.

## Installation

Install the required Python libraries using:

```bash
pip install pandas numpy matplotlib seaborn scipy
```

## How to Run the Project

1. Download the project files.
2. Keep `customer_behavior.csv` and the Jupyter Notebook in the same folder.
3. Open Jupyter Notebook.
4. Open the project notebook.
5. Run all cells sequentially to reproduce the analysis and visualisations.

## Conclusion

This project demonstrates the application of statistical techniques in analysing customer behaviour. The findings help understand purchasing patterns, compare customer groups, evaluate marketing campaigns and investigate potential factors associated with customer churn.

Statistical analysis provides a foundation for making data-driven business decisions and developing future customer retention strategies.

## Author

**Name:** Nived Kunhi Puthiyaveettil

**Project:** Module End Assignment 3 – Statistics

**Domain:** Data Science and Analytics
