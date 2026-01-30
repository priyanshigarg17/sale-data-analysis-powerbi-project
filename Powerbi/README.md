## 📂 Dataset Description

This project uses a *star schema–based data model* consisting of one fact table and multiple dimension tables.  
The structure is designed to support efficient analysis and DAX-based calculations in Power BI.

---

## 🗂 Tables

### 🔹 Fact Table
- *sales.csv*  
  Contains transactional sales data at order level.

### 🔹 Dimension Tables
- *product.csv*  
  Contains product-related attributes such as category and subcategory.
- *customer.json*  
  Contains customer-related details including region information.

---

## 🔐 Constraints

### Primary Keys
- *ProductID* → Product table  
- *CustomerID* → Customer table  
- *OrderID* → Sales table  

These keys uniquely identify each record in their respective tables.

---

## 🔗 Relationships

The data model follows a *one-to-many relationship* pattern:

### Foreign Keys
- *CustomerID* (Sales) → Customer[CustomerID]
- *ProductID* (Sales) → Product[ProductID]

📌 This relationship enables accurate filtering and aggregation across tables in Power BI.

---

## 📊 Column Classification

### 🔢 Numerical Columns
- Quantity  
- Sales  
- Discount  
- Profit  

Used for calculations, KPIs, and aggregations.

---

### 🏷 Categorical Columns
- Category  
- Subcategory  
- Region  

Used for filtering, grouping, and segmentation analysis.

---

### 📅 Date Column
- *OrderDate*  

Used for time intelligence calculations such as YTD, YoY, and month-wise analysis.

---

## 🧹 Columns Removed During Data Cleaning

To improve performance and reduce model size, the following columns were removed:
- Duplicate identifier columns
- Unused text fields
- Metadata columns not required for analysis
- Columns with constant or null values

📌 Removing unnecessary columns helps optimize memory usage and improves report performance.

## 🧠 Data Modeling Best Practices Followed
- Star schema design
- Proper primary and foreign key relationships
- Use of measures instead of calculated columns
- Clean and optimized data model
- Separate date table for time intelligence

---

## 🎯 Purpose of This Data Model
- Enable dynamic and accurate DAX calculations
- Support business-oriented sales insights
- Ensure scalability and performance
- Follow industry-standard BI modeling practices