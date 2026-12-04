# E-Commerce Data Analysis

## Project Overview
An exploratory data analysis project using Python to analyze an online retail transaction dataset. The project covers data exploration, data cleaning, sales analysis, and data visualization.

## Objectives
- Explore and understand retail transaction data.
- Clean missing values and duplicate records.
- Analyze revenue by product, country, and month.
- Identify top-selling products.
- Study customer purchasing patterns.
- Visualize business insights using Matplotlib.

## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Jupyter Notebook

## Project Structure

```text
E-Commerce-Data-Analysis/
│
├── data/
│   ├── Online Retail 1.csv
│   └── cleaned_online_retail.csv
│
├── data_exploration.ipynb
├── data_cleaning.ipynb
├── sales_analysis.ipynb
├── visualisation.ipynb
├── README.md
└── requirements.txt
```

## Analysis Performed

### 1. Data Exploration
- Dataset dimensions and data types
- Missing values
- Duplicate records
- Unique values and descriptive statistics

### 2. Data Cleaning
- Removed duplicate records
- Handled missing essential fields
- Converted invoice dates
- Identified cancellations and returns
- Created a revenue column

### 3. Sales Analysis
- Total revenue analysis
- Top 10 products by revenue
- Top 10 countries by revenue
- Top 10 customers by revenue
- Monthly revenue trends
- Average Order Value
- Repeat customer analysis

### 4. Data Visualization
Created four visualizations using Matplotlib:
- Monthly Revenue Trend
- Top 10 Products by Revenue
- Top 10 Countries by Revenue
- Top 10 Products by Quantity Sold

## Key Findings

- Net transaction revenue: approximately £9.73 million.
- The United Kingdom contributed approximately 84% of net revenue.
- November 2011 was the strongest month in the dataset.
- PAPER CRAFT, LITTLE BIRDIE was the highest-selling product by quantity.
- The identified repeat-customer percentage was 65.57%.

## Learning Outcomes

Through this project, I practiced:
- Data manipulation using Pandas
- Numerical analysis using NumPy
- Data cleaning and preprocessing
- Grouping and aggregation
- Exploratory Data Analysis (EDA)
- Data visualization using Matplotlib
- Interpreting business data and extracting insights

## Future Improvements
- Customer segmentation
- Product performance analysis
- More detailed customer retention analysis
- Interactive dashboards
- Predictive sales analysis

## Author
Created as a practical Data Analytics learning project.