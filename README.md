
# Customer Segmentation and Churn Prediction

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white" alt="scikit-learn"/>
  <img src="https://img.shields.io/badge/XGBoost-0061A8?style=for-the-badge&logo=xgboost&logoColor=white" alt="XGBoost"/>
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas"/>
</p>

An end-to-end data science project to segment customers and predict churn risk, enabling targeted retention strategies.

---

## 💡 The Problem Statement

For any subscription-based business, customer churn is a critical issue. However, businesses often don't know *who* is about to leave until it's too late. Sending generic discount offers to every customer is expensive and ineffective. To optimize retention efforts, businesses need a data-driven way to identify at-risk customers and understand their characteristics to create targeted, effective marketing campaigns.

## 🚀 The Solution: A Technical Deep-Dive

This project builds a two-part system to address customer churn proactively.

1.  **Customer Segmentation (Unsupervised Learning):**
    -   The first step is to understand the customer base. Using behavioral data (e.g., login frequency, features used, monthly charges, tenure), I applied an **unsupervised clustering algorithm, K-Means**, to group customers into distinct segments.
    -   This process involves feature scaling, dimensionality reduction using **Principal Component Analysis (PCA)** for visualization, and determining the optimal number of clusters. The resulting segments could be "Power Users," "New Users," "Occasional Users," and "At-Risk/Dormant Users."

2.  **Churn Prediction (Supervised Learning):**
    -   With a labeled historical dataset (customers who have churned vs. those who haven't), I trained a **supervised classification model** to predict future churn.
    -   The pipeline involves extensive feature engineering, handling class imbalance using techniques like SMOTE, and training several models.
    -   I implemented a **Gradient Boosting model (XGBoost)**, which consistently provided the best performance in terms of accuracy and AUC-ROC score. The final model outputs a churn probability for each customer.

By combining segmentation and prediction, the business can move from generic marketing to a highly targeted strategy, for example: offering a feature tutorial to a "New User" with high churn risk versus offering a loyalty discount to a "Power User" with high churn risk.

## 🛠️ Tech Stack

- **Language:** Python
- **Data Analysis:** Pandas, NumPy
- **Machine Learning:** Scikit-learn (K-Means, PCA, Logistic Regression), XGBoost
- **Visualization:** Matplotlib, Seaborn
- **Deployment:** Flask (for a prediction API)

## ⚙️ Getting Started

1.  Clone the repository and install dependencies from `requirements.txt`.
2.  Run the Jupyter Notebook `01-EDA-and-Clustering.ipynb` to explore the data and perform segmentation.
3.  Execute `src/train_model.py` to train and save the churn prediction model.
4.  Run `src/app.py` to start the Flask API for real-time predictions.

## 📜 License

This project is licensed under the MIT License.
