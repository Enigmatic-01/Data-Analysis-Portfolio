# 🚢 Titanic Survival Analysis – Data Cleaning & EDA Project

**Author:** Amritprit Pal Singh  
**Dataset:** `train.csv`  
**Tools Used:** Python, Pandas, NumPy, Matplotlib, Seaborn  
**Environment:** Jupyter Notebook  

A complete analysis of the Titanic dataset including:  
- 🧹 Data Cleaning  
- 🩺 Handling Missing Values  
- ⚙️ Feature Engineering  
- 📊 Univariate & Bivariate Analysis  
- 🔢 Encoding  
- 📈 Visualizations  

---

## 1. Dataset Overview

The dataset includes passenger information such as:  
- 🧍 Name, Sex, Age  
- 🎟 Ticket, Fare  
- 🛳 Cabin, Embarked  
- 👨‍👩‍👧‍👦 Family Count (SibSp, Parch)  
- 🎯 Survival Status (0 = No, 1 = Yes)  

Used commands:  
```python
data.head()
data.tail(3)
data.info()
data.describe(include="all")
```

---

## 2. Dataset Shape

**Total Rows:** (replace)  
**Total Columns:** (replace)  

```python
data.shape
```

---

## 3. Data Cleaning 🧹

**A. Dropped Unnecessary Column**  
- `Cabin` (too many missing values)  
```python
data.drop("Cabin", axis=1)
```

**B. Handling Missing Values**  
- Filled `Embarked` with `'S'`  
- Filled `Age` with mean age  

**C. Checked Missing Values**  
- Used heatmap and percentage calculations  

---

## 4. Categorical Encoding 🔢

**Gender Encoding:**  
```python
data["Gender"] = data["Sex"].map({"male":1, "female":0})
```

**Inserted New Gender Column:**  
```python
data.insert(5, "Gender_new", x)
```

**One-hot Encoding for Embarked:**  
```python
pd.get_dummies(data, columns=["Embarked"], drop_first=True)
```

---

## 5. Data Filtering 🔍

- Selected `Name`, `Age`  
- Filtered Male Passengers  
- Filtered Survived Passengers  

---

## 6. Univariate Analysis 📊

- **Survival Count:** Visualized using countplot  
- **Passenger Class Distribution:** 1st, 2nd, 3rd class countplot  
- **Gender Distribution:** Male vs Female countplot  
- **Age Distribution:** Histogram & Boxplot  

---

## 7. Bivariate Analysis 🔗

- **Survival by Gender:** Females have higher survival rate  
- **Survival by Class:** 1st > 2nd > 3rd class passengers survived more  

---

## 8. Feature Engineering ⚙️

- **Family Size:**  
```python
data["family_size"] = data["SibSp"] + data["Parch"]
```

- **Fare Per Person:**  
```python
data["fare_per_person"] = data["Fare"] / (data["family_size"] + 1)
```

---

## 9. Visualizations Included 📈

- Survived Count Plot  
- Passenger Class Plot  
- Gender Count Plot  
- Age Histogram  
- Age Boxplot  
- Sex vs Survival Barplot  
- Pclass vs Survival Barplot  

---

## 10. Conclusion 🎯

This project demonstrates:  
- 🧹 Effective data cleaning  
- 🩺 Understanding missing value treatment  
- 🔢 Encoding categorical features  
- 🧍‍♂️ Analysis of key survival factors  
- 📊 Visualization of patterns in Titanic dataset  

---


