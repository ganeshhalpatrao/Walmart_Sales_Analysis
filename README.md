# Walmart Sales Analysis 📊

## Project Overview

This project explores Walmart's historical weekly sales data to understand sales patterns across different stores and departments.

Using Python and data visualization libraries, the project examines weekly sales trends, store performance, department-level performance, holiday effects, and external factors that may influence retail sales.

## Objectives

- Analyze weekly sales trends over time.
- Compare average sales performance across stores.
- Identify departments with higher and lower average weekly sales.
- Explore the relationship between holiday periods and sales.
- Examine external factors such as temperature, fuel prices, markdowns, CPI, and unemployment.
- Use data visualization to communicate patterns and relationships.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data analysis |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Analysis environment |

## Dataset Description

The repository contains the following datasets:

| File | Description |
|---|---|
| `train.csv` | Historical weekly sales data, including Weekly_Sales |
| `test.csv` | Store, department and date records without sales values |
| `features.csv` | External factors such as temperature, fuel price, markdowns, CPI and unemployment |
| `stores.csv` | Store information, including store type and size |
| `sampleSubmission.csv` | Sample submission structure |

The training dataset contains **421,570 records** and includes Store, Dept, Date, Weekly_Sales and IsHoliday columns.

## Analysis Performed

### 1. Data Understanding
- Loaded and explored the available datasets.
- Examined data types and statistical summaries.
- Checked missing values.
- Merged store and external feature information with sales data.

### 2. Weekly Sales Analysis
- Examined weekly sales patterns.
- Compared average weekly sales across different years.
- Used line plots to visualize sales trends.

### 3. Store Performance Analysis
- Calculated average weekly sales by store.
- Compared sales performance across stores.
- Used bar charts to visualize store-level differences.

### 4. Department Performance Analysis
- Calculated average weekly sales by department.
- Compared department-level sales performance.
- Visualized differences using bar charts and line plots.

### 5. Distribution Analysis
- Examined the distribution of weekly sales.
- Calculated skewness and kurtosis.
- Explored the distribution of positive sales after logarithmic transformation.

### 6. External Factors and Correlation
- Explored store size and store type.
- Examined external variables.
- Used a correlation heatmap to understand relationships between numerical features.

## Key Observations

The notebook explores several patterns, including:

- Differences in average weekly sales across stores.
- Variation in sales performance across departments.
- Weekly and seasonal sales patterns.
- Differences in store size across store types.
- Relationships between sales-related variables and external factors.

These observations are exploratory and are not presented as causal conclusions.

## Repository Structure

```text
Walmart_Sales_Analysis/
│
├── Walmart -- Data Analysis And Visualization .ipynb
├── train.csv
├── test.csv
├── features.csv
├── stores.csv
├── sampleSubmission.csv
└── README.md
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/ganeshhalpatrao/Walmart_Sales_Analysis.git
```

### 2. Navigate to the project folder

```bash
cd Walmart_Sales_Analysis
```

### 3. Install the required libraries

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### 4. Start Jupyter Notebook

```bash
jupyter notebook
```

### 5. Open the notebook

Open:

`Walmart -- Data Analysis And Visualization .ipynb`

Run the cells to explore the analysis.

## Conclusion

This project demonstrates the application of Python-based exploratory data analysis to retail sales data.

It covers data cleaning, dataset merging, statistical exploration, sales trend analysis, store and department comparisons, and data visualization.

The project provides practical experience in working with structured datasets and extracting meaningful patterns from retail sales information.

---

## Author

**Ganesh Halpatrao**

Finance & Data Analytics | Python | SQL | Business Intelligence

[GitHub Profile](https://github.com/ganeshhalpatrao)  
[LinkedIn](https://linkedin.com/in/ganesh-halpatrao)
