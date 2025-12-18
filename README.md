Mall Customers Segmentation using K-Means

📌 Project Overview

This project performs customer segmentation using the Mall Customers dataset and the K-Means clustering algorithm. The goal is to group customers based on their purchasing behavior to help businesses understand different customer types.

📂 Dataset Information

Dataset Name: Mall Customers Dataset
Source: Kaggle (Customer Segmentation Tutorial)
File Name: Mall_Customers.csv
Type: Unsupervised learning dataset

Dataset Columns

Column Name		Description
CustomerID		Unique customer identifier
Gender			Male / Female
Age			Customer age
Annual Income (k$)	Annual income in thousand dollars
Spending Score (1-100)	Spending behavior score

🎯 Objective

To segment customers into different groups using K-Means clustering based on:
Annual Income
Spending Score

🧠 Algorithm Used

K-Means Clustering
Type: Unsupervised Machine Learning Algorithm
Used to group similar data points into clusters
Number of clusters determined using the Elbow Method

⚙️ Technologies Used

Python
Google Colab / Jupyter Notebook
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn

📊 Methodology

1. Load dataset from GitHub URL
2. Perform basic data cleaning
3. Select relevant features
4. Visualize data distribution
5. Use Elbow Method to find optimal clusters
6. Apply K-Means algorithm
7. Visualize clusters

📈 Model Evaluation

Since K-Means is an unsupervised algorithm, accuracy is not applicable.

📌 Results

Customers were successfully segmented into multiple clusters.
Each cluster represents a distinct customer group.
Visualization clearly shows customer behavior patterns.

✅ Conclusion

This project demonstrates how K-Means clustering can be used to analyze customer behavior and perform market segmentation. The insights gained can help businesses make better marketing decisions.
