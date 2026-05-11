# School Digital Connectivity Analysis

A Python-based data science project focused on cleaning, preprocessing, and exploring global school-age digital connectivity data using Jupyter Notebook.

This project was developed for the RMIT COSC2670/COSC2738 Practical Data Science (with Python) course.

---

# Project Overview

The project analyses global internet connectivity data for children of school attendance age across different countries, regions, income groups, residences, and wealth quintiles.

The dataset contains information about:
- Internet access at home
- Regional digital connectivity
- Urban vs rural access
- Wealth-based internet access disparities
- Income group analysis

The main objective was to perform:
- Data cleaning
- Data preprocessing
- Exploratory Data Analysis (EDA)
- Statistical analysis
- Data visualization

using Python and Jupyter Notebook. :contentReference[oaicite:0]{index=0}

---

# Project Tasks

## Task 1 — Data Preparation

The dataset was cleaned and processed by identifying and resolving multiple data quality issues.

Implemented cleaning operations include:
- Missing value handling
- Duplicate row removal
- Invalid percentage corrections
- Data type conversion
- Time period standardization
- Income group normalization

The cleaned dataset was exported into a new CSV file for further analysis. :contentReference[oaicite:1]{index=1}

---

# Data Cleaning Process

## Errors Addressed

### Missing Values and Data Types
- Removed percentage symbols
- Converted columns to numeric types
- Filled missing numeric values using median
- Filled categorical missing values using mode

### Duplicate Rows
- Identified duplicate records
- Removed duplicates using Pandas functions

### Time Period Standardization
- Corrected inconsistent year ranges
- Standardized invalid year values

### Percentage Range Validation
- Corrected invalid percentage values
- Limited values within valid 0–100 range

### Income Group Standardization
- Corrected inconsistent income group entries
- Normalized categories into:
  - LI
  - LM
  - UM
  - HI

The cleaning methodology and preprocessing steps are documented in the final report. :contentReference[oaicite:2]{index=2}

---

# Exploratory Data Analysis (EDA)

## Analysis Performed

### Regional Internet Connectivity Analysis
- Side-by-side boxplots by region
- Median internet connectivity comparison
- Distribution and outlier analysis

### Wealth Quintile Analysis
- Mean comparison for:
  - Poorest households
  - Richest households
- Top 10 countries with highest connectivity

### Residence Analysis
- Comparison between:
  - Rural access
  - Urban access
- Statistical summaries and comparisons

The analysis highlighted major global disparities in internet connectivity among children based on wealth, geography, and income group. :contentReference[oaicite:3]{index=3}

---

# Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

---

# Dataset Information

The dataset contains:
- Country and region information
- Income group classifications
- Internet connectivity percentages
- Rural and urban connectivity statistics
- Wealth quintile comparisons

Dataset documentation is provided in the accompanying README file. :contentReference[oaicite:4]{index=4}

---

# Repository Structure

```bash
school-digital-connectivity-analysis/
│
├── notebooks/
│   └── s3859590.ipynb
│
├── data/
│   ├── A1data.csv
│   ├── s3859590-cleaned-A1data.csv
│   └── Readme-A1data.txt
│
├── reports/
│   └── s3859590report.pdf
│
└── README.md
```

---

# Key Learning Outcomes

This project demonstrates:
- Data preprocessing techniques
- Data cleaning methodologies
- Exploratory Data Analysis (EDA)
- Statistical summarization
- Data visualization
- Python data science workflows
- Jupyter Notebook development

---

# Academic Context

Developed for:
- RMIT University
- COSC2670/COSC2738 Practical Data Science (with Python)

The assignment required students to clean a real-world dataset, identify multiple data quality issues, perform exploratory analysis, and generate visual and statistical insights using Python. :contentReference[oaicite:5]{index=5}

---

# Author

Prathibha Magesh  
Master of Data Science  
RMIT University
