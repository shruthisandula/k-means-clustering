# 🛍️ Customer Segmentation with K-Means

This project demonstrates customer segmentation using K-Means clustering on the Mall Customers dataset.
The goal is to group customers based on their Annual Income and Spending Score to help businesses make data-driven marketing decisions.

# 📁 Dataset

Source: Mall Customers Dataset (commonly used in ML tutorials)
File: Mall_Customers.csv

The dataset contains:

CustomerID

Gender

Age

Annual Income (k$)

Spending Score (1–100)

# ⚙ Steps Followed
# 1️⃣ Data Preparation

Load the dataset using pandas.

Explore the data: shape, data types, missing values.

Perform basic data cleaning.

# 2️⃣ Exploratory Data Analysis (EDA)

Visualize gender distribution.

Analyze Age, Annual Income, and Spending Score distributions.

Scatter plots to check natural grouping patterns.

# 3️⃣ Finding Optimal Number of Clusters

Applied Elbow Method using inertia_ from K-Means.

Plotted Within-Cluster-Sum-of-Squares (WCSS) to choose optimal k.

# 4️⃣ K-Means Clustering

Fit K-Means model with selected k.

Predict cluster labels for all customers.

Assign cluster labels back to the dataset.

# 5️⃣ Cluster Visualization

Scatter plots (Annual Income vs Spending Score) with distinct colors for each cluster.

Highlighted centroids of each cluster.

# 6️⃣ Insights

Identified high-spending and low-spending customer groups.

Labeled clusters (e.g., “Target Customers”, “Careful Customers”, etc.).

🔧 Tools & Libraries Used

Python 3.x

pandas – data manipulation

numpy – numerical operations

matplotlib & seaborn – visualization

scikit-learn – K-Means clustering

# 📌 How to Run

Install dependencies:

pip install pandas numpy matplotlib seaborn scikit-learn


Run the script or notebook:

python kmeans_clustering.py


or open in Jupyter/Colab and run all cells step by step.

📊 Key Results

Optimal number of clusters: 5 (based on Elbow Method).

Clear segmentation of customers into groups:

High income – high spenders

High income – low spenders

Medium income – average spenders

Low income – budget spenders

Young/active spenders

These insights help businesses target the right customer segments with tailored marketing strategies.
