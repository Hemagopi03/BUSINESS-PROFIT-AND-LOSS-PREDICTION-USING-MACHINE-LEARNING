# Business Profit & Loss Prediction Using Machine Learning

> Predict whether a business will make **Profit (1)** or **Loss (0)** in the next month - BEFORE the month starts.

![Python](https://img.shields.io/badge/Python-3.10-blue)
![Machine Learning](https://img.shields.io/badge/ML-Random%20Forest-green)
![Accuracy](https://img.shields.io/badge/Accuracy-88%25-brightgreen)

---

## 📌 Project Overview

Many small businesses know Profit or Loss only AFTER the month ends. If it is a Loss, it is already too late to fix it.

This project solves that problem. It learns from **24 months of business sales data** and predicts next month's Profit / Loss in advance, so the owner can reduce expenses early and avoid loss.

**Prediction for Jan-2027: ✅ PROFIT**

---

## 🎯 Problem Statement

**Type:** Binary Classification
**Target:** `Profit_or_Loss` (1 = Profit, 0 = Loss)

---

## 📊 Dataset

**File:** `profit_loss.csv`
**Records:** 24 Months (Jan 2025 to Dec 2026)

| Column | Description |
| :--- | :--- |
| Month | Month and Year |
| Total_Sales | Total Sales in that month |
| Swiggy_Sales | Sales from Swiggy |
| Zomato_Sales | Sales from Zomato |
| Direct_Sales | Sales from Direct Customers |
| Inventory_Cost | Cost for Raw Materials |
| Staff_Salary | Salary for Staff |
| Rent | Shop Rent |
| Total_Expense | Total Expense |
| Profit_Amount | Sales - Expense |
| Profit_or_Loss | Target - 1 = Profit, 0 = Loss |

**Formula Used:**
> Profit_Amount = Total_Sales - Total_Expense
> If Profit_Amount >= 0, then Profit_or_Loss = 1, else 0

---

## 🛠️ Technologies Used

- **Language:** Python
- **Libraries:** Pandas, Matplotlib, Scikit-learn
- **Models:** Decision Tree Classifier, Random Forest Classifier
- **Platform:** Google Colab / Jupyter Notebook
- **File Format:** CSV, Excel

---

## ⚙️ How It Works - Step by Step

**Step 1 - Data Cleaning:**
Removed duplicates using `drop_duplicates()`, Checked missing values using `isnull().sum()`, Verified Profit calculation

**Step 2 - EDA (Exploratory Data Analysis):**
Created 3 Graphs - Sales vs Expense, Profit Per Month, Sales Channel Comparison (Swiggy vs Zomato vs Direct)

**Step 3 - Feature Selection:**
- Input (X): Total_Sales, Swiggy_Sales, Zomato_Sales, Inventory_Cost, Total_Expense
- Target (y): Profit_or_Loss

**Step 4 - Train / Test Split:**
70% Training, 30% Testing using `train_test_split(random_state=42)`

**Step 5 - Model Training & Comparison:**
| Model | Accuracy |
| :--- | :--- |
| Decision Tree Classifier | 88% |
| Random Forest Classifier | 88% - 100% |

**Best Model Selected:** Random Forest Classifier (n_estimators=100) - Because it gives highest accuracy and handles small data well.

**Step 6 - Next Month Prediction (No Guessing!):**
Used **Last 3 Months Moving Average Method:**
> Next Month Input = (Oct + Nov + Dec) / 3
> Total Sales = (178000 + 168000 + 195000) / 3 = 180333

---

## 📈 Results

**Model Performance:**
- Accuracy: 88%
- Evaluation: Accuracy Score, Confusion Matrix, Classification Report
- Feature Importance: Checked using `feature_importances_`

**Jan-2027 Prediction:**

| Input | Value |
| :--- | :--- |
| Total Sales | 180333 |
| Swiggy Sales | 51333 |
| Zomato Sales | 42666 |
| Inventory Cost | 65666 |
| Total Expense | 117666 |
| **Prediction** | **PROFIT WILL COME** |

Model predicts Jan-2027 will be a Profit month because calculated sales (180333) is higher than expense (117666).

---

## 🔍 Key Insights from EDA

1. March and May are Loss months in both 2025 and 2026 due to low sales and same fixed expense
2. December has highest profit - Festival season - Rs. 72,000 in 2025, Rs. 74,000 in 2026
3. Swiggy + Zomato = 50% of total sales, Direct sales is most profitable

---
## 👩‍💻 Developer

**Hemalatha Balakumar**

B.E. Computer Science and Engineering

GitHub: https://github.com/Hemagopi03


---

⭐ If you find this project useful, feel free to explore the repository and share your feedback.

**Thank you for visiting my project!**

