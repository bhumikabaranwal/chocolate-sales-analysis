# 🍫 Chocolate Sales Analysis Dashboard using Power BI

## 📌 Overview

The **Chocolate Sales Analysis Dashboard** is an end-to-end Business Intelligence project developed in **Microsoft Power BI** to analyze the sales performance of a chocolate company. The dashboard transforms raw sales data into meaningful business insights through data cleaning, transformation, modeling, and interactive visualizations.

This project demonstrates the complete Power BI workflow, including **Power Query transformations**, **star schema data modeling**, **DAX calculations**, and **interactive dashboard design**. It enables stakeholders to monitor key performance indicators (KPIs), identify sales trends, evaluate profitability, and make data-driven business decisions.

---

## 🚀 Features

* Imported and cleaned raw sales data
* Removed duplicate and inconsistent records
* Handled missing values and standardized data formats
* Created unique Product, Customer, and Transaction IDs
* Built a Star Schema data model
* Developed a custom Date Dimension table
* Created DAX measures for business metrics
* Designed an interactive Power BI dashboard
* Implemented Shipment Analysis using Binning
* Configured report Tooltips for enhanced user interaction
* Applied Power BI UI/UX best practices

---

## 📊 Dashboard KPIs

The dashboard provides the following key performance indicators:

* 💰 Total Sales
* 📦 Total Units Sold
* 📈 Total Profit
* 🛒 Average Order Value
* 🚚 Total Shipments
* 📉 Profit Margin
* 📅 Sales Trend Over Time

---

## 📈 Dashboard Visualizations

The report includes the following visualizations:

* KPI Cards
* Monthly Sales Trend
* Sales by Product
* Sales by Geography (Map)
* Customer/Region Analysis
* Shipment Distribution using Bins
* Interactive Slicers
* Dynamic Tooltips
* Time-based Analysis using Date Dimension

---

## 🧹 Data Preparation

### Data Cleaning

The dataset was cleaned using **Power Query** by performing the following operations:

* Removed duplicate records
* Standardized date, numeric, and currency formats
* Handled missing values
* Corrected inconsistent product and customer names
* Removed unnecessary columns
* Ensured data consistency

---

## 🔄 Data Transformation

Several transformations were performed to improve data quality and analysis.

### Created Unique IDs

* Product ID
* Customer ID
* Transaction ID

### Calculated Fields

* Total Sales
* Profit
* Profit Margin
* Average Order Value

### Power Query Operations

* Splitting columns
* Creating custom columns
* Changing data types
* Data formatting
* Column renaming

---

## 🗂️ Data Model

The project follows a **Star Schema** for better performance and easier reporting.

### Fact Table

**Sales Fact**

Contains transactional sales information including:

* Product ID
* Customer ID
* Date ID
* Quantity
* Sales
* Profit

### Dimension Tables

* Date Dimension
* Product Dimension
* Customer Dimension
* Store Dimension

---

## 📅 Date Dimension

A custom Date Table was created with:

* Date
* Year
* Quarter
* Month
* Week
* Day
* Season
* Holiday Flag (Optional)

This supports efficient time intelligence and trend analysis.

---

## 🧮 DAX Measures

Some of the DAX measures created include:

```DAX
Total Sales =
SUMX(
    Sales,
    Sales[Quantity] * Sales[Price]
)

Total Profit =
SUM(Sales[Profit])

Average Order Value =
DIVIDE(
    [Total Sales],
    DISTINCTCOUNT(Sales[Transaction ID])
)

Profit Margin =
DIVIDE(
    [Total Profit],
    [Total Sales]
)
```

---

## 🛠️ Technologies Used

* Microsoft Power BI
* Power Query
* DAX (Data Analysis Expressions)
* Microsoft Excel / CSV Dataset

---

## 📷 Dashboard Preview

### Main Dashboard

> *(Add a screenshot here)*

---

### Data Model

> *(Add a screenshot here)*

---

### Shipment Analysis

> *(Add a screenshot here)*

---

### Sales Trend

> *(Add a screenshot here)*

---

## 📈 Business Insights

The dashboard helps answer important business questions such as:

* Which products generate the highest revenue?
* Which regions contribute the most sales?
* How are sales changing over time?
* What is the distribution of shipments?
* Which customer segments are the most profitable?
* What is the overall profit margin?

---

## 📚 Learning Outcomes

Through this project, I gained practical experience in:

* Data Cleaning using Power Query
* Data Transformation
* Data Modeling
* Star Schema Design
* Creating Date Dimension Tables
* Writing DAX Measures
* Interactive Dashboard Design
* Business Intelligence Reporting
* Power BI Performance Optimization

---

## 📁 Project Structure

```
Chocolate-Sales-Analysis-PowerBI/
│
├── Chocolate Sales Dashboard.pbix
├── Dataset/
│   └── Chocolate Sales Dataset.xlsx
├── Screenshots/
│   ├── Dashboard.png
│   ├── Data_Model.png
│   ├── Shipment_Analysis.png
│   └── Sales_Trend.png
├── Documentation/
│   └── Project_Report.pdf
└── README.md
```

---

## 🎯 Future Improvements

* Add Row-Level Security (RLS)
* Publish dashboard to Power BI Service
* Enable scheduled data refresh
* Integrate real-time sales data
* Add advanced forecasting and predictive analytics

---

## 👩‍💻 Author

**Bhumika Baranwal**

* B.Tech CSE, National Institute of Technology Delhi
* Passionate about Data Analytics, Business Intelligence, and Software Development
