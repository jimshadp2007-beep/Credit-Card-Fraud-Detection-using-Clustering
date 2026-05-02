
# 💳 Credit Card Fraud Detection using Clustering

## 📌 Project Overview
This project uses **unsupervised learning (K-Means clustering)** to detect fraudulent credit card transactions.

Fraud detection is treated as an **anomaly detection problem** because fraudulent transactions are extremely rare compared to normal ones.

---

## 📂 Dataset
- Source: Kaggle  
- Link: https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud  

### Dataset Information
- Total transactions: 284,807  
- Fraud cases: 492 (~0.17%)  
- Features: 30  
- Target:
  - `0` → Normal
  - `1` → Fraud

---

## 🎯 Objective
To detect anomalies (fraudulent transactions) using clustering **without using labels during training**.

---

## ⚙️ Workflow

### 1. Data Understanding
- Loaded dataset
- Checked shape, columns, missing values
- Observed highly imbalanced target distribution

### 2. Data Preprocessing
- Removed `Class` column for training
- Applied feature scaling using StandardScaler

### 3. Clustering
- Applied K-Means algorithm
- Used Elbow Method to choose optimal K
- Selected K = 2

### 4. Anomaly Detection
- Calculated distance of each point from cluster centroid
- Selected top 1% farthest points as anomalies

### 5. Evaluation
- Compared predictions with actual labels
- Metrics used:
  - Confusion Matrix
  - Precision
  - Recall

### 6. Visualization
- Reduced dimensions using PCA
- Plotted clusters and detected anomalies

---

## 📊 Results

- K-Means was able to detect some anomalies
- Performance is limited due to:
  - Extreme class imbalance
  - Complex fraud patterns

### Metrics
- Precision: Measures correctness of detected frauds
- Recall: Measures how many frauds were detected

---

## 📉 Example Confusion Matrix


---

## 🚀 Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

---

## 📁 Project Structure

