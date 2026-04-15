# 📊 Olist E-Commerce Analysis

## 🧠 Project Overview

This project analyzes the Brazilian e-commerce dataset from Olist with the objective of identifying key factors affecting customer satisfaction, operational performance, and revenue generation.

The main focus of the analysis is to understand how delivery delays impact customer reviews and how this relationship influences business performance.

---

## 🎯 Business Problem

The company is experiencing a significant number of negative customer reviews and wants to understand:

* What factors drive customer dissatisfaction
* Whether delivery delays impact review scores
* How customer behavior affects revenue
* What actions can improve retention and satisfaction

---

## 💡 Main Hypothesis

> Orders with delivery delays greater than a certain threshold significantly reduce customer satisfaction (review scores), which may impact overall business performance.

---

## 📂 Download Dashboard

You can download the Power BI file here:
👉 https://drive.google.com/file/d/1gQD3gCu757v1hKFw9pw2mGAwFACTrUBP/view?usp=drive_link

---

## 🛠️ Data Preparation

Data was processed using Power Query and modeled in Power BI.

### Key steps:

* Converted data types:

  * Price and Freight → Decimal
  * Payment Value → Decimal
  * Date fields → Date format

* Created new calculated fields:

  * **Delivery Days**
  * **Delay Days**
  * **Delivery Range (segmentation of delay)**

* Created supporting tables:

  * **Calendar Table**
  * **RFM Table (Recency, Frequency, Monetary)**

* Built relationships using primary and foreign keys across:

  * Orders
  * Order Items
  * Customers
  * Payments
  * Reviews

---

## 📊 Dashboard Structure

The dashboard is divided into 4 main sections:

### 1. 📈 General Overview

* Total GMV
* Total Orders
* Average Review Score
* Revenue trends over time
* Top cities by revenue

---

### 2. ⭐ Customer Reviews Analysis

* Percentage of negative reviews
* Reviews by delivery delay range
* Revenue vs Review Score by product category

---

### 3. 🚚 Delivery & Logistics

* Percentage of delayed orders
* Delay trends over time
* Relationship between delay and number of orders

---

### 4. 👥 Customer Segmentation (RFM)

* Customer segmentation (Champions, At Risk, Hibernating, etc.)
* Revenue by segment
* Frequency vs Monetary behavior

---

## 🔍 Key Findings

### 1. 🚨 Delivery Delays Strongly Impact Customer Satisfaction

* Orders with delays greater than **30 days** reach up to **75% negative reviews**
* Delays above **22 days** significantly increase dissatisfaction

👉 This confirms that delivery performance is a critical factor in customer experience.

---

### 2. 📉 Negative Reviews Are Associated with Lower Revenue Products

* Products with review scores below **~3.7** tend to generate lower revenue
* High-performing products generally maintain review scores above **4.0**

👉 Suggests that customer satisfaction is linked to product performance.

---

### 3. 🌍 Operational Issues Affect Demand by Location

* Cities with delay rates above **20%** show significantly fewer orders
* Indicates potential logistical inefficiencies affecting demand

---

### 4. 👥 Customer Base Has High Growth Potential

* **38.75%** of customers are new
* **22.13%** are inactive (hibernating)

👉 This represents a strong opportunity for retention strategies.

---

## 🚨 Business Problems Identified

1. High percentage of negative reviews (**22.93%**)
2. Significant delivery delays impacting customer satisfaction
3. Underperforming customer segments (hibernating users)
4. Operational inefficiencies in certain locations

---

## 🚀 Opportunities

* Improve logistics to reduce delays and increase satisfaction
* Convert new customers into loyal customers
* Reactivate inactive (hibernating) customers
* Optimize product offerings based on customer feedback

---

## ✅ Recommendations

### 1. 📦 Optimize Delivery Performance

* Prioritize reducing deliveries exceeding **22 days**
* Identify and monitor sellers with high delay rates

---

### 2. ⭐ Improve Customer Experience

* Focus on products with low review scores
* Investigate root causes (quality, delivery, expectations)

---

### 3. 👥 Customer Retention Strategy

* Launch campaigns targeting **hibernating customers**
* Create loyalty programs for new customers

---

### 4. 📍 Location-Based Optimization

* Analyze high-delay regions and improve logistics
* Adjust distribution strategy based on demand patterns

---

## 🧰 Tools Used

* Power BI
* Power Query
* DAX

---

## 📌 Conclusion

This analysis demonstrates that delivery performance is a key driver of customer satisfaction and has a measurable impact on business outcomes.

By improving logistics and focusing on customer retention, the company can significantly enhance both customer experience and revenue.

---

## 📸 Dashboard Preview
<img width="1454" height="820" alt="image" src="https://github.com/user-attachments/assets/095f051e-69f5-47b1-862b-f6a26536f990" />
<img width="1459" height="816" alt="image" src="https://github.com/user-attachments/assets/51661641-e62e-4037-8c76-57d27f4da0b1" />
<img width="1456" height="819" alt="image" src="https://github.com/user-attachments/assets/f36fa72a-2d90-478f-8e44-dd4a6a4e2473" />
<img width="1459" height="821" alt="image" src="https://github.com/user-attachments/assets/959a60e9-64e5-4d7c-b857-bf95b11f2b10" />

---

## 👨‍💻 Author

Sebastián Vargas Quesada
