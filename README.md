# 🛒 Zepto E-commerce SQL Data Analysis Project

In this project, I analyzed a Zepto e-commerce inventory dataset using SQL. I explored the raw data, cleaned it and wrote queries to get insights on pricing, stock and revenue.

## 🧰 Tools Used

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![DBeaver](https://img.shields.io/badge/DBeaver-382923?style=for-the-badge&logo=dbeaver&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-F29111?style=for-the-badge)
![CSV](https://img.shields.io/badge/CSV-217346?style=for-the-badge)
![GitHub](https://img.shields.io/badge/GitHub-8250DF?style=for-the-badge&logo=github&logoColor=white)

## 📁 Dataset

Source: [Zepto Inventory Dataset on Kaggle](https://www.kaggle.com/datasets/palvinder2006/zepto-inventory-dataset/data?select=zepto_v2.csv)

Each row is a unique SKU. The same product can appear more than once with different sizes, discounts or categories.

| Column | Description |
|---|---|
| `sku_id` | Unique ID for each product entry |
| `name` | Product name |
| `category` | Product category |
| `mrp` | Maximum Retail Price (₹) |
| `discountPercent` | Discount on MRP |
| `discountedSellingPrice` | Price after discount (₹) |
| `availableQuantity` | Units in stock |
| `weightInGms` | Weight in grams |
| `outOfStock` | Stock status |
| `quantity` | Units per package (grams for loose produce) |

## 🔧 Project Workflow

### 1. Database and Table Creation
I created a MySQL table with suitable data types for each column.

### 2. CSV Import and Export
I imported the dataset CSV into the table using DBeaver, and exported data to CSV using DBeaver.

### 3. 🔍 Data Exploration
- Counted the total records and viewed sample data
- Checked for null values
- Identified the product categories
- Compared in-stock and out-of-stock products
- Found products listed under multiple SKUs

### 4. 🧹 Data Cleaning
- Removed rows where MRP or selling price was zero
- Converted prices from paise to rupees

### 5. 📊 Business Insights
- Top 10 best-value products by discount percentage
- High-MRP products that are out of stock
- Estimated revenue for each category
- Products with MRP above ₹500 and minimal discount
- Top 5 categories by average discount
- Price per gram to find value-for-money products
- Products grouped into Low, Medium and Bulk weight categories
- Total inventory weight per category
