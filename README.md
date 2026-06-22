# SLR-Evaluation-
Simple Linear Regression Evaluation
# Marketing ROI Analysis Using Simple Linear Regression

## Project Overview

This project applies Simple Linear Regression to evaluate the effectiveness of different marketing channels in driving sales performance. Using Python and statistical modeling techniques, the analysis identifies the advertising channel with the strongest relationship to sales and provides data-driven recommendations for marketing budget allocation.

The project demonstrates the complete data analysis workflow, including data cleaning, exploratory data analysis (EDA), correlation analysis, regression modeling, diagnostic testing, and business interpretation.

## Objectives

* Load and explore the marketing dataset.
* Handle missing values and prepare data for analysis.
* Perform exploratory data analysis using visualizations.
* Identify the advertising channel most strongly correlated with sales.
* Build a Simple Linear Regression model using Ordinary Least Squares (OLS).
* Evaluate regression assumptions using diagnostic plots.
* Interpret model performance metrics and statistical outputs.
* Provide business recommendations for marketing investment decisions.

## Dataset

The dataset contains information on marketing expenditure across multiple advertising channels and corresponding sales outcomes.

### Variables

* TV Advertising Budget
* Radio Advertising Budget
* Social Media Advertising Budget
* Sales Revenue

## Tools and Technologies

* Python
* Jupyter Notebook
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Statsmodels

## Installation

Install the required Python libraries before running the notebook:

```bash
pip install pandas numpy matplotlib seaborn statsmodels
```

## Project Structure

```text
SLR-Evaluation/
│
├── regression_analysis.ipynb
├── marketing_and_sales_data_evaluate_lr.csv
├── README.md
└── requirements.txt
```

## Methodology

### 1. Data Loading and Cleaning

* Imported the dataset into a Pandas DataFrame.
* Inspected data types and dataset structure.
* Checked for missing values and inconsistencies.

### 2. Exploratory Data Analysis (EDA)

* Generated summary statistics.
* Visualized relationships between advertising channels and sales.
* Examined variable distributions and trends.

### 3. Correlation Analysis

* Calculated correlation coefficients between advertising channels and sales.
* Identified the strongest predictor variable for regression modeling.

### 4. Simple Linear Regression

* Selected the most highly correlated advertising channel as the independent variable.
* Used Statsmodels Ordinary Least Squares (OLS) regression.
* Evaluated model performance and statistical significance.

### 5. Model Diagnostics

Diagnostic plots were used to assess:

* Linearity
* Normality of residuals
* Homoscedasticity

### 6. Interpretation

The model outputs were interpreted using:

* R-squared
* Regression coefficients
* P-values
* Residual analysis

## Key Findings

* The selected advertising channel demonstrated the strongest relationship with sales.
* The regression model quantified the expected change in sales associated with increases in advertising expenditure.
* Statistical testing confirmed whether the relationship was significant.
* The findings support data-driven marketing budget allocation decisions.

## Business Recommendation

Based on the regression analysis, marketing resources should be prioritized toward the advertising channel that exhibits the strongest positive and statistically significant relationship with sales performance. Increasing investment in this channel is expected to generate a higher return on marketing expenditure compared to alternative channels.

## Author

**Kolo Zachariah Joseph**

* Data Analyst
* Python | SQL | Excel
* LinkedIn: https://www.linkedin.com/in/zachariah-kolo-4ba11a237

## License

This project is for educational and portfolio purposes.
