[README.md](https://github.com/user-attachments/files/29211578/README.md)
# 🎬 Netflix EDA (Project 01)

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://python.org)
[![Pandas](https://img.shields.io/badge/Pandas-EDA-green.svg)](https://pandas.pydata.org)
[![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-orange.svg)](https://seaborn.pydata.org)
[![Colab](https://img.shields.io/badge/Run%20on-Google%20Colab-yellow.svg)](https://colab.research.google.com)

## 📌 Project Overview

This is **Project 01** 
The goal is to perform a complete **Exploratory Data Analysis (EDA)** on the Netflix Movies & TV Shows dataset and derive 5 actionable business insights.

---

## 📂 Repository Structure

```
├── Exploratory_Data_Analysis_&_Insights_Report.ipynb   # Main notebook (Colab-ready)
├── netflix_cleaned.csv                                 # Cleaned dataset (generated after running)
├── chart1_pie_type_split.png                           # Movie vs TV Show pie chart
├── chart2_bar_top_countries.png                        # Top 10 countries bar chart
├── chart3_line_yearly_content.png                      # Content growth line chart
├── chart4_histogram_duration.png                       # Movie duration histogram
├── chart5_scatter_year_duration.png                    # Year vs Duration scatter plot
├── chart6_heatmap_monthly.png                          # Monthly content heatmap
├── chart7_bar_genres.png                               # Top 10 genres bar chart
└── README.md
```

---

## 📊 Dataset

- **Source:** [Netflix Movies & TV Shows — Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows)
- **Size:** 8,807 titles × 12 columns
- **Coverage:** Movies and TV Shows available on Netflix up to mid-2021

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Python 3.10+ | Core language |
| Pandas | Data loading, cleaning, EDA |
| NumPy | Numerical operations |
| Matplotlib | Base charting |
| Seaborn | Statistical visualizations |
| Google Colab | Cloud execution environment |

---

## 🧹 Data Cleaning Steps

| Step | Action | Reason |
|---|---|---|
| 1 | Filled `director`, `cast`, `country` NaN → `'Unknown'` | Preserves 30%+ rows while flagging missing metadata |
| 2 | Dropped rows with missing `rating` (~10 rows) | Critical column; minimal data loss |
| 3 | Dropped rows with missing `date_added` (~10 rows) | Required for time-series analysis |
| 4 | Converted `date_added` to datetime; extracted `year_added`, `month_added` | Enables trend analysis |
| 5 | Extracted numeric `duration_int` from `duration` string | Enables statistical analysis on duration |
| 6 | Extracted `primary_country` (first entry from comma list) | Consistent country-level aggregation |
| 7 | Extracted `primary_genre` from `listed_in` | Enables genre analysis |

---

## 🔎 EDA Questions Answered

1. What is the split between Movies and TV Shows on Netflix?
2. Which are the top 10 countries producing Netflix content?
3. How has Netflix content addition grown year over year?
4. What are the most common content ratings on Netflix?
5. What are the top genres and average movie duration by genre?

---

## 📈 Visualizations (7 Charts)

| # | Chart Type | Title |
|---|---|---|
| 1 | Pie Chart | Movie vs TV Show Split |
| 2 | Horizontal Bar | Top 10 Countries by Content Volume |
| 3 | Line Chart | Content Added Per Year (2015–2021) |
| 4 | Histogram | Distribution of Movie Durations |
| 5 | Scatter Plot | Movie Release Year vs Duration |
| 6 | Heatmap | Content Added by Month × Year |
| 7 | Bar Chart (Bonus) | Top 10 Content Genres |

---

## 💡 5 Business Insights

1. **Netflix is a Movie-First Platform** — ~70% of content is Movies; more TV show investment could reduce churn.
2. **India is Netflix's #2 Content Market** — Bollywood & regional cinema rank above UK, France, and Japan.
3. **Content Addition Peaked in 2019** — COVID-19 caused a production dip in 2020; pipeline diversification is key.
4. **Most Movies Run 80–120 Minutes** — The 90–110 min sweet spot maximizes viewer completion rates.
5. **Peak Addition Months: October–November & January** — Align marketing campaigns to these high-content windows.

---

## 🤔 Most Surprising Finding

India ranking **#2 globally** in Netflix content production — ahead of the UK, France, Canada, and Japan — was the most surprising finding. It reflects the massive and accelerating global demand for Indian-language content, signaling a major shift away from Hollywood-dominated streaming towards multilingual, multicultural entertainment.

---

## ▶️ How to Run

1. Open [Google Colab](https://colab.research.google.com)
2. Upload `Exploratory_Data_Analysis_&_Insights_Report.ipynb`
3. upload the netflix_titles.csv file in /content/sample_data (manually)
4. Run all cells top to bottom (`Runtime → Run all`)

---


