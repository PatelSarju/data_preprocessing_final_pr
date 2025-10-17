# 💼 Data Science Project – Credit Risk Data Preprocessing & Conceptual Foundation

## 📘 Overview
This project covers both the **conceptual foundation (Part A)** and the **practical implementation (Parts B–H)** of a complete data preprocessing and feature engineering pipeline using Python.

---

## 🧠 Part A: Conceptual Foundation

### 📊 1. What is Data Analysis?
- 🔍 Data Analysis means studying data to find patterns and insights.  
- 🧼 Steps: Collect → Clean → Explore → Analyze → Interpret.  
- 🎯 Helps make better decisions using data-driven insights.  
- 💡 *Example:* Analyzing customer data to find who might default on a loan.

---

### 🗂️ 2. How to Plan a Data Science Project
- 🎯 **Define the Problem** – What question are we solving?  
- 📥 **Collect Data** – From CSV, SQL, or APIs.  
- 🧹 **Clean & Explore** – Handle missing and inconsistent data.  
- 🧱 **Feature Engineering** – Create meaningful features.  
- 🧮 **Model Building** – Train and evaluate ML models.  
- 🚀 **Deployment & Monitoring** – Use and improve the model continuously.

---

### 🤖 3. How to Frame a Machine Learning Problem
- 💡 Convert a real-world problem into an ML task.  
- 📈 Identify **inputs (features)** and **output (target)**.  
- 🧠 Choose the learning type:
  - Supervised (e.g., predict loan default)  
  - Unsupervised (e.g., group customers)  
- 📏 Define performance metrics (accuracy, F1 score, RMSE, etc.).

**Example:**  
Predict whether a customer will default → Classification Problem.

---

### 🔢 4. Tensors Explained (with NumPy)
- 🧮 **Tensors** are containers for numbers — they can be 0D, 1D, 2D, or higher.  
- 🔢 **Scalar (0D):** One number → `np.array(7)`  
- 📏 **Vector (1D):** Line of numbers → `np.array([1, 2, 3])`  
- 🧾 **Matrix (2D):** Grid → `np.array([[1, 2, 3], [4, 5, 6]])`  
- 🧊 **3D Tensor:** Stack of matrices → used in deep learning.

---

## ⚙️ Part B–H: Data Preprocessing & Feature Engineering

### 🧩 Part B: Data Acquisition
- 📂 Loaded data from **CSV**.  
- 🧾 Parsed **JSON** for customer metadata.  
- 🗄️ Pulled data from **SQL** database.  
- 🌐 Accessed **API data** for external indicators.  

---

### 🧹 Part C: Data Understanding & Cleaning
- 🔍 Explored dataset using `info()` and `describe()`.  
- 🧾 Generated a **data profiling report** using `ydata_profiling`.  
- 🧼 Handled missing values using:  
  - Simple Imputer (mean/median/most frequent)  
  - KNN Imputer  
  - MICE (Iterative Imputer)  
  - Complete Case Analysis  

---

### ⚠️ Part D: Outlier Handling
- 📊 Detected and capped outliers using:  
  - Z-Score Method  
  - IQR Method  
  - Percentile Method  
  - Winsorization Technique  

---

### 🧠 Part E: Feature Engineering
- 🕒 Extracted **Year, Month, Day, Weekday** from `join_date`.  
- 🔤 Encoded categorical data:  
  - Ordinal, Label, and One-Hot Encoding.  
- 🔢 Encoded numerical data:  
  - Binning, Binarization, Quantile Binning, K-Means Binning.  

---

### ⚖️ Part F: Feature Scaling
- 📈 Applied scaling methods:  
  - Standardization (Z-score)  
  - Normalization  
  - Min-Max, MaxAbs, and Robust Scaling  

---

### 🔄 Part G: Feature Construction & Transformation
- 🧮 Created new features:  
  - Debt-to-Income Ratio  
  - Average Monthly Transactions  
  - Spending-to-Income Ratio  
- 🔧 Applied transformations:  
  - Log, Reciprocal, Square Root  
  - Box-Cox and Yeo-Johnson  
  - Used `ColumnTransformer` to apply transformations to multiple columns  

---

### 📊 Part H: Final Deliverable
- ✅ Produced the **final cleaned and transformed dataset**.  
- 💾 Saved as `final_cleaned_transformed_dataset.csv`.  
- 📝 Report includes:  
  - Missing value strategies used  
  - Outlier treatment results  
  - Encoding and scaling details  
  - Newly engineered features  
  - Final dataset shape and readiness for ML modeling  

---

## 🧰 Tools & Libraries Used
- 🐍 Python  
- 🧮 NumPy & Pandas  
- ⚙️ Scikit-learn, SciPy  
- 📊 ydata_profiling  
- 🗃️ SQLite, Requests  

---

## ✅ Summary
- 📚 **Part A:** Covered basic data science and ML concepts.  
- ⚙️ **Parts B–H:** Implemented full preprocessing and transformation pipeline.  
- 🧠 **Outcome:** Clean, encoded, and scaled dataset ready for machine learning models.