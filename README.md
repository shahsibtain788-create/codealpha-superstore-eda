# Superstore Sales — Exploratory Data Analysis

## 📌 Project Overview

This project presents an Exploratory Data Analysis (EDA) of Superstore sales data using Python.

The analysis focuses on understanding sales performance, identifying trends, comparing product and customer segments, analyzing regional performance, and exploring shipping behavior to generate meaningful business insights.

---

## 🎯 Objectives

The main objectives of this project are to:

- Understand the structure and quality of the Superstore dataset
- Prepare the data for analysis and visualization
- Analyze sales distribution and identify potential outliers
- Examine sales trends across years and months
- Compare sales performance across categories and sub-categories
- Analyze regional and customer-segment performance
- Identify top-performing products
- Analyze shipping modes and shipping duration
- Explore the relationship between sales and shipping duration
- Generate actionable business insights from the data

---

## 📊 Dataset

The dataset contains **9,800 records** and includes information about:

- Orders
- Customers
- Products
- Categories and sub-categories
- Regions
- Customer segments
- Sales
- Shipping modes
- Order and shipping dates
- Shipping duration

The dataset was prepared before the EDA phase to ensure reliable analysis.

---

## 🧹 Data Cleaning & Preparation

The following data preparation steps were performed:

- Checked dataset structure using `head()`, `shape`, `columns`, and `info()`
- Checked missing values
- Checked duplicate records
- Converted `Order Date` to datetime format
- Converted `Ship Date` to datetime format
- Handled missing Postal Code values
- Converted Postal Code to string format
- Calculated `Shipping Days`
- Checked for invalid negative shipping durations
- Investigated Sales outliers using the IQR method
- Verified whether identified outliers were genuine transactions before retaining them

After preparation, the dataset was verified to contain **9,800 rows and 19 columns**, with no missing values or duplicate rows.

---

## 🔎 Exploratory Data Analysis

### 1. Sales Distribution

The sales distribution is strongly right-skewed, with most orders having relatively low sales values and a smaller number of high-value transactions.

### 2. Monthly Sales Performance

Monthly sales fluctuate throughout the year, with stronger performance toward the end of the year. November and December are among the strongest months, while February records relatively low sales.

### 3. Category Performance

Technology generates the highest total sales among the three major categories, followed by Furniture and Office Supplies.

### 4. Sub-Category Performance

Phones and Chairs are among the strongest-performing sub-categories, while Fasteners, Labels, and Envelopes generate the lowest sales.

### 5. Regional Performance

The West region generates the highest total sales, while the South region records the lowest overall sales.

### 6. Customer Segment Performance

Consumer customers contribute the highest total sales, followed by Corporate and Home Office.

### 7. Top Products

The Canon imageCLASS 2200 Advanced Copier is the highest-selling product by total sales, generating substantially higher sales than the other leading products.

### 8. Shipping Mode Analysis

Standard Class generates the largest share of sales by a substantial margin, while Same Day contributes the least.

### 9. Region and Category Analysis

Technology sales in the East represent one of the strongest region-category combinations, while South Furniture records one of the lowest combinations.

### 10. Shipping Duration

Most orders are shipped within approximately 4–5 days, indicating a relatively consistent shipping process.

### 11. Sales vs Shipping Duration

Average sales fluctuate across different shipping durations without a clear increasing or decreasing pattern, suggesting no obvious direct relationship between shipping duration and order value.

---

## 💡 Key Business Insights

1. **Technology Performance**  
   Technology is the leading major category by total sales.

2. **Regional Opportunity**  
   The West and East regions are the strongest sales contributors, while the South region has comparatively lower total sales.

3. **Customer Segments**  
   Consumer customers contribute the highest overall sales, making this segment particularly important for revenue generation.

4. **Product Performance**  
   The Canon imageCLASS 2200 Advanced Copier is a major high-value product and significantly outperforms other leading products.

5. **Seasonal Sales Pattern**  
   Sales become stronger toward the end of the year, with November and December showing particularly strong performance.

6. **Sub-Category Performance**  
   Phones and Chairs are strong contributors, while Fasteners, Labels, and Envelopes have relatively low sales.

7. **Shipping Behavior**  
   Most orders are delivered within a relatively consistent 4–5 day period.

8. **Shipping vs Sales**  
   Shipping duration does not show a clear direct relationship with average sales.

---

## 🛠️ Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 📂 Project Structure

```text
codealpha-superstore-eda/
│
├── Superstore_EDA.ipynb
├── Superstore_Cleaned.csv
└── README.md
