
# Customer Shopping Behavior Analysis

An end-to-end exploratory data analysis (EDA) project examining customer demographics, purchase frequency, spending patterns, and discount sensitivity to uncover actionable retail insights.

## Project Overview

Understanding how customers interact with pricing, promotions, and product categories is essential for driving retention and revenue. This project analyzes customer transaction records using Python to identify key purchasing segments, evaluate the impact of discounts and subscriptions, and highlight high-performing product lines.

## Dataset Summary

- **File:** `customer_shopping_behavior.csv`
- **Scope:** Customer demographic attributes, transaction amounts, product categories, purchase frequency, subscription status, and promotional discount usage.
- **Key Features Analyzed:**
  - **Demographics:** Age, Gender, Location
  - **Purchase Behavior:** Item Purchased, Category, Purchase Amount (USD), Season, Frequency of Purchases
  - **Engagement & Promotions:** Subscription Status, Discount Applied, Promo Code Used, Review Rating, Previous Purchases

## Tools & Technologies

- **Language:** Python 3
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn
- **Environment:** Jupyter Notebook (`Customer_Shopping_Behavior_Analysis.ipynb`)

## Key Analytical Areas

1. **Data Cleaning & Preprocessing:** Handled missing values, standardized data types, and checked for duplicate or anomalous records.
2. **Demographic Segmentation:** Analyzed spending patterns and order frequency across age groups and genders.
3. **Product & Category Performance:** Identified top revenue-generating categories and seasonal shopping trends.
4. **Discount & Subscription Impact:** Evaluated how promo codes and active subscriptions influence average order value and repeat purchases.
5. **Customer Satisfaction:** Explored correlations between review ratings, shipping preferences, and repeat buying behavior.

## Repository Structure

```text
Customer-Shopping-Behavior-Analysis/
│
├── Customer_Shopping_Behavior_Analysis.ipynb   # Main Jupyter Notebook with code, visualizations, and insights
├── customer_shopping_behavior.csv              # Raw dataset used for analysis
└── README.md                                   # Project documentation
