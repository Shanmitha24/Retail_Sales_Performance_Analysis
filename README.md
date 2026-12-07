# Retail Sales Performance Analysis

## Project Overview
An end-to-end retail sales analysis project using Python, SQL, and data visualization to identify business trends, evaluate product performance, and generate actionable insights from retail sales data.

## Objectives
- Analyze overall sales and profitability.
- Identify top-performing and loss-making products.
- Understand regional and customer segment performance.
- Examine the impact of discounts on profitability.
- Track monthly and quarterly sales trends.

## Tools & Technologies
- **Python:** Pandas, NumPy, Matplotlib, Seaborn
- **SQL:** MySQL
- **Jupyter Notebook:** Data analysis
- **Git & GitHub:** Version control

## Dataset
The project uses the Sample Superstore retail dataset containing 10,194 records and 21 columns, including order details, customer segments, product categories, sales, discounts, and profit.

## Key Performance Indicators

| Metric | Value |
|---|---:|
| Total Sales | 2,326,534.35 |
| Total Profit | 292,296.81 |
| Total Orders | 5,111 |
| Unique Customers | 804 |
| Profit Margin | 12.56% |

## Key Business Insights
- Technology generated the highest category sales and profit.
- Furniture had comparatively low profitability despite substantial sales.
- Higher discount levels (30%–80%) were associated with negative average profits.
- The West region recorded the highest sales and profit.
- The Central region had the lowest regional profit margin.
- Tables, Bookcases, and Supplies were among the loss-making sub-categories.
- Sales generally increased toward the fourth quarter.

## Dashboard Preview

![Retail Sales Dashboard](Dashboard_Full.png)

## Project Structure

```text
Retail/
├── Dataset/
│   ├── sample_-_superstore.xls
│   └── superstore.csv
├── charts/
│   ├── Category Sales vs Proft.png
│   ├── monthly_profit_trend.png
│   ├── monthly_sales_trend.png
│   ├── regional_profit_margin.png
│   └── subcategory_profitability.png
├── notebooks/
│   └── retail_analysis.ipynb
├── Dashboard_Full.png
└── .gitignore
```

## How to Run
1. Clone this repository.
2. Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter xlrd
```

3. Open the project in VS Code or Jupyter Notebook.
4. Run the analysis notebook inside the `notebooks` folder.

## Conclusion
This project demonstrates practical skills in data cleaning, exploratory data analysis, SQL querying, business analysis, and data visualization. It highlights how data-driven insights can support better retail business decisions.
