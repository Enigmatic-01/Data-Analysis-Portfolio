# 💰 Adult Income Dataset – Data Analysis Project

**Author:** Amritprit Pal Singh  
**Dataset:** `adult.csv`  
**Tools Used:** Python, Pandas, NumPy, Matplotlib, Seaborn  
**Environment:** Jupyter Notebook  

---

## 1. Introduction 📝

The Adult Income dataset is widely used to predict whether a person earns **more than 50K per year**.  
This project covers:  

- 🧹 Data cleaning & missing value treatment  
- 📊 Exploratory Data Analysis (EDA)  
- 🔢 Target encoding  
- 💵 Salary-based insights  
- 📈 Visualizations  

---

## 2. Dataset Information 📂

- **Rows:** (replace with `data.shape[0]`)  
- **Columns:** (replace with `data.shape[1]`)  

**Columns:**  
- Numerical: age, fnlwgt, hours-per-week  
- Categorical: workclass, education, occupation, gender  
- Target: income (<=50K or >50K)  

Used `data.info()` to check memory usage, non-null values, and data types.

---

## 3. Data Cleaning 🧹

- ✔ Replaced `'?'` with NaN in `workclass`, `occupation`, `native-country`  
- ✔ Removed all rows containing missing values  
- ✔ Checked for duplicates and removed them  
- ✔ Dropped columns: `educational-num`, `capital-gain`, `capital-loss`  

---

## 4. Random Sampling 🎲

A **50% random sample** of the dataset was created using:  
```python
data.sample(frac=0.5, random_state=111)
```

---

## 5. Exploratory Data Analysis (EDA) 📊

### A) Univariate Analysis
1. **Age distribution:**  
```python
data["age"].describe()
data["age"].hist()
```

2. **Number of persons aged 17–48:**  
```python
sum(data["age"].between(17,48))
```

3. **Workclass distribution:**  
```python
data["workclass"].hist()
```

4. **Number of people with Bachelors or Masters:**  
```python
sum(data["education"].isin(["Bachelors","Masters"]))
```

### B) Bivariate Analysis
1. **Income vs Age:**  
```python
sns.boxplot(x="income", y="age", data=data)
```

---

## 6. Target Encoding 🔢

Converted income values:  
- `<=50K` → 0  
- `>50K` → 1  

```python
data.replace(['<=50K','>50K'], [0,1], inplace=True)
```

---

## 7. Salary Insights 💵

1. **Highest earning workclass:**  
```python
data.groupby("workclass")["income"].mean()
```

2. **Income by Gender:**  
```python
data.groupby("gender")["income"].mean()
```

---

## 8. Data Type Optimization ⚡

Converted `workclass` column to category type:  
```python
data["workclass"] = data["workclass"].astype("category")
```

---

## 9. Visualizations Included 📈

- Age distribution  
- Workclass frequency  
- Income vs Age boxplot  
- Income countplot  

(All saved as PNG files in project folder)

---

## 10. Conclusion 🎯

- ✔ Most people earn `<=50K`  
- ✔ Higher income correlates with:  
  - Higher education (Bachelors, Masters, Doctorate)  
  - Specific workclasses (Private, Federal government)  
  - More working hours per week  
- ✔ Males have a higher chance of earning `>50K`  
- ✔ Dataset is suitable for building **classification models**

---


