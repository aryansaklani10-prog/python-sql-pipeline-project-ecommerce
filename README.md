# 🛒 E-Commerce SQL & Python Data Analysis

A comprehensive data analysis project exploring an e-commerce dataset using **MySQL**, **Python (SQLAlchemy & Pandas)**, and **Jupyter Notebooks**.
This project answers key business questions around sales trends, payment behavior, product performance, and customer orders.

---

## 📌 Project Overview

The objective of this project is to perform end-to-end relational database analysis to uncover key business insights for an e-commerce platform. 
Key areas of focus include:

* **Sales Performance:** Calculating total revenue across product categories.
* **Order Trends:** Analyzing monthly order distributions across multi-year timeframes.
* **Payment Insights:** Evaluating installment payment choices and customer purchasing patterns.
* **Product Analytics:** Identifying top-performing categories and high-value orders.

---

## 🛠️ Tech Stack & Tools

* **Database Engine:** MySQL
* **Language:** Python 3.x
* **Libraries:** `pandas`, `sqlalchemy`, `pymysql`
* **Environment:** Jupyter Notebook
* **Documentation & Presentation:** GitHub

---
# 🗄️ Dataset & Database Schema

The database consists of **7 interconnected tables** containing over **1.3 million total records**:

| Table Name | Row Count | Primary Details |
| :--- | :--- | :--- |
| **`geolocation`** | 1,000,163 | Zip codes, latitude/longitude, and location data |
| **`order_items`** | 112,650 | Product items per order, pricing, and freight costs |
| **`payments`** | 103,886 | Payment modes, installment counts, and values |
| **`customers`** | 99,441 | Customer profiles, city, and state locations |
| **`orders`** | 99,441 | Order lifecycle timestamps and statuses |
| **`products`** | 32,951 | Product catalog categories and dimensions |
| **`sellers`** | 3,095 | Seller locations and seller IDs |

## 📁 Repository Structure

```text
├── ECommerce_Analysis.ipynb    # Main Jupyter Notebook containing code & execution outputs
├── README.md                   # Project documentation and summary
