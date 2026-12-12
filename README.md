# Supermarket-Sales-Analysis-EDA-Project
## 📌 Project Overview
This project performs an end-to-end **Exploratory Data Analysis (EDA)** on a
supermarket sales dataset covering **4 years (Jan 2015 – Dec 2018)**. The goal is
to clean the raw data, explore sales patterns, and uncover business insights
that can support better decision-making on products, regions, customers and
shipping.

## 🎯 Objectives
- Load and clean the raw data (missing values, duplicates, data types)
- Create new features such as Order Year, Order Month and Shipping Days
- Analyse sales by category, sub-category, region, state and customer segment
- Identify sales trends over time (yearly and monthly)
- Understand shipping performance across ship modes
- Summarise key insights in a business-friendly way

## 📂 Dataset Description
| Detail | Value |
|---|---|
| Rows | 4,822 |
| Columns | 21 |
| Period | Jan 2015 – Dec 2018 |
| Country | United States |
| Unique Customers | 753 |
| Unique Orders | 2,387 |

**Key columns:** Order ID, Order Date, Ship Date, Ship Mode, Customer ID,
Segment, City, State, Region, Category, Sub-Category, Product Name, Sales.

**Engineered columns:** `Order Year`, `Order Month`, `Shipping Days`

## 🧹 Data Cleaning Steps
1. Loaded the raw CSV using pandas
2. Checked and handled missing values
3. Removed duplicate records
4. Converted Order Date and Ship Date to datetime
5. Created Order Year, Order Month and Shipping Days columns
6. Saved the final file as `cleaned_supermarket.csv`

## 🔍 Analysis Performed
- **Univariate analysis:** distribution of Sales, Category, Segment, Ship Mode
- **Bivariate analysis:** Sales vs Region, Category, Segment, Year
- **Multivariate analysis:** Category × Region, Segment × Category, Year × Category
- **Time-series analysis:** yearly and monthly sales trends

## 💡 Key Insights
- **Total sales:** about $1.1M over 4 years
- **Top category:** Technology (~$421K), slightly ahead of Furniture and Office Supplies
- **Top regions:** West (~$346K) and East (~$317K); South is the lowest
- **Top segment:** Consumer contributes about 51% of total sales
- **Top sub-categories:** Phones, Chairs and Machines
- **Top states:** California, New York and Texas
- **Yearly trend:** sales dipped in 2016 and grew strongly in 2018 (~$353K, the highest)
- **Seasonality:** November, September and December are the best months
- **Shipping:** Standard Class takes about 5 days on average, First Class about 2 days

## 🛠️ Tools & Libraries
- Python (Pandas, NumPy)
- Matplotlib, Seaborn
- Google Colab Notebook

