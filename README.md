# 🍽️ Zomato Exploratory Data Analysis (EDA)

## 📌 Project Overview

This project performs Exploratory Data Analysis (EDA) on Zomato restaurant data using Python.

The goal is to analyze restaurant information, find meaningful patterns, and answer business questions using data analysis and visualization.

It covers data exploration, cleaning, statistical analysis, and visualization of restaurant ratings, customer votes, online ordering trends, table booking availability, and approximate dining costs.

> This is a learning project built to practice Data Analytics with Python.

## 🎯 Project Objectives

- Explore and understand restaurant-related data.
- Clean and preprocess the dataset.
- Analyze restaurant ratings and customer votes.
- Identify popular restaurant categories.
- Compare online and offline ordering trends.
- Analyze table booking availability.
- Compare average ratings across restaurant types.
- Explore approximate cost for two people.
- Solve business problems using data-driven analysis.

## 🛠️ Tech Stack & Tools

| Technology | Purpose |
|---|---|
| Python | Programming and data analysis |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical data visualization |
| Jupyter Notebook | Interactive development and analysis |

## 📂 Dataset Information

The dataset contains **148 records** and **7 columns**.

| Column | Description |
|---|---|
| Restaurant Name | Name of the restaurant |
| Online_Order | Whether online ordering is available |
| Book_Table | Whether table booking is available |
| Rate | Restaurant rating |
| Votes | Number of customer votes |
| Approx_Cost(For Two People) | Approximate cost for two people |
| Listed_In(Type) | Restaurant category |

## 🧹 Data Cleaning & Preprocessing

- Converted ratings to numeric values by removing the `/5` format.
- Standardized column names to lowercase.
- Renamed the approximate cost column to `cost`.
- Checked for missing values and duplicate records.
- Inspected dataset structure and statistical summaries.

**Data quality check:** 148 records, 7 columns, 0 missing values, 0 duplicates.

## 📊 Business Problems Solved

1. **Votes per restaurant type:** `groupby()` and `sum()` on total votes per category.
2. **Restaurants offering table booking:** `value_counts()` with a pie chart.
3. **Top 5 restaurants by votes:** `nlargest()` with a horizontal bar chart.
4. **Rating vs. votes relationship:** scatter plot, correlation, and covariance.
5. **Average rating per restaurant type:** `groupby()` and `agg()`.
6. **Most common restaurant type:** Seaborn `countplot()`.
7. **Most common ratings:** histogram of the rating distribution.
8. **Highest average cost for two:** `groupby()` and `mean()` per category.
9. **Online vs. offline ordering ratings:** box plots.
10. **Offline ordering by restaurant type:** pivot table with a Seaborn heatmap.

## 📈 Key Concepts Practiced

- Data loading and exploration
- Data cleaning and preprocessing
- GroupBy and aggregation
- Sorting and filtering
- Correlation and covariance
- Pivot tables
- Data visualization
- Business problem solving

## 📁 Project Structure

```
Zomato-Data-Analysis-Project/
│
├── Zomato EDA Project.ipynb
├── zomato_data.csv
└── README.md
```

## ⚙️ Installation & Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/Anu2002Ag/Zomato-Data-Analysis-Project.git
   ```
2. Go to the project folder:
   ```bash
   cd Zomato-Data-Analysis-Project
   ```
3. Install the libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
4. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
5. Open `Zomato EDA Project.ipynb` and run the cells.

Make sure `zomato_data.csv` is in the same folder as the notebook.

## 🚀 Future Improvements

- Deeper statistical analysis.
- More business questions and insights.
- Better visualizations.
- An interactive dashboard using Streamlit or Power BI.
- A written summary of key findings and recommendations.

## 🙏 Credits

This project is based on the original work by [Aagman Tiwari](https://github.com/AagmanTiwari/Zomato-Data-Analysis-Project). This repository is my copy for learning and practice.

## 👨‍💻 Author

**Anu2002Ag** — [GitHub](https://github.com/Anu2002Ag)