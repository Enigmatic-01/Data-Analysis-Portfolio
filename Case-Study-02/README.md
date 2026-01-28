# 💼 San Francisco Salaries Dataset – Exploratory Data Analysis (EDA)

**Author:** Amritprit Pal Singh  
**Dataset:** `Salaries.csv`  
**Tools Used:** Python, Pandas, NumPy, Matplotlib, Seaborn  
**Environment:** Jupyter Notebook / VS Code / Colab  

---

## 📘 Project Overview

This project performs a complete **Exploratory Data Analysis (EDA)** on the San Francisco Salaries dataset.  
Key tasks include:  

- 🧹 Data cleaning & null value handling  
- 📊 Statistical analysis  
- 💼 Job title insights  
- 💵 BasePay evaluation  
- 📈 Visualizations  

---

## 1. Load Dataset

```python
import pandas as pd
import numpy as np

data = pd.read_csv("Salaries.csv", low_memory=False)
```

---

## 2. Basic Exploration

- **Top 10 rows:**  
```python
data.head(10)
```

- **Last 10 rows:**  
```python
data.tail(10)
```

- **Dataset shape:**  
```python
data.shape
```

- **Dataset info:**  
```python
data.info()
```

- **Null values:**  
```python
data.isnull().sum()
```

---

## 3. Data Cleaning 🧹

- Drop unnecessary columns:  
```python
data = data.drop(["Id", "Notes", "Agency", "Status"], axis=1)
```

- Fix `BasePay`:  
```python
data["BasePay"] = data["BasePay"].replace("Not Provided", np.nan)
data["BasePay"] = data["BasePay"].astype(float)
```

- Fix `EmployeeName`:  
```python
data["EmployeeName"] = data["EmployeeName"].replace("Not provided", np.nan)
```

- Remove rows with 5 missing values:  
```python
data.drop(data[data.isnull().sum(axis=1) == 5].index, inplace=True)
```

---

## 4. Statistical Analysis 📊

- **Overall stats:**  
```python
data.describe(include="all")
```

- **Top 5 most repeated employee names:**  
```python
data["EmployeeName"].value_counts().head()
```

- **Unique job titles:**  
```python
data["JobTitle"].nunique()
```

- **Job titles containing "Captain":**  
```python
len(data[data["JobTitle"].str.contains("CAPTAIN", case=False)])
```

- **Fire department employees:**  
```python
data[data["JobTitle"].str.contains("fire", case=False)]["EmployeeName"]
```

- **BasePay summary:**  
```python
data["BasePay"].describe()
```

---

## 5. Special Queries 🔎

- **Job title of ALBERT PARDINI:**  
```python
data[data["EmployeeName"] == "ALBERT PARDINI"]["JobTitle"]
```

- **Total pay including benefits:**  
```python
data[data["EmployeeName"] == "ALBERT PARDINI"]["TotalPayBenefits"]
```

- **Employee with highest BasePay:**  
```python
data[data["BasePay"].max() == data["BasePay"]]["EmployeeName"]
```

---

## 6. Visualizations 📈 (Saved as PNG)

- Average BasePay per Year → `avg_basepay.png`  
- Accountants vs Others Pie Chart → `accountants_vs_others.png`  
- Top 5 Job Titles → `job_titles.png`  

---

## 7. Conclusion 🎯

This EDA provides valuable insights into:  

- Employee salary distribution  
- Job title patterns  
- Overall pay structure  
- Workforce compensation trends  

---

