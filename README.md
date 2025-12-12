# 🛍️ Mall Customer Segmentation & Persona Analysis

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Library](https://img.shields.io/badge/Library-Scikit--Learn-orange)
![Method](https://img.shields.io/badge/Method-Clustering-green)

## 📌 Project Overview
In the retail industry, generic marketing campaigns often fail to engage customers effectively. This project applies **Unsupervised Machine Learning** techniques to segment customers of a shopping mall based on their **Annual Income** and **Spending Score**.

The goal is to identify distinct customer **personas** (clusters) to help the marketing team design targeted strategies, such as loyalty programs for high-spenders or discount campaigns for churn-risk groups.

## 🚀 Key Highlights
* **Algorithm Selection:** Compared **K-Means**, **Hierarchical Clustering**, and **DBSCAN**.
    * *Result:* K-Means and Hierarchical Clustering provided the most distinct and actionable segments due to the spherical nature of the clusters.
* **Statistical Analysis:** Analyzed skewness in `Annual Income`. Tested **Log Transformation** (-0.76 skewness) vs. **Original Distribution**, deciding to proceed with the original data for better interpretability and distribution integrity.
* **Optimization:** Used the **Elbow Method** to scientifically determine the optimal number of clusters (**K=5**).
* **Scaling:** Applied `StandardScaler` to ensure income and score features contribute equally to the distance calculations.

## 📊 Methodology (CRISP-DM)

### 1. Data Understanding & EDA
* Analyzed the relationship between *Annual Income* and *Spending Score*.
* **Observation:** Distinct blobs (groups) were visible even before modeling, suggesting a high potential for clustering.

### 2. Modeling Strategy
* **K-Means Clustering:** Chosen as the primary model.
* **Hierarchical Clustering (Agglomerative):** Used to generate a **Dendrogram**, confirming the existence of 5 main branches (clusters).
* **DBSCAN:** Tested for outlier detection but was less effective for this specific dataset structure compared to centroid-based methods.

## 📈 Customer Segments (Results)
Based on the analysis, we identified **5 unique customer profiles**:

| Cluster Color | Segment Name | Characteristics | Marketing Strategy |
| :--- | :--- | :--- | :--- |
| 🔵 **Blue** | **Temkinli Müşteriler (Cautious)** | High Income, Low Spending | Promote "Quality" & "Exclusivity". Avoid discount spam. |
| 🔴 **Red** | **Standart Müşteriler (Standard)** | Medium Income, Medium Spending | Focus on retention. Offer standard loyalty rewards. |
| 🟣 **Pink** | **Sevilen Müşteriler (VIP)** | High Income, High Spending | **Top Priority.** Assign personal shoppers, VIP access, and premium services. |
| 🟢 **Cyan** | **Dikkatsiz Harcayanlar (Careless)** | Low Income, High Spending | Offer installment plans, "Buy Now Pay Later", and seasonal sales. |
| 🟠 **Green** | **Tasarruflu Müşteriler (Sensible)** | Low Income, Low Spending | Target with essential product coupons and flash sales. |

## 🛠️ Technologies Used
* **Python**: Core programming language.
* **Scikit-learn**: For K-Means, DBSCAN, Hierarchical Clustering, and Scaling.
* **Scipy**: For Dendrogram visualization.
* **Seaborn & Matplotlib**: For visualizing clusters and distributions.

## 📂 Project Structure
├── data/ │ └── Mall_Customers.csv # Dataset ├── notebooks/ │ └── customer_segmentation.ipynb # Full analysis & modeling code ├── images/ │ ├── elbow_method.png # Optimal K determination │ ├── dendrogram.png # Hierarchical structure │ └── final_clusters.png # Segment visualization ├── README.md # Project Report └── requirements.txt # Dependencies


## 📢 Conclusion
This project demonstrates that customer data is not just numbers; it's a story of behavior. By leveraging clustering algorithms, we transformed raw data into actionable business intelligence, providing a clear roadmap for personalized marketing.

---
*Author: [Ahmet Canberk UNAL/https://www.linkedin.com/in/ahmet-canberk-ünal-906688166]*