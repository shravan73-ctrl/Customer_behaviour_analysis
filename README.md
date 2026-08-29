📊 Customer Behaviour Analytics: End-to-End Insights & Pipeline
An end-to-end data analytics project analyzing customer shopping behavior, spending trends, and feedback scores. This project covers data ingestion, preprocessing, and feature engineering in Python, cloud database storage in PostgreSQL (Neon Cloud), interactive reporting in Power BI, and executive presentation design using Gamma App.
📌 1. Project Overview
Understanding customer purchasing patterns is vital for optimizing marketing strategies and improving customer retention. This project processes 3,900 transaction records to analyze customer spending, discount engagement, and review ratings across demographics.
Key Technical Milestones:
Cleaned and imputed missing rating data using category medians in Python.  
IPYNB
Engineered age group categories and converted purchase frequencies into quantitative day counts.  
IPYNB
Eliminated redundant features and loaded structured tables into a cloud PostgreSQL instance.  
IPYNB
Designed interactive KPI dashboards and executive presentation decks.  
IPYNB
📁 2. Dataset Overview
Source Dataset: customer_shopping_behavior.csv
  
IPYNB
Records: 3,900 rows | 18 features  
IPYNB
Target Table: public.customer (PostgreSQL)  
IPYNB
Key Schema Features
Feature	Type	Description
customer_id	INTEGER	
Unique primary identifier for each customer.  
IPYNB

age / age_group	INTEGER / CATEGORY	
Customer age and quartile bin (Young Adult, Adult, Middle Aged, Senior).  
IPYNB

category / item_purchased	TEXT	
High-level category (Clothing, Footwear, Accessories, etc.) and item name.  
IPYNB

purchase_amount	INTEGER	
Total transaction value in USD ($).  
IPYNB

review_rating	FLOAT	
Product satisfaction score (1.0 to 5.0 scale).  
IPYNB

subscription_status	TEXT	
Membership status (Yes / No).  
IPYNB

frequency_of_purchases	TEXT / INTEGER	
Purchase frequency string and mapped numerical days (purchase_frequency_days).  
IPYNB

🛠️ 3. Tech Stack & Tools
Data Processing & Preprocessing: Python (pandas, numpy, sqlalchemy, psycopg2)  
IPYNB
Cloud Database: PostgreSQL on Neon Cloud DB
  
IPYNB
Visualizations & BI: Power BI Service (Web)  
IPYNB
Executive Presentation: Gamma App
Version Control: Git & GitHub
🚀 4. Step-by-Step Execution
Step 1: Data Ingestion & Initial Cleaning
Missing Value Imputation: Filled 37 null values in review_rating using the median score calculated per product category.  
IPYNB
Column Standardization: Converted headers to lowercase, replaced spaces with underscores, and standardized names (e.g., purchase_amount_(usd) → purchase_amount).  
IPYNB
Step 2: Feature Engineering & Optimization
Age Segmentation: Created age_group via 4-quartile binning (Young Adult, Adult, Middle Aged, Senior).  
IPYNB
Numerical Frequency Mapping: Converted qualitative strings (Weekly, Fortnightly, Annually, etc.) into continuous integer days (purchase_frequency_days).  
IPYNB
Deduplication: Evaluated discount_applied vs. promo_code_used (found 100% correlation) and dropped the duplicate promo_code_used column.  
IPYNB
Step 3: Relational Database Ingestion
Connected local Jupyter Notebook environment to Neon Cloud PostgreSQL via SQLAlchemy.  
IPYNB
Streamed the cleaned dataset directly into the cloud relational store.  
IPYNB
Step 4: Analytical SQL Queries
Executed SQL queries on Neon PostgreSQL to evaluate key metrics:
SQL
-- Category Performance & Spend Breakdown
SELECT 
    category,
    COUNT(customer_id) AS customer_count,
    ROUND(AVG(purchase_amount)::numeric, 2) AS avg_purchase_usd,
    ROUND(AVG(review_rating)::numeric, 2) AS avg_rating
FROM public.customer
GROUP BY category
ORDER BY avg_purchase_usd DESC;

-- Subscription Impact on Spending
SELECT 
    subscription_status,
    COUNT(customer_id) AS total_customers,
    SUM(purchase_amount) AS total_revenue_usd
FROM public.customer
GROUP BY subscription_status;
Step 5: Power BI Dashboard & Gamma Deck
Connected Power BI Service directly to the Neon PostgreSQL database.  
IPYNB
Created interactive KPI visuals for Average Spend ($59.76), Average Review Rating (3.75), and Customer Count (3.9K).  
IPYNB
Exported findings to Gamma App to generate an executive-ready presentation deck.
📊 5. Power BI Dashboard Highlights
KPI Header Cards: Displays real-time aggregate statistics (Total Revenue, Avg Purchase, Rating).  
IPYNB
Demographic Breakdown: Interactive filters by gender, age_group, and location.  
IPYNB
Category & Behavioral Analysis: Visual comparison of category volumes against subscription status and discount usage.  
IPYNB
📈 6. Results & Insights
Average Spending: The baseline average spending per transaction across all customer segments is $59.76.  
IPYNB
Satisfaction Rating: Customer review ratings averaged 3.75 out of 5.0 across all categories.  
IPYNB
Demographic Target: Middle-aged customers represented a substantial portion of overall transaction volume.  
IPYNB
⚙️ 7. How to Run This Project
Prerequisites
Python 3.10+ installed
Active Neon Cloud PostgreSQL account (or local PostgreSQL instance)  
IPYNB
Power BI Service / Desktop  
I
