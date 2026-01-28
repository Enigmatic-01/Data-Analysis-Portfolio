🌲 AMAZON FOREST FIRES DATA ANALYSIS

📁 Dataset: amazon.csv  
👤 Author: Amritprit Pal Singh  
🛠 Tools: Python, Pandas, NumPy, Matplotlib, Seaborn  
🐍 Environment: Jupyter Notebook / VS Code / Google Colab  

📘 PROJECT DESCRIPTION  
This project analyzes forest fire occurrences in the Amazon region.  
The analysis includes:

✔ Data cleaning & duplicate handling  
✔ Month translation (Portuguese → English)  
✔ Year-wise, month-wise & day-wise analysis  
✔ State-wise fire occurrence comparison  
✔ Amazonas-specific deep analysis  
✔ Visualizations using bar plots  
✔ Identification of high-risk months & states  

Columns in dataset:  
date, state, month, year, number  

📥 LOAD DATASET
```python
import pandas as pd
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt

data = pd.read_csv("amazon.csv", encoding="iso-8859-1", parse_dates=["date"])
data.dtypes
```

🔎 TOP 5 ROWS
```python
data.head()
```

🔎 LAST 5 ROWS
```python
data.tail()
```

📏 DATASET SHAPE
```python
data.shape
print("Rows:", data.shape[0])
print("Cols:", data.shape[1])
```

📋 DATASET INFORMATION
```python
data.info()
```

♻️ REMOVE DUPLICATES
```python
data.duplicated().any()
data = data.drop_duplicates()
```

❗ CHECK NULL VALUES
```python
data.isnull().sum()
```

📊 DATASET STATISTICS
```python
data.describe(include="all")
```

🌐 TRANSLATE MONTH NAMES TO ENGLISH
```python
month_pt_to_en = {
    "Janeiro": "January", "Fevereiro": "February", "Março": "March",
    "Abril": "April", "Maio": "May", "Junho": "June", "Julho": "July",
    "Agosto": "August", "Setembro": "September", "Outubro": "October",
    "Novembro": "November", "Dezembro": "December"
}
data["month"] = data["month"].map(month_pt_to_en)
```

🔥 TOTAL NUMBER OF FIRES REGISTERED
```python
data["number"].nunique()
```

📈 MONTH WITH MAXIMUM FIRES
```python
data1 = data.groupby("month")["number"].sum().reset_index()
sns.barplot(data=data1, x="month", y="number")
plt.savefig("barplot_by_month.png")
```

📈 YEAR WITH MAXIMUM FIRES
```python
data2 = data.groupby("year")["number"].sum().reset_index()
sns.barplot(data=data2, x="year", y="number")
plt.savefig("barplot_by_year.png")
```

📈 STATE WITH MAXIMUM FIRES
```python
data3 = data.groupby("state")["number"].sum().reset_index()
sns.barplot(data=data3, x="state", y="number")
plt.savefig("barplot_by_state.png")
```

🌳 TOTAL FIRES IN AMAZONAS
```python
data[data["state"] == "Amazonas"]["number"].sum()
```

📊 AMAZONAS FIRES YEAR-WISE
```python
amazonas_year = data[data["state"]=="Amazonas"].groupby("year")["number"].sum().reset_index()
sns.barplot(data=amazonas_year, x="year", y="number")
plt.savefig("amazonas_yearwise.png")
```

📊 AMAZONAS FIRES DAY-WISE
```python
import calendar

day = data[data["state"]=="Amazonas"].groupby(data["date"].dt.dayofweek)["number"].sum()
day.index = [calendar.day_name[x] for x in range(7)]
day = day.reset_index()

sns.barplot(x="index", y="number", data=day)
plt.savefig("amazonas_dayofweek.png")
```

📊 FIRES IN 2015 BY MONTH
```python
fire_2015 = data[data["year"] == 2015].groupby("month")["number"].sum().reset_index()
sns.barplot(data=fire_2015, x="month", y="number")
plt.savefig("fire_by_month.png")
```

📊 AVERAGE FIRES BY STATE
```python
avg_state = data.groupby("state")["number"].mean().sort_values(ascending=False).reset_index()
sns.barplot(data=avg_state, x="state", y="number")
plt.savefig("number_by_state.png")
```

📌 STATES WITH FIRES IN DECEMBER
```python
data[data["month"] == "December"]["state"].unique()
```

🎯 SUMMARY  
✔ Month-wise & year-wise fire trends  
✔ State-wise fire distribution  
✔ Amazonas-specific analysis  
✔ Day-of-week fire patterns  
✔ Visual charts saved as PNG files  


