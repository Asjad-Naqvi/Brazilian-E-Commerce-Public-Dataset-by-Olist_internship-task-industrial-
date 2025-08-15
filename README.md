# Brazilian-E-Commerce-Public-Dataset-by-Olist_internship-task-industrial-
Brazilian E-Commerce Data Analysis
📌 Overview

This project analyzes data from Olist Store, a Brazilian online marketplace. The dataset contains over 100,000 orders from 2016 to 2018, with details on orders, geolocation, payments, sellers, and products.

The goal is to uncover patterns in online shopping behavior in Brazil, identify top-performing products and sellers, and explore how geography influences e-commerce activity.

🎯 Objectives

Perform exploratory data analysis (EDA) on the Brazilian e-commerce dataset.

Identify top 10 products and top 10 sellers by performance.

Analyze order distribution by geolocation.

Understand Brazilian consumer behavior in online shopping.

Generate insights for sellers and platform operators.

📂 Dataset Description

The dataset includes multiple tables:

Orders – Order IDs, customer IDs, timestamps, order statuses.

Geolocation – Latitude and longitude of customers and sellers.

Payments – Payment methods and transaction amounts.

Sellers – Seller IDs and location details.

Products – Product categories, dimensions, and other attributes.

🛠 Tools & Libraries

The notebook uses:

Python 3

Pandas – Data manipulation

NumPy – Numerical operations

Matplotlib & Seaborn – Data visualization

Geopandas / Folium (if applicable) – Geographical data visualization

Jupyter Notebook – Interactive coding environment

📊 Analysis & Steps

Data Loading & Cleaning

Handling missing values (e.g., forward-filling customer date).

Feature engineering with delivery and estimated time.

Creating a "Weekly" feature for temporal analysis.

Geographical Analysis

Mapping order locations across Brazil.

Identifying regions with highest purchase rates.

Observing that São Paulo dominates order counts.

Product & Seller Insights

Ranking products by popularity and sales volume.

Identifying top-performing sellers.

Analyzing gaps between top and lower-ranked performers.

Customer Behavior Patterns

Payment preferences.

Delivery timelines.

Seasonal and weekly order trends.

🔍 Key Insights

Geography Matters – The majority of orders originate from Brazil’s east coast, especially São Paulo.

Top Sellers Dominate – A few sellers capture a large portion of sales volume.

Product Popularity – Certain categories consistently outperform others.

Delivery Timelines – There’s a measurable gap between estimated and actual delivery times.

🚀 How to Use

Clone the repository or download the .ipynb file.

Install dependencies:

pip install pandas numpy matplotlib seaborn geopandas folium


Open the notebook:

jupyter notebook Brazilian_E-Commerce_Data_Analysis.ipynb


Run the cells sequentially to reproduce the analysis.

📌 Future Enhancements

Build a predictive model for delivery time estimation.

Apply clustering to segment customers by buying patterns.

Create a dashboard for interactive e-commerce analytics.
