# 🎬 IMDB Movie Data Analysis

📁 **Dataset:** IMDB 1000 Movies (2006–2016)  
📌 **Source:** Kaggle  
👤 **Author:** Amritprit Pal Singh  
🛠 **Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn  
🐍 **Environment:** Jupyter / VS Code / Colab  

---

## 📘 Project Description

Analysis of IMDB’s most popular movies (2006–2016) including:  

- ✔ Data Cleaning  
- ✔ Missing & Duplicate Handling  
- ✔ Exploratory Data Analysis (EDA)  
- ✔ Visual Charts  
- ✔ Ratings, Revenue & Genre Insights  
- ✔ Director & Year-wise Trends  

**Columns:** Title, Genre, Director, Actors, Year, Runtime, Rating, Votes, Revenue, Metascore  

---

## 📥 Load Dataset

```python
import pandas as pd
import seaborn as sns

data = pd.read_csv("IMDB-Movie-Data.csv")
```

---

## 🔎 Data Exploration

1. **Top 10 Rows**  
```python
data.head(10)
```

2. **Last 10 Rows**  
```python
data.tail(10)
```

3. **Dataset Shape**  
```python
data.shape
print("Rows:", data.shape[0])
print("Columns:", data.shape[1])
```

4. **Dataset Info**  
```python
data.info()
```

5. **Check Missing Values**  
```python
data.isnull().sum()
sns.heatmap(data.isnull())
```

6. **Drop Missing Values**  
```python
data.dropna(inplace=True)
```

7. **Remove Duplicates**  
```python
data.duplicated().any()
data = data.drop_duplicates()
```

8. **Summary Statistics**  
```python
data.describe(include="all")
```

---

## 🎥 Insights & Analysis

9. **Movies With Runtime ≥ 180 Minutes**  
```python
data[data["Runtime (Minutes)"] >= 180]["Title"]
```

10. **Highest Average Votes Year**  
- Chart: `year_vs_votes.png`  

11. **Highest Revenue Year**  
- Chart: `year_vs_revenue.png`  

12. **Average Rating Per Director**  
```python
data.groupby("Director")["Rating"].mean()
```

13. **Top 10 Longest Movies**  
- Chart: `title_by_run.png`  

14. **Movie Count Per Year**  
- Chart: `movie_per_year.png`  

15. **Highest Revenue Movie**  
```python
data.nlargest(1, "Revenue (Millions)")["Title"]
```

16. **Top 10 Rated Movies**  
- Chart: `title_vs_rating.png`  

17. **Top 10 Revenue Movies**  
- Chart: `title_by_revenue.png`  

18. **Average Rating Per Year**  
```python
data.groupby("Year")["Rating"].mean()
```

19. **Rating vs Revenue**  
```python
sns.scatterplot(x="Rating", y="Revenue (Millions)", data=data)
```

20. **Rating Categories**  
- Excellent ≥ 7  
- Good ≥ 6  
- Average < 6  

21. **Number of Action Movies**  
```python
len(data[data["Genre"].str.contains("Action")])
```

22. **Unique Genres**  
- Extract & split Genre column → unique list  

23. **Movies Per Genre**  
- `Counter(one_d)`  

---

## 🎯 Summary

✔ Year-wise trends  
✔ Director performance  
✔ Longest movies  
✔ Highest revenue movies  
✔ Genre distribution  
✔ Rating–Revenue relationship  

---


