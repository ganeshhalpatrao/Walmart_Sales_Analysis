# Walmart Sales Analysis

## Project Overview

This project explores Walmart's historical weekly sales data to understand sales patterns across different stores and departments.

The analysis focuses on identifying sales trends, comparing store and department performance, and exploring the relationship between weekly sales, holidays, and external factors.

## Objectives

- Analyze weekly sales trends over time.
- Compare sales performance across stores and departments.
- Explore the impact of holidays on weekly sales.
- Examine external factors such as temperature, fuel prices, markdowns, CPI, and unemployment.
- Present insights through data analysis and visualizations.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset Description

The project uses four datasets:

| Dataset | Description |
|---|---|
| `train.csv` | Historical weekly sales data |
| `test.csv` | Records for which sales values are not provided |
| `features.csv` | External factors such as temperature, fuel price, markdowns, CPI, and unemployment |
| `stores.csv` | Store-related information |

The training dataset contains 421,570 records with fields including Store, Dept, Date, Weekly_Sales, and IsHoliday.

## Analysis Performed

1. Data loading and exploration
2. Data structure and statistical summary
3. Missing-value analysis
4. Weekly sales analysis
5. Store and department comparisons
6. Holiday-related sales analysis
7. Exploration of external factors
8. Data visualization

## Visualizations

The notebook uses Python visualization libraries to explore sales patterns and relationships in the dataset.

## Repository Structure

```text
Walmart_Sales_Analysis/
│
├── Walmart -- Data Analysis And Visualization .ipynb
├── train.csv
├── test.csv
├── features.csv
├── stores.csv
└── README.md
```

## How to Run

Clone the repository:

```bash
git clone https://github.com/ganeshhalpatrao/Walmart_Sales_Analysis.git
```

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

Open Jupyter Notebook:

```bash
jupyter notebook
```

Run `Walmart -- Data Analysis And Visualization .ipynb`.

## Conclusion

This project demonstrates the use of Python for exploratory data analysis and visualization of retail sales data. It explores weekly sales patterns, store and department performance, holiday effects, and external variables that may influence sales.

