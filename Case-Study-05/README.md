# 📱 Google Play Store EDA Project

**Author:** Amritprit Pal Singh  
**Dataset:** `googleplaystore.csv`  
**Tools Used:** Python, Pandas, NumPy, Matplotlib, Seaborn  
**Environment:** Jupyter Notebook / VS Code  

---

## 1. Project Overview

This project analyzes the **Google Play Store dataset** using Exploratory Data Analysis (EDA).  
The analysis includes:  

- Understanding dataset structure  
- Data cleaning and preprocessing  
- Handling missing and inconsistent values  
- Rating, reviews, and installs analysis  
- Comparing free vs paid apps  
- Identifying top-rated and most installed apps  

---

## 2. Dataset Loading

```python
import pandas as pd

data = pd.read_csv("googleplaystore.csv")
```

---

## 3. Basic Exploration

**Top 5 rows:**  
```python
data.head()
```

**Last 3 rows:**  
```python
data.tail(3)
```

**Dataset shape:**  
```python
data.shape
```

**Dataset information:**  
```python
data.info()
```

**Overall statistics:**  
```python
data.describe(include="all")
```

---

## 4. App Title Search

**Apps containing the word "Astrology":**  
```python
sum(data["App"].str.contains("Astrology", case=False))
```

---

## 5. Rating Analysis

**Average app rating:**  
```python
data["Rating"].mean()
```

**Number of categories:**  
```python
data["Category"].nunique()
```

**Category with highest average rating:**  
```python
data.groupby("Category")["Rating"].mean().sort_values(ascending=False).head(1)
```

**Total apps with 5-star rating:**  
```python
sum(data["Rating"] == 5)
```

---

## 6. Reviews Cleaning and Analysis

- Replaced "3.0M" with 3.0  
- Converted `Reviews` column to float  

```python
data["Reviews"] = data["Reviews"].astype(float)
```

**Average reviews:**  
```python
data["Reviews"].mean()
```

**App with maximum reviews:**  
```python
data[data["Reviews"].max()]["App"]
```

**Top 5 apps by reviews:**  
```python
data.iloc[data["Reviews"].sort_values(ascending=False).head().index]["App"]
```

---

## 7. Free vs Paid Apps

**Count of Free vs Paid apps:**  
```python
data["Type"].value_counts()
```

**Average rating comparison:**  
```python
data.groupby("Type")["Rating"].mean()
```

---

## 8. Installs Cleaning and Analysis

- Removed commas and plus signs  
- Converted to float  

```python
data["Installs_1"] = data["Installs"].str.replace(",", "").str.replace("+", "")
data["Installs_1"] = data["Installs_1"].astype(float)
data.insert(7, "Ins_Cnt", data["Installs_1"])
```

**Top 5 most installed apps:**  
```python
data.iloc[data["Ins_Cnt"].sort_values(ascending=False).head().index]
```

---

## 9. Visualizations (Optional)

- Free vs Paid apps barplot  
- Histogram of Ratings  
- Category vs Average Rating  
- Reviews distribution plot  

---

## 10. Conclusion

This EDA reveals:  

- Categories with the best ratings  
- Whether free or paid apps perform better  
- Most reviewed and most installed apps  
- Importance of cleaning `Reviews` and `Installs` fields  
- Useful insights for app developers and marketers  

---


