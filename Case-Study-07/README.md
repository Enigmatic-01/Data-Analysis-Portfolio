# 📺 YouTube Channels Dataset – Full Data Analysis Report

📌 **Project Author:** Amritprit Pal Singh  
📁 **Dataset:** `top-5000-youtube-channels.csv`  
🛠 **Tools Used:** Python, Pandas, NumPy, Matplotlib, Seaborn  
🐍 **Environment:** Jupyter Notebook / VS Code / Colab  

---

## 📘 Project Description

This project analyzes the **Top 5000 YouTube Channels dataset**. Key tasks include:  

- Data cleaning & preprocessing  
- Rank, subscribers, uploads, and views correction  
- Grade conversion (A++, A+, A, A-, B+)  
- Average views calculation  
- Correlation matrix  
- Grade-wise performance analysis  
- Visual charts saved as PNG files  

---

## 📥 Load Dataset

```python
import pandas as pd
import numpy as np
import seaborn as sns

data = pd.read_csv("top-5000-youtube-channels.csv")
```

---

## 🔎 Data Exploration

1. **Display Top Rows**  
```python
data.head()
```

2. **Display Last Rows**  
```python
data.tail()
```

3. **Dataset Shape**  
```python
data.shape
print("Number of Rows :", data.shape[0])
print("Number of Columns :", data.shape[1])
```

4. **Dataset Information**  
```python
data.info()
```

5. **Overall Statistics**  
```python
data.describe(include="all")
```

---

## ♻️ Data Cleaning

6. **Replace '--' with NaN**  
```python
data = data.replace("--", np.nan, regex=True)
```

7. **Check Missing Values**  
```python
data.isnull().sum()
sns.heatmap(data.isnull())
data.dropna(axis=0, inplace=True)
```

8. **Clean Rank Column**  
```python
data["Rank"] = data["Rank"].str.replace(",", "")
data["Rank"] = data["Rank"].str[:-2]
data["Rank"] = data["Rank"].astype(int)
```

9. **Clean Numeric Columns – Subscribers & Video Uploads**  
```python
data["Subscribers"] = data["Subscribers"].astype(int)
data["Video Uploads"] = data["Video Uploads"].astype(int)
```

10. **Clean Grade Column (Mapping)**  
```python
data["Grade"] = data["Grade"].map({'A++ ':5,'A+ ':4,'A ':3,'A- ':2,'B+ ':1})
```

11. **Calculate Average Views Per Channel**  
```python
data["Avg_views"] = data["Video views"] / data["Video Uploads"]
```

---

## 📊 Analysis & Visualization

12. **Top 5 Channels With Maximum Uploads**  
```python
data.sort_values(by="Video Uploads", ascending=False).head()
```

13. **Correlation Matrix**  
```python
data.corr(numeric_only=True)
```

14. **Grade vs Video Uploads**  
```python
sns.barplot(x="Grade", y="Video Uploads", data=data)
# Chart saved as: grade_vs_videoupload.png
```

15. **Grade vs Average Views**  
```python
sns.barplot(x="Grade", y="Avg_views", data=data)
# Chart saved as: grade_vs_avg_views.png
```

16. **Grade vs Subscribers**  
```python
sns.barplot(x="Grade", y="Subscribers", data=data)
# Chart saved as: grade_vs_subs.png
```

17. **Grade vs Total Video Views**  
```python
sns.barplot(x="Grade", y="Video views", data=data)
# Chart saved as: grade_vs_videoviews.png
```

---

## 🎯 Summary

This project provides insights into:  

- Top YouTube channels & upload patterns  
- Grade-wise performance across key metrics  
- Relationship between uploads, views, and subscribers  
- Average views per channel  
- Impact of quality grade on channel success  
- Fully cleaned, processed, and visualized dataset  

---


