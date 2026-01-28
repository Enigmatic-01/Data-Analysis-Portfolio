# 🛒 Ecommerce Purchases Dataset – Data Analysis Report

📌 **Project Author:** Amritprit Pal Singh  
📁 **Dataset:** `Ecommerce Purchases.csv`  
🛠 **Tools Used:** Python, Pandas, NumPy, Seaborn, Matplotlib  
🐍 **Environment:** Jupyter Notebook / VS Code / Google Colab  

---

## 📘 Project Description

This project performs a **full data analysis** on the "Ecommerce Purchases" dataset.  
It includes data inspection, cleaning, analysis, and visualizations such as:  

- 🕒 Purchase time distribution  
- 💳 Credit card expiration analysis  
- 📧 Email provider popularity  
- 💰 Price statistics  
- 👷 Job role analysis  

---

## 📥 Load Dataset

```python
import pandas as pd

data = pd.read_csv("Ecommerce Purchases.csv")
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

3. **Check Datatypes of Each Column**  
```python
data.dtypes
```

4. **Check Null Values**  
```python
data.isnull().sum()
```

5. **Total Rows and Columns**  
```python
len(data.columns)
len(data)
data.info()
```

---

## 💰 Purchase Price Analysis

- **Highest Purchase Price:** `data["Purchase Price"].max()`  
- **Lowest Purchase Price:** `data["Purchase Price"].min()`  
- **Average Purchase Price:** `data["Purchase Price"].mean()`  

---

## 🌍 Language & Job Insights

- **Number of people with French (fr) as language:**  
```python
len(data[data["Language"] == "fr"])
```

- **Job titles containing 'Engineer':**  
```python
len(data[data["Job"].str.contains("engineer", case=False)])
```

---

## 📨 Specific Queries

- **Email of person with IP 132.207.160.22:**  
```python
data[data["IP Address"] == "132.207.160.22"]["Email"]
```

- **Mastercard users with purchase > 50:**  
```python
len(data[(data["CC Provider"] == "Mastercard") & (data["Purchase Price"] > 50)])
```

- **Email of person with Credit Card 4664825258997302:**  
```python
data[data["Credit Card"] == "4664825258997302"]["Email"]
```

---

## 🕒 Purchase Time Analysis

- Purchases made in AM vs PM:  
```python
data["AM or PM"].value_counts()
```  
- Pie chart saved as: `purchasing_time.png`  

---

## 💳 Credit Card Expiration Analysis

- Credit cards expiring in 2020:  
```python
exp_2020 = data[data["CC Exp Date"].str.split("/").str[1] == "20"]
count_2020 = exp_2020.shape[0]
```  
- Bar chart saved as: `credit_card_expiration_comparison.png`  

---

## 📧 Top Email Providers

- **Top 5 most popular email providers:**  
```python
tops = data["Email"].apply(lambda x: x.split("@")[1]).value_counts().head()
```  
- Bar chart saved as: `top_email_providers.png`  

---

## 🖼️ Images Generated

- `purchasing_time.png`  
- `credit_card_expiration_comparison.png`  
- `top_email_providers.png`  

---

## 🎯 Summary

This project provides insights into:  

- 🕒 Purchase behaviors (AM vs PM)  
- 💳 Credit card usage patterns  
- 👷 Popular job roles and languages  
- 📧 Email provider trends  
- 💰 Price statistics and customer demographics  

---

