# 🛍️ Customer Segmentation using KMeans Clustering

This project is part of my internship (Task 3), where I perform customer segmentation using machine learning techniques. The goal is to group customers into distinct clusters based on their purchasing behavior to help businesses better understand and target their customers.

---

## 📌 Objective

- Use unsupervised learning (KMeans) to segment customers.
- Preprocess and scale data to improve clustering performance.
- Apply PCA for dimensionality reduction and visualization.
- Interpret the results to describe characteristics of each customer segment.

---

## 🧩 Technologies Used

- Python 🐍
- Pandas 📊
- Scikit-learn 🤖
- Matplotlib & Seaborn 📈

---

## 🔍 Dataset

The dataset contains information about customer demographics and purchasing behavior. It includes features such as:
- Age
- Annual Income
- Spending Score
- Gender (categorical)

*(Note: The dataset used is either publicly available or provided by the internship company.)*

---

## 🔨 Steps Performed

1. **Data Loading and Exploration**
   - Loaded and inspected dataset using pandas.
   - Checked for null values and data types.

2. **Data Preprocessing**
   - Handled missing values.
   - Encoded categorical features (if necessary).
   - Scaled numerical values using `StandardScaler`.

3. **Clustering using KMeans**
   - Applied Elbow Method to determine optimal number of clusters.
   - Performed KMeans clustering and added cluster labels to the dataset.

4. **Cluster Analysis**
   - Grouped by clusters to interpret differences in customer behavior.
   - Identified trends in age, income, and spending for each segment.

5. **Visualization**
   - Used PCA to reduce data to 2 dimensions.
   - Visualized clusters using scatter plots.

---

## 📈 Results

- Successfully segmented customers into distinct clusters.
- Each cluster shows meaningful patterns (e.g., high-income, low-spending vs. low-income, high-spending groups).
- PCA plots visually confirm the separation of clusters.

---

## 📁 Folder Structure

