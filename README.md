## 🧩 **Customer Segmentation using KMeans Clustering**

### 📖 **Project Overview**

This project aims to **segment customers** of a mall based on their **demographic and spending behavior**.
Using **KMeans clustering**, we identify distinct groups of customers to help businesses better understand and target their audience.

---

### 🎯 **Objectives**

* Analyze customer data to discover patterns and clusters.
* Segment customers based on **age**, **income**, and **spending score**.
* Visualize customer segments and extract business insights.
* Provide actionable recommendations for marketing and sales teams.

---

### 🧠 **Key Learnings**

Through this project, I practiced:

* Data cleaning and preprocessing with **pandas** and **numpy**
* Exploratory Data Analysis (EDA) with **seaborn** and **matplotlib**
* Applying **KMeans clustering** (unsupervised learning)
* Interpreting and visualizing cluster insights
* Communicating data-driven business conclusions

---

### 🧰 **Technologies Used**

* Python 🐍
* pandas, numpy
* matplotlib, seaborn
* scikit-learn
* Jupyter Notebook

---

### 📂 **Dataset**

**Mall Customer Segmentation Dataset**
Source: [Kaggle – Customer Segmentation Tutorial Dataset](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-dataset)

The dataset contains:

| Column                 | Description                                           |
| ---------------------- | ----------------------------------------------------- |
| CustomerID             | Unique ID of each customer                            |
| Gender                 | Male/Female                                           |
| Age                    | Age of the customer                                   |
| Annual Income (k$)     | Income in thousand dollars                            |
| Spending Score (1-100) | Score assigned by the mall based on spending behavior |

---

### 🔍 **Process**

#### 1. **Data Preparation**

* Removed unnecessary columns (`CustomerID`)
* Encoded categorical variables (`Gender`)
* Standardized numerical features for clustering

#### 2. **Exploratory Data Analysis**

* Explored age, income, and spending distributions
* Visualized relationships with pair plots and heatmaps

#### 3. **Clustering**

* Used the **Elbow Method** to find the optimal number of clusters (k=5)
* Applied **KMeans algorithm** to segment customers
* Assigned each customer a cluster label

#### 4. **Visualization**

* 2D and 3D scatter plots showing customer clusters
* Highlighted income and spending score relationships

#### 5. **Insights**

| Cluster | Profile                            | Description                   |
| ------- | ---------------------------------- | ----------------------------- |
| 0       | Low Income, Low Spending           | Price-sensitive customers     |
| 1       | High Income, High Spending         | Premium and loyal customers   |
| 2       | Moderate Income, High Spending     | Young and trend-driven        |
| 3       | High Income, Low Spending          | Potential customers to target |
| 4       | Moderate Income, Moderate Spending | Average customers             |

---

### 📊 **Results**

* Identified **5 distinct customer groups**
* Found clear differences between **income** and **spending behavior**
* Suggested targeted marketing strategies:

  * Focus on **Cluster 1** for premium offers
  * Convert **Cluster 3** through promotions
  * Retain **Cluster 2** with loyalty programs

---

### 🚀 **How to Run**

1. Clone the repository:

   ```bash
   git clone https://github.com/<your-username>/customer-segmentation.git
   ```
2. Navigate to the project folder:

   ```bash
   cd customer-segmentation
   ```
3. Install required packages:

   ```bash
   pip install -r requirements.txt
   ```
4. Open the notebook:

   ```bash
   jupyter notebook customer_segmentation.ipynb
   ```

---

### 🏁 **Conclusion**

This project demonstrates how **unsupervised learning** can reveal meaningful business insights.
By understanding customer clusters, companies can **tailor marketing campaigns**, **optimize product recommendations**, and **increase revenue**.

---

### 👤 **Author**

**Ngounga Njoya Charles Emmanuel**
🔗 GitHub: (https://github.com/charlesngounga)
📧 Email: [ngunga.ch@yandex.ru](mailto:ngunga.ch@yandex.ru)


