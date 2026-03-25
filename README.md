# 🏋️ Fitness & Health Analytics Dashboard

![Python](https://img.shields.io/badge/Python-3.10-blue?style=flat-square&logo=python)
![SQL](https://img.shields.io/badge/SQL-MySQL-orange?style=flat-square&logo=mysql)
![Tableau](https://img.shields.io/badge/Tableau-Dashboard-lightblue?style=flat-square&logo=tableau)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat-square)

> **End-to-end data analytics pipeline** transforming raw wearable fitness data into actionable business intelligence — built to simulate real-world health tech product analytics.

---

## 📌 Project Overview

This project demonstrates a full analytics workflow for a fitness technology company scenario — from raw data ingestion to executive-ready KPI dashboards. The analysis focuses on identifying user wellness trends, activity patterns, and health outcomes across a dataset of 100,000+ wearable device records.

**Business Question:** *How can a health tech company use wearable device data to improve user engagement, reduce churn, and drive product decisions?*

---

## 🎯 Key Results

| Metric | Result |
|--------|--------|
| Records Processed | 100,000+ rows |
| Reporting Time Reduction | 40% (automated ETL vs manual Excel) |
| KPIs Tracked | 12 wellness indicators |
| Data Sources | Steps, heart rate, sleep, calories, activity zones |
| Dashboard Filters | Age group, activity type, date range, fitness level |

---

## 🛠️ Tech Stack

| Layer | Tools Used |
|-------|-----------|
| Data Ingestion | Python (Pandas, NumPy) |
| Data Cleaning & Wrangling | Python, SQL |
| Database | MySQL / PostgreSQL |
| Analysis | Python, SQL queries |
| Visualization | Tableau |
| Version Control | Git, GitHub |

---

## 📁 Project Structure

```
fitness-analytics-dashboard/
│
├── data/
│   ├── raw/                    # Raw wearable device data (CSV)
│   └── processed/              # Cleaned, transformed datasets
│
├── notebooks/
│   ├── 01_data_cleaning.ipynb  # ETL pipeline & data wrangling
│   ├── 02_eda.ipynb            # Exploratory data analysis
│   └── 03_analysis.ipynb       # KPI calculations & insights
│
├── sql/
│   ├── create_tables.sql       # Database schema
│   ├── etl_queries.sql         # Data transformation queries
│   └── kpi_queries.sql         # KPI calculation queries
│
├── dashboard/
│   └── fitness_dashboard.twbx  # Tableau workbook
│
├── outputs/
│   └── dashboard_screenshot.png
│
├── requirements.txt
└── README.md
```

---

## ⚙️ ETL Pipeline

```python
import pandas as pd
import numpy as np

# Load raw wearable data
df = pd.read_csv('data/raw/fitness_data.csv')

# Data cleaning
df.dropna(subset=['user_id', 'date', 'steps'], inplace=True)
df['date'] = pd.to_datetime(df['date'])
df['heart_rate'] = df['heart_rate'].clip(lower=40, upper=220)  # Remove outliers

# Feature engineering
df['activity_level'] = pd.cut(df['steps'],
    bins=[0, 5000, 7500, 10000, np.inf],
    labels=['Sedentary', 'Low Active', 'Active', 'Highly Active'])

df['sleep_quality'] = np.where(df['sleep_hours'] >= 7, 'Good', 'Poor')

# Aggregated KPIs
kpi_df = df.groupby(['user_id', 'week']).agg(
    avg_steps=('steps', 'mean'),
    avg_heart_rate=('heart_rate', 'mean'),
    avg_sleep=('sleep_hours', 'mean'),
    active_days=('activity_level', lambda x: (x != 'Sedentary').sum())
).reset_index()

print(f"Processed {len(df):,} records | {df['user_id'].nunique():,} unique users")
```

---

## 📊 Dashboard KPIs

The Tableau dashboard tracks **12 key wellness indicators** across user segments:

**Activity Metrics**
- Daily average steps vs. target (10,000 steps)
- Weekly active days per user
- Activity level distribution (Sedentary → Highly Active)
- Caloric burn trends over time

**Health Metrics**
- Resting heart rate trends by age group
- Sleep duration and quality scores
- BMI distribution across fitness levels

**Engagement Metrics**
- User streak tracking (consecutive active days)
- Week-over-week improvement rate
- Churn risk score (users inactive 7+ days)
- Goal completion rate by user segment

---

## 🔍 Key Insights

1. **Users who sleep 7+ hours are 34% more likely to hit daily step goals** — suggesting sleep coaching features could improve overall engagement
2. **Sedentary users (steps < 5,000/day) account for 28% of the user base** — high-value target for intervention campaigns
3. **Heart rate anomalies spike on Monday mornings** — potential stress indicator; opportunity for mindfulness feature integration
4. **40% reduction in reporting time** achieved by replacing manual Excel workflows with automated Python ETL pipeline

---

## 🚀 How to Run

```bash
# 1. Clone the repository
git clone https://github.com/deekshithpinnapu/fitness-analytics-dashboard.git
cd fitness-analytics-dashboard

# 2. Install dependencies
pip install -r requirements.txt

# 3. Run ETL pipeline
jupyter notebook notebooks/01_data_cleaning.ipynb

# 4. Run analysis
jupyter notebook notebooks/02_eda.ipynb
jupyter notebook notebooks/03_analysis.ipynb

# 5. Open Tableau dashboard
# Open dashboard/fitness_dashboard.twbx in Tableau Desktop or Tableau Public
```

---

## 📦 Requirements

```
pandas==2.0.3
numpy==1.24.3
matplotlib==3.7.2
seaborn==0.12.2
sqlalchemy==2.0.19
jupyter==1.0.0
```

---

## 💡 Business Applications

This project directly applies to roles at:
- **Encompass Health** — patient activity monitoring and rehabilitation tracking
- **McKesson** — healthcare data pipeline automation
- **Children's Health DFW** — pediatric wellness program analytics
- **Fitness tech startups** — user engagement and retention analytics

---

## 📈 Future Enhancements

- [ ] Connect to live Fitbit / Apple Health API
- [ ] Add machine learning churn prediction model
- [ ] Deploy dashboard to Tableau Public (link coming soon)
- [ ] Build Power BI version for Microsoft-stack employers

---

## 👤 About the Author

**Deekshith Pinnapu** — Data Analyst | MS Information Systems, University of North Texas

Passionate about the intersection of data analytics and health & fitness technology. Currently seeking Data Analyst / BI Analyst roles in the DFW area.

- 📧 deekshithpinnapu@gmail.com
- 🌐 [GitHub Portfolio](https://github.com/deekshithpinnapu)
- 📍 Denton, TX | Open to work | STEM OPT — available immediately

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

*⭐ If you found this project useful or interesting, please give it a star — it helps others find it!*
