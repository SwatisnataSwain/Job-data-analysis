# 📊 Job Data Analysis using Python

## 📌 Project Overview

This project presents an **Exploratory Data Analysis (EDA)** of a real-world job dataset using **Python, Pandas, NumPy, and Matplotlib**. The objective is to explore salary trends, hiring patterns, and job market insights by analyzing data across countries, companies, and job roles.

Through data cleaning, aggregation, statistical analysis, and visualization, the project demonstrates how raw data can be transformed into actionable insights that support better business and career decisions.

---

# 📂 Dataset Description

The dataset contains information about job postings in the data industry. Each row represents an individual job posting and includes details about salary, company, location, and job role.

### Main Features

| Column | Description |
|---------|-------------|
| **job_title_short** | Job title (Data Analyst, Data Scientist, Data Engineer, etc.) |
| **salary_year_avg** | Average annual salary offered |
| **company_name** | Company posting the job |
| **job_country** | Country where the job is located |
| **job_location** | Job location |
| **work_from_home** | Indicates whether the job is remote |
| **schedule_type** | Full-time, Part-time, Contract, etc. |

The dataset combines both **categorical** and **numerical** data, making it suitable for descriptive statistics and visualization.

---

# 🎯 Project Objectives

This project aims to answer the following questions:

- Which country offers the highest average salary?
- Which company posts the highest number of jobs?
- How do mean and median salaries differ across job roles?
- Are there salary outliers?
- How do salary distributions vary among Data Analysts, Data Scientists, and Data Engineers?

---

# 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

---

# 📊 Analysis Performed

## 1️⃣ Country-wise Salary Analysis

Grouped the dataset by **job_country** and calculated the average annual salary.

### Insight

Salary levels differ considerably across countries, indicating that regional demand, economic conditions, and cost of living have a strong influence on compensation.

---

## 2️⃣ Company-wise Hiring Analysis

Counted job postings for each company.

### Insight

Companies with the highest number of job postings demonstrate strong hiring demand and active recruitment, reflecting business growth and workforce expansion.

---

## 3️⃣ Mean vs Median Salary Comparison

Calculated both **mean** and **median** salaries for each job role.

### Insight

The comparison reveals that average salary alone may not accurately represent typical earnings. In several roles, the mean exceeds the median, suggesting the presence of high-paying positions that increase the average salary.

---

## 4️⃣ Salary Distribution Analysis

Compared salary distributions of:

- Data Analyst
- Data Scientist
- Data Engineer

using histograms.

### Insight

The histogram analysis highlights differences in salary spread and concentration among the three job roles. Some roles exhibit wider salary ranges, reflecting greater variation in experience levels, specialization, and market demand.

---

# 📈 Key Insights

### 🌍 Country Comparison

Salary levels vary across countries, demonstrating the impact of regional economic conditions and demand for data professionals.

### 🏢 Hiring Trends

A relatively small number of companies contribute a significant share of total job postings, indicating concentrated hiring activity.

### 💰 Salary Trends

Higher-paying technical roles generally command greater average salaries, while entry-level analytical roles show more consistent salary ranges.

### 📊 Mean vs Median

The difference between mean and median salaries indicates that salary data is positively skewed. Median provides a more reliable estimate of a typical salary when outliers exist.

### 🚨 Outliers

Extremely high salaries represent specialized or senior-level positions. Rather than being errors, these outliers provide valuable insight into the upper end of the job market.

---

# 💡 Conclusion

This project demonstrates how Exploratory Data Analysis can uncover meaningful patterns hidden within job market data. By combining statistical analysis with visualization techniques, it becomes easier to understand salary trends, hiring behavior, and differences across job roles.

The analysis shows that compensation is influenced by multiple factors, including location, company, and job specialization. It also highlights the importance of considering both **mean** and **median** when interpreting salary data, as outliers can significantly affect averages.

Overall, this project showcases practical data analytics skills using Python and emphasizes the value of transforming raw data into actionable insights that support informed business decisions and career planning.

---

# 🚀 Skills Demonstrated

- Exploratory Data Analysis (EDA)
- Data Cleaning & Preprocessing
- Pandas GroupBy Operations
- Statistical Analysis
- Salary Trend Analysis
- Outlier Detection
- Data Visualization
- Business Insight Generation
- Python Programming
