# InternSpark_Projects_Task-1
Customer Segmentation & Behavior Analysis – Alfido Tech
🚀 Project Overview

This project analyzes customer transaction data to identify patterns, segment customers, and detect churn risk. Using RFM analysis and K-Means clustering, the analysis provides actionable recommendations to improve engagement and business performance.

📊 Dataset

The dataset includes:

Column	Description
Customer ID	Unique customer identifier
Purchase Date	Date of transaction
Product Category	Category of purchased product
Product Price	Price per unit
Quantity	Number of items bought
Total Purchase Amount	Total spent per transaction
Payment Method	Payment type used
Customer Age	Age of customer
Returns	Whether the purchase was returned
Gender	Gender of customer
Churn	Churn status (Yes/No)
🛠 Methodology

Data Cleaning

Remove duplicates and missing values

Convert Purchase Date to datetime

Standardize column names

Feature Engineering

RFM (Recency, Frequency, Monetary) features

Customer Segmentation

Normalize RFM features

Apply K-Means clustering

Identify customer segments

Visualization

Cluster distribution

Monthly sales trends

Product category insights

Churn distribution

Churn Analysis

Identify high-risk customers based on recency and frequency

📌 Customer Segments
Cluster	Segment Name	Description
0	High Value	Frequent buyers with high spending
1	At Risk	Inactive customers likely to churn
2	New Customers	Recent buyers with low frequency
3	Low Value	Low spending and infrequent buyers
🔑 Key Findings

20% of customers contribute ~60% of revenue

High churn risk linked to low frequency and high recency

Sales peak during certain months (seasonal trends)

Product category drives purchase behavior

💡 Recommendations

Implement loyalty programs for high-value customers

Target at-risk customers with personalized offers

Use product recommendations based on past behavior

Introduce bundle offers to increase purchase frequency

Optimize marketing campaigns for seasonal peaks

🛠 Tools & Technologies

Python: Pandas, NumPy

Scikit-learn: K-Means, StandardScaler

Visualization: Matplotlib, Seaborn

Notebook: Jupyter / Google Colab

Report: PDF summary of analysis

📂 Repository Structure
Customer_Segmentation_Project/
├── Customer_Segmentation.ipynb   # Jupyter Notebook
├── customer_transactions.csv     # Dataset
├── Customer_Segmentation_Report.pdf  # PDF Report
└── README.md                     # This README

Jenifer Shalika S
Data Analyst Trainee
