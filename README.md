# 🛒 Sales Analytics Project

## 📊 Overview

This project focuses on analyzing supermarket transaction data to extract meaningful business insights. The workflow includes data cleaning, feature engineering, and visualization to understand customer behavior, sales trends, and store performance.

---

## 🧹 Data Cleaning

* Removed unnecessary columns (e.g., `Unnamed: 0`)
* Handled missing values using mean (numerical) and mode (categorical)
* Removed duplicate records
* Converted `timestamp` to datetime format

---

## ⚙️ Feature Engineering

Created new features from timestamp to enable better analysis:

* **Hour** → To identify peak shopping times
* **Day** → To analyze sales by weekday
* **Month** → To observe monthly trends

---

## 📈 Data Visualization

Used Matplotlib and Seaborn to create visual insights:

* Sales distribution across customer types
* Top-selling products
* Store-wise revenue comparison
* Payment method usage
* Sales trends over time

---

## 🧠 Key Insights

* Customer types show similar spending behavior
* Certain days and hours have higher sales activity
* Some stores outperform others in total revenue
* Payment methods vary but show clear preferences

---

## 🛠️ Technologies Used

* Python 🐍
* Pandas
* Matplotlib
* Seaborn
* Google Colab

---

## 📁 Project Structure

```
sales_analytics_project/
│
├── supermarket_transactions.csv   # Raw dataset
├── Supermarket_Sales_Analysis.ipynb   # Analysis notebook
├── README.md
```

---

## 🚀 How to Run

1. Download the repository
2. Open the `.ipynb` file in Google Colab or Jupyter Notebook
3. Run all cells to reproduce the analysis

---

## 🎯 Conclusion

This project demonstrates how raw data can be transformed into actionable insights using data cleaning, visualization, and basic analytics techniques.

---

⭐ If you found this project useful, feel free to explore and improve it!
