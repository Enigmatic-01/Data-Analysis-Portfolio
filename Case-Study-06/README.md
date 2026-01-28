# 🎓 Udemy Courses Dataset – Full Data Analysis Report

📌 **Project Author:** Amritprit Pal Singh  
📁 **Dataset:** `udemy_courses.csv`  
🛠 **Tools Used:** Python, Pandas, NumPy, Matplotlib, Seaborn  
🐍 **Environment:** Jupyter Notebook / VS Code / Colab  

---

## 📘 Project Description

This analysis explores **Udemy course data**, including:  

- Subject distribution  
- Level-based performance  
- Free vs Paid course insights  
- Subscribers, reviews, and pricing impact  
- Yearly publishing trends  
- Python-related course analysis  
- Visual charts saved as PNG files  

---

## 📥 Load Dataset

```python
import pandas as pd
import seaborn as sns

data = pd.read_csv("udemy_courses.csv", parse_dates=["published_timestamp"])
data.dtypes
```

---

## 🔎 Data Exploration

1. **Top 10 Rows**  
```python
data.head(10)
```

2. **Last 5 Rows**  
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

5. **Check Missing Values**  
```python
data.isnull().sum()
sns.heatmap(data.isnull())
```

6. **Check & Remove Duplicates**  
```python
data.duplicated().any()
data = data.drop_duplicates()
```

---

## 📊 Analysis & Visualization

7. **Number of Courses Per Subject**  
```python
data["subject"].value_counts()
data.groupby("subject")["course_title"].count()
# Chart saved as: subject_count.png
```

8. **Levels Offered by Udemy**  
```python
data["level"].value_counts()
# Chart saved as: level_count.png
```

9. **Paid vs Free Courses Count**  
```python
data["is_paid"].value_counts()
# Chart saved as: isPaid.png
```

10. **More Lectures: Free or Paid?**  
```python
data.groupby("is_paid")["num_lectures"].mean()
```

11. **More Subscribers: Free or Paid?**  
```python
sns.barplot(x="is_paid", y="num_subscribers", data=data)
# Chart saved as: HS.png
```

12. **Which Level Has Most Subscribers?**  
```python
sns.barplot(x="level", y="num_subscribers", data=data)
# Chart saved as: level_vs_num_subscribers.png
```

13. **Most Popular Course (Max Subscribers)**  
```python
data[data["num_subscribers"] == data["num_subscribers"].max()]["course_title"]
```

14. **Top 10 Most Popular Courses**  
```python
tops_10 = data.sort_values(by="num_subscribers", ascending=False).head(10)
# Chart saved as: subscribers_vs_courses.png
```

15. **Course With Highest Number of Reviews**  
```python
sns.barplot(y="subject", x="num_reviews", data=data)
# Chart saved as: subject_vs_no_of_reviews.png
```

16. **Does Price Affect Number of Reviews?**  
```python
sns.scatterplot(x="price", y="num_reviews", data=data)
```

17. **Total Number of Python Courses**  
```python
len(data[data["course_title"].str.contains("python", case=False)])
```

18. **Top 10 Python Courses by Subscribers**  
```python
python = data[data["course_title"].str.contains("python", case=False)]
python = python.sort_values(by="num_subscribers", ascending=False).head(10)
# Chart saved as: num_subs_vs_course_title.png
```

19. **Year With Most Courses Posted**  
```python
data["Year"] = data["published_timestamp"].dt.year
sns.countplot(x="Year", data=data)
# Chart saved as: year_vs_course.png
```

20. **Category-wise Count of Subjects (Year wise)**  
```python
data.groupby("Year")["subject"].value_counts()
```

---

## 🎯 Summary

This project provides insights into:  

- Subject popularity  
- Free vs Paid course performance  
- Subscriber & review behavior  
- Python-related course trends  
- Udemy’s course publishing timeline  
- Price impact and user engagement metrics  

---


