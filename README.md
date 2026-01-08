# Data Science Salaries Analysis

## 📌 Project Overview
This project analyzes global salary trends in data-related roles using a publicly available dataset from Kaggle.  
The goal is to explore how factors such as experience level, job role, remote work, and company location influence compensation.

The analysis focuses on clarity, interpretability, and real-world relevance rather than predictive modeling.

---

## 📊 Dataset
- Source: Kaggle – Data Science Job Salaries
- File: `salaries.csv`
- Records: Data science and analytics roles across multiple countries
- Target variable: `salary_in_usd`

> The original dataset is not included in this repository due to size constraints.  
> It can be downloaded directly from Kaggle:
> https://www.kaggle.com/datasets/ruchi798/data-science-job-salaries

---

## 🧹 Data Preparation
The following preprocessing steps were applied:
- Removal of duplicate records
- Type conversion for salary values
- Mapping of coded variables (experience level, remote ratio) to human-readable labels
- Consolidation of job titles into core role categories

---

## 🔍 Key Analyses
The project explores:
- Salary distribution by **experience level**
- Comparison of **remote, hybrid, and on-site** roles
- Salary differences across **core data roles** (Data Analyst, Data Scientist, Data Engineer, ML Engineer)
- **U.S. vs Non-U.S.** salary comparison to address geographic imbalance in the dataset

All analyses are based on **median salaries** to reduce the impact of outliers.

---

## 📈 Tools & Technologies
- Python
- pandas
- numpy
- matplotlib
- seaborn
- Jupyter Notebook

---

## 🧠 Key Insights
- Salary increases significantly with experience, especially at senior levels
- Fully remote roles are financially competitive and often offer higher median salaries
- Engineering- and ML-focused roles tend to be better compensated than purely analytical roles
- Geographic concentration (U.S.) strongly influences salary distributions, requiring careful interpretation

---

## 🚀 Next Steps
Potential extensions of this analysis include:
- Cost-of-living adjustments by country
- Salary trends over time
- Company size impact on compensation
- Predictive modeling for salary estimation

---

## 📎 Project Structure

kaggle_salaries_analysis/

│
├── analysis.ipynb

├── README.md

├── .gitignore

└── data/

└── salaries.csv
