# Retail Sales Performance Analysis

An end-to-end data analytics project analyzing retail sales, profitability, product performance, customer segments, and regional trends using Python, SQL, and data visualization.

## Project Overview

This project explores the Sample Superstore dataset to understand retail business performance and identify factors affecting sales and profitability.

The analysis focuses on discovering high-performing product categories, identifying loss-making sub-categories, evaluating discount impact, and understanding regional and customer segment performance.

## Problem Statement

Retail businesses generate large volumes of transaction data across products, customers, and regions. Without proper analysis, it becomes difficult to identify profitability issues, understand sales patterns, and make informed business decisions.

This project uses data analytics techniques to transform raw retail transaction data into meaningful business insights.

## Tech Stack & Workflow

**Python (Data Preparation & EDA) → SQL (Data Analysis) → Data Visualization (Business Insights)**

- **Python (Pandas, NumPy):** Performed data cleaning, preprocessing, exploratory data analysis, and KPI calculations.
- **SQL (MySQL):** Used querying and aggregation techniques to analyze sales, profit, product performance, and business trends.
- **Matplotlib & Seaborn:** Created visualizations to communicate sales patterns, profitability, and regional performance.
- **Jupyter Notebook:** Developed and documented the analysis workflow.
- **Git & GitHub:** Used for project version control and documentation.

## Dataset

The project uses the Sample Superstore retail dataset containing **10,194 records and 21 columns**.

Key attributes include:
- Order and shipping details
- Customer information and segments
- Product categories and sub-categories
- Sales, quantity, discount, and profit
- Regional and geographical information

## Key Performance Indicators

| Metric | Value |
|---|---:|
| Total Sales | 2,326,534.35 |
| Total Profit | 292,296.81 |
| Total Orders | 5,111 |
| Unique Customers | 804 |
| Profit Margin | 12.56% |

## Key Business Insights

- **Technology** generated the highest category sales and profit.
- **Furniture** recorded substantial sales but comparatively low profitability.
- Higher discount levels were associated with negative average profits.
- The **West region** recorded the highest sales and profit.
- The **Central region** had the lowest regional profit margin.
- Tables, Bookcases, and Supplies were identified as loss-making sub-categories.
- Sales generally increased toward the fourth quarter.

## Visualizations & Dashboard

The project includes visualizations covering:

1. **Category Performance** — Comparison of sales and profit across product categories.
2. **Monthly Sales Trend** — Analysis of monthly sales patterns.
3. **Monthly Profit Trend** — Tracking profitability over time.
4. **Regional Profitability** — Comparison of profit margins across regions.
5. **Sub-category Profitability** — Identification of profitable and loss-making sub-categories.

A consolidated dashboard brings together the major findings for easier interpretation.

## Project Structure

```text
Retail_Sales_Performance_Analysis/
│
├── Dataset/
│   ├── sample_-_superstore.xls
│   └── superstore.csv
│
├── charts/
│   ├── Category Sales vs Proft.png
│   ├── monthly_profit_trend.png
│   ├── monthly_sales_trend.png
│   ├── regional_profit_margin.png
│   └── subcategory_profitability.png
│
├── notebooks/
│   └── retail_analysis.ipynb
│
├── Dashboard_Full.png
├── README.md
└── .gitignore
```

## How to Run

1. Clone this repository.
2. Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter xlrd
```

3. Open the project in VS Code or Jupyter Notebook.
4. Open the notebook inside the `notebooks` folder.
5. Run the notebook cells to explore the analysis.

## Conclusion

This project demonstrates practical data analytics skills, including data cleaning, exploratory data analysis, SQL querying, KPI analysis, and data visualization.

The findings highlight how retail transaction data can help businesses understand profitability, evaluate product performance, and make better data-driven decisions.

## Author

**Shanmitha**

B.Tech Computer Science and Engineering student interested in Data Analytics, business intelligence, and data-driven problem-solving.

**GitHub:** [Shanmitha24](https://github.com/Shanmitha24)

**Project Repository:** [Retail Sales Performance Analysis](https://github.com/Shanmitha24/Retail_Sales_Performance_Analysis)
