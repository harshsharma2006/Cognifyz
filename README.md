# 📊 Cognifyz Technologies — Data Science & Analytics Tasks

Repository containing Python solutions for **Levels 1–3** Data Science practical tasks completed for the **Cognifyz Technologies** program using `Pandas` and `Matplotlib`.

## 📂 Implemented Tasks

### Level 1 — Data Exploration & Geospatial Analysis
- **Task 1 (`Level_1_Task_1/script.py`):** Dataset inspection (shape, columns, data types, missing values) and bar chart visualization of `Aggregate rating` distribution.
- **Task 2 (`Level_1_Task_2/script.py`):** Descriptive statistics (`df.describe()`), unique counts for country codes, cities, and cuisines, plus top-10 cuisine and city rankings.
- **Task 3 (`Level_1_task_3/script.py`):** Geospatial scatter distribution of restaurant `Latitude` vs. `Longitude` and regional correlation analysis.

### Level 2 — Rating, Delivery & Pricing Insights
- **Task 1 (`Level_2_Task_1/script.py`):** Top cities, cuisines, and country codes analysis with visual bar charts.
- **Task 2 (`Level_2_Task_2/script.py`):** Rating distribution excluding unrated rows (`Aggregate rating > 0`) and average rating comparisons by online delivery availability and city.
- **Task 3 (`Level_2_Task_3/script.py`):** Cost-for-two analysis, top expensive restaurants, city-wise average cost, `Votes` vs. `Aggregate rating` scatter plot, and affordable high-rated filtering (`Rating > 4.0`, `Cost < 400`).

### Level 3 — Recommendation & Sentiment Dashboard
- **Task 1 (`Level_3_Task_1/script.py`):** Interactive CLI recommender returning top-10 highest-rated restaurants by user-specified cuisine or city.
- **Task 2 (`Level_3_Task_2/script.py`):** Rule-based sentiment categorization (`Positive >= 4.0`, `Neutral >= 3.0`, `Negative < 3.0`) with distribution visualization.
- **Task 3 (`Level_3_Task_3/script.py`):** Combined 3-panel Matplotlib summary dashboard (Top Cities, Sentiment Overview, Rating Distribution).

## 🛠️ Tech Stack
- Python 3 · Pandas · Matplotlib

## ▶️ How to Run
Place `Dataset.csv` in the corresponding task directory and run:
```bash
pip install pandas matplotlib
python Level_1_Task_1/script.py
```
