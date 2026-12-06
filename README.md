[README.md](https://github.com/user-attachments/files/35937746/README.md)
# 📊 Python Data Analysis & Visualization: Pandas, Matplotlib & Seaborn

Class notes and assignments on data cleaning, analysis and visualization in Python. The repository starts with Matplotlib basics, moves through four Seaborn classes, and ends with three hands-on assignments on real-world style datasets (movies, Superstore sales and hotel bookings).

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Plotting-11557c)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Viz-4c72b0)
![Jupyter](https://img.shields.io/badge/Notebook-Jupyter%20%2F%20Colab-orange?logo=jupyter&logoColor=white)

---

## 📚 Table of Contents

- [What's Inside](#-whats-inside)
- [Repository Structure](#-repository-structure)
- [Class Notebooks](#-class-notebooks)
- [Assignments](#-assignments)
- [Plot Cheat Sheet](#-plot-cheat-sheet)
- [Datasets](#-datasets)
- [Getting Started](#-getting-started)
- [Learning Path](#-suggested-learning-path)

---

## 🎯 What's Inside

| Area | Topics |
|---|---|
| **Matplotlib** | Line plots, labels and titles, legends, grids, figure size and DPI, subplots, inset axes, line styles, markers, scatter, histogram, boxplot |
| **Seaborn: Relational** | `scatterplot`, `lineplot`, styling and colour palettes |
| **Seaborn: Categorical** | `countplot`, `barplot`, `boxplot`, `stripplot`, `swarmplot`, `violinplot` |
| **Seaborn: Distribution** | `histplot`, `kdeplot`, `rugplot`, using `hue` to compare groups |
| **Seaborn: Regression & Matrix** | `regplot`, `lmplot`, `jointplot`, `pairplot`, `heatmap`, `clustermap` |
| **Pandas** | Loading data, inspecting (`head`, `info`, `describe`), missing values, duplicates, type conversion, string cleaning, `groupby`, filtering, date handling |
| **NumPy** | Converting DataFrames to arrays, mean, min/max, median, standard deviation |

---

## 🗂 Repository Structure

```
.
├── Matplotlib_.ipynb                                  # Matplotlib fundamentals
├── Seaborn_class1.ipynb                               # Intro and relational plots
├── Seaborn_class2.ipynb                               # Categorical plots
├── Seaborn_class3.ipynb                               # Distribution plots
├── Seaborn_class4.ipynb                               # Regression and matrix plots
├── Pandas_DataCleaning_Matplotlib_Assignment_.ipynb   # Movies dataset: cleaning and plots
├── seaborn_assingment.ipynb                           # Superstore sales: Pandas, Matplotlib, Seaborn
├── Hotel_Booking_Assignment.ipynb                     # Hotel bookings: NumPy, Pandas, cleaning, plots
└── README.md
```

---

## 📓 Class Notebooks

### `Matplotlib_.ipynb`: Matplotlib Fundamentals

| Topic | What it shows |
|---|---|
| Line plot | `plt.plot()` with axis labels and a title |
| Canvas and legend | `plt.figure(figsize=...)`, multiple lines, `label`, `color`, `legend()`, `grid()` |
| Subplots | `plt.subplot(rows, cols, index)` |
| Inset axes | `fig.add_axes([l, b, w, h])` to draw a small plot inside a larger one |
| DPI | Controlling resolution with `dpi=` |
| Line styles | `lw`, `ls` (`:`, `-.`, `--`) |
| Markers | `marker='o'`, `'*'` and others |
| Scatter | Relationship between two variables |
| Histogram | Shape and spread of data, with `bins` |
| Boxplot | Five-number summary (min, Q1, median, Q3, max) and outliers |

### `Seaborn_class1.ipynb`: Introduction & Relational Plots
What Seaborn is (a high-level library built on Matplotlib), loading sample datasets with `sns.load_dataset()`, `scatterplot()`, `lineplot()` and styling with colour palettes.

### `Seaborn_class2.ipynb`: Categorical Plots
Uses the `tips` dataset to compare `barplot()` and `countplot()`, then covers `boxplot()`, `stripplot()` and `swarmplot()`. It ends with a 5-question mock test (smokers by gender, average bill by smoker, average tip by day and time, bill spread by day, tip by smoker and gender).

### `Seaborn_class3.ipynb`: Distribution Plots
`histplot()` (with `kde=True`), `kdeplot()`, `rugplot()`, comparing groups with `hue`, and why `distplot()` is deprecated. The 4-question mock test uses `tips` and `iris`.

### `Seaborn_class4.ipynb`: Regression & Mixed Plots
`regplot()`, `lmplot()`, `jointplot()` (scatter, KDE and regression kinds), `pairplot()`, correlation `heatmap()` with annotations and `clustermap()` on `tips` and `iris`.

---

## 📝 Assignments

### 1. `Pandas_DataCleaning_Matplotlib_Assignment_.ipynb`: Movies Dataset
*36 questions · Pandas data cleaning + basic Matplotlib*

| Section | Questions covered |
|---|---|
| **Inspect** | `head`, `tail`, `shape`, `columns`, `info`, `describe`, missing values, duplicates |
| **Clean text** | Strip spaces, proper case for `Title`, fix `Genre` spellings, upper-case `Country`, lower-case `Language` |
| **Convert types** | `Rating` to float, `Duration` ("120 min" → 120), `Budget` ("$50M" → 50), `Revenue` (remove commas), `Release_Year` to int, `Added_Date` to datetime |
| **Handle missing data** | Drop rows with no `Title`, fill `Rating` with the mean, `Country` with the mode, `Budget` with the median, then verify with `isnull().sum()` |
| **Save and analyse** | Export `cleaned_movies_dataset.csv`, top 5 rated movies, average rating by platform |
| **Visualize** | Platform bar chart, genre pie chart, rating histogram, movies-per-year line chart, rating boxplot, budget vs revenue scatter |

### 2. `seaborn_assingment.ipynb`: Superstore Sales
*45 questions · Pandas + Matplotlib + Seaborn*

| Part | Focus |
|---|---|
| **A. Pandas Basics (Q1–20)** | Load Excel file, inspect, remove duplicates, convert `Order Date` / `Ship Date`, total sales and profit, average discount, highest-sales and lowest-profit orders, category and region totals, top 10 customers, export `clean_superstore.csv` |
| **B. Data Analysis (Q21–30)** | Sales by segment and state, top 5 states by profit, top 10 products, most profitable sub-category, average sales by region, quantity by category, West region and Technology filters, monthly sales trend |
| **C. Matplotlib (Q31–37)** | Category sales bar chart, segment pie chart, sales histogram, monthly line chart, sales vs profit scatter, profit boxplot, top 10 states horizontal bar chart |
| **D. Seaborn (Q38–45)** | `countplot`, `barplot`, `boxplot`, `stripplot`, `swarmplot`, correlation `heatmap`, `pairplot`, `histplot` with KDE |

### 3. `Hotel_Booking_Assignment.ipynb`: Hotel Bookings
*65 questions · NumPy + Pandas + Cleaning + Matplotlib + Seaborn*

| Part | Questions | Focus |
|---|---|---|
| **A. NumPy** | 5 | Numeric array conversion, column means, min/max, median of `adr`, standard deviation of `lead_time` |
| **B. Pandas Basics** | 15 | Load and inspect, missing value counts and percentages, duplicates, fill or drop nulls, data types |
| **C. Data Cleaning** | 10 | Handle `children` and `country`, columns with over 90% missing data, unique values, date conversion, `meal` and `market_segment` categories, room type comparison |
| **D. Data Analysis** | 15 | Busiest hotel, cancellations, top countries, average ADR and lead time, busiest month, deposit types, repeat guests, weekend vs weekday stays, room upgrades |
| **E. Matplotlib** | 8 | Booking bar chart, cancellation pie chart, ADR and lead-time histograms, monthly line chart, adults vs ADR scatter, weekend-night boxplot, meal horizontal bar chart |
| **F. Seaborn** | 12 | Count plots, boxplots, violin plot, pairplot, correlation heatmap, histogram + KDE, scatterplot, bar plot, strip plot |

---

## 🧾 Plot Cheat Sheet

| I want to... | Use |
|---|---|
| Show a trend over time | `plt.plot()` / `sns.lineplot()` |
| See the relationship between two numbers | `plt.scatter()` / `sns.scatterplot()` / `sns.regplot()` |
| Count items per category | `sns.countplot()` (also useful for class imbalance in ML) |
| Compare averages across categories | `sns.barplot()` |
| See median, quartiles and outliers | `plt.boxplot()` / `sns.boxplot()` |
| See the shape of a distribution | `plt.hist()` / `sns.histplot(kde=True)` / `sns.kdeplot()` |
| Show every observation in a small dataset | `sns.stripplot()` / `sns.swarmplot()` |
| Compare distribution across groups | `sns.violinplot()` or any plot with `hue=` |
| Show relationships between all numeric columns | `sns.pairplot()` |
| Show correlations as a grid | `sns.heatmap(df.corr(numeric_only=True), annot=True)` |
| Group similar variables together | `sns.clustermap()` |

---

## 🗃 Datasets

| Notebook | Dataset | Source |
|---|---|---|
| Seaborn classes | `tips`, `iris` | Built into Seaborn (`sns.load_dataset()`) |
| Pandas cleaning assignment | `movies_dataset.csv` | Not included, add your own copy |
| Seaborn assignment | `Sample - Superstore.csv 1.xlsx` | Sample Superstore, available on Kaggle |
| Hotel booking assignment | `hotel_booking.csv` | Hotel Booking Demand dataset, available on Kaggle |

> The three assignment datasets are not part of this repository. Download them and place them in the same folder as the notebook, or change the file path in the first code cell.

---

## 🚀 Getting Started

### Prerequisites

- Python 3.x
- Jupyter Notebook / JupyterLab, or a Google account for Google Colab

### Run locally

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>

# 2. Install the libraries
pip install pandas numpy matplotlib seaborn openpyxl notebook

# 3. Launch Jupyter and open any notebook
jupyter notebook
```

`openpyxl` is needed to read the Superstore `.xlsx` file.

### Run on Google Colab

1. Go to [colab.research.google.com](https://colab.research.google.com)
2. Choose **File → Upload notebook** and select a notebook
3. Upload the dataset through the Files panel, then choose **Runtime → Run all**

---

## 🧭 Suggested Learning Path

1. `Matplotlib_.ipynb`: plotting basics
2. `Seaborn_class1.ipynb`: relational plots
3. `Seaborn_class2.ipynb`: categorical plots
4. `Seaborn_class3.ipynb`: distribution plots
5. `Seaborn_class4.ipynb`: regression and matrix plots
6. `Pandas_DataCleaning_Matplotlib_Assignment_.ipynb`: practise cleaning and basic charts
7. `seaborn_assingment.ipynb`: full analysis with Pandas, Matplotlib and Seaborn
8. `Hotel_Booking_Assignment.ipynb`: end-to-end practice on a larger dataset

---

## 🤝 Contributing

Suggestions and improvements are welcome. Feel free to open an issue or submit a pull request.

## 📄 License

This project is for educational purposes. Add a license of your choice (for example MIT) if you plan to share it publicly.

---

⭐ If you found this helpful, consider giving the repository a star!
