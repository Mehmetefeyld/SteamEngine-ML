# SteamEngine ML: Video Games Data Analysis

This repository contains a multi-stage machine learning project focusing on the gaming industry. Using three distinct datasets, the project explores game success prediction, global sales forecasting, and market segmentation through various ML algorithms.

## 📌 Project Overview

The study is divided into three core machine learning tasks:

### 1. Classification: Steam Game Success Prediction
Predicting whether a game will be "Successful" based on user engagement and platform features.
* **Models:** Logistic Regression, Random Forest, SVM.
* **Best Performer:** Logistic Regression (Optimized via GridSearchCV).
* **Key Metrics:** Accuracy: 61%, ROC-AUC: 0.66.

### 2. Regression: Global Sales Forecasting
Predicting total worldwide sales (`Global_Sales`) using historical video game data.
* **Models:** Linear Regression, Random Forest, Gradient Boosting.
* **Best Performer:** Gradient Boosting Regressor.
* **Key Metrics:** RMSE: 1.41, R²: 0.15.

### 3. Clustering: Store Market Segmentation
Grouping Steam games into natural clusters based on user reviews and release timelines.
* **Algorithms:** KMeans, DBSCAN, BIRCH.
* **Visualization:** Dimensionality reduction using PCA for 2D cluster mapping.
* **Evaluation:** Silhouette Score and Davies-Bouldin Index.

---

## 🛠️ Tech Stack & Environment

* **Language:** Python 3.x
* **Core Libraries:** Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn.
* **Development:** Jupyter Notebook.
* **Hardware Used:** 12th Gen Intel Core i7, 16GB RAM.

---

## 📂 Repository Structure

* `notebooks/`: Contains the full Jupyter Notebook with data cleaning, EDA, and model training.
* `reports/`: Detailed project documentation (PDF) explaining the methodology and results.
* `data/`: (Optional) Placeholder for dataset links or small samples.

---

## 🚀 How to Run

1. Clone the repository:
   ```bash
   git clone [https://github.com/username/SteamEngine-ML.git](https://github.com/username/SteamEngine-ML.git)
   
   pip install -r requirements.txt

   jupyter notebook notebooks/makine_ogrenmesi_odev.ipynb
