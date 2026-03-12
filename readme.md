# 🏦 Bank Customer Churn Analysis – Power BI Dashboard**

---

## 📌 Brief One-Line Summary  
Analyzed 10K+ customer records from a single Excel source using Power Query and Power BI to uncover churn drivers, segment customers, and deliver actionable retention insights.

---

## 📖 Overview  
This project evaluated customer churn behavior in a retail banking dataset to identify high-risk groups and improve retention strategies. A complete analytics workflow was built using Excel for raw data storage, Power Query for cleaning and transformation, and Power BI for interactive dashboards and KPI visualization.

---

## ❗ Business Problem  
Banks face challenges in retaining customers due to competition, low engagement, and dissatisfaction. This project aimed to:  
- Identify demographic and behavioral factors driving churn.  
- Segment customers by age, geography, and product usage.  
- Track churn KPIs such as churn %, retention %, and active customer ratio.  
- Provide actionable insights to reduce attrition and improve satisfaction.  
- Automate reporting for leadership visibility.  

---

## 📂 Dataset  
Source: **Single Excel file – `churn_modelling.xlsx`**  containing customer, account, service usage and target information.

---

## 🛠️ Tools & Technologies  
- **Excel** → Raw data source.  
- **Power Query** → Data cleaning, transformation, feature grouping.  
- **Power BI** → Interactive dashboards, DAX measures, KPI visualization.  

---

## 🧹 Data Cleaning & Preparation  
- Replaced nulls and standardized categorical values (e.g., “0 → Retained”, “1 → Churned”).  
- Applied Power Query transformations for age ranges, credit score bands, balance ranges, and tenure groups.  
- Ensured consistent data types and validated data quality (>95% valid values).  

---

## ❓ Research Questions & Key Findings  
- Which age group has the highest churn? → 41–50 years (~34%).  
- Does geography impact churn? → Yes, Spain shows higher churn.  
- How does activity status affect churn? → Inactive customers are more likely to churn.  
- Does credit card ownership improve retention? → Yes, ownership correlates with higher retention.  
- How does product count affect churn? → Single-product customers are at higher risk.  

---

## 📊 Dashboard  
Power BI Dashboard shows:  
- Overall KPIs (Churn %, Retention %, Active Ratio).  
- Age Distribution with churn overlay.  
- Geography-wise churn comparison.  
- Gender-based churn split.  
- Product count vs churn.  
- Credit Score vs churn.  
- Active vs inactive customer churn.  

![Bank Customer Churn Dashboard](images/Bank_Customer_Overview.png)

---

## ▶️ How to Run This Project  
1. Load the Excel file `churn_modelling.xlsx` into Power BI.  
2. Apply Power Query transformations for cleaning and feature engineering.  
3. Create DAX measures for churn %, retention %, and other KPIs.  
4. Build interactive visuals in Power BI.  
5. Open Power BI dashboard file:  
   - `dashboard/bank_churn_dashboard.pbix`  
6. Use slicers (Age, Geography, Products) for drill-down analysis.  

---

## 📈 Results & Conclusion  
- Identified **41–50 age group** as the most churn-prone.  
- Highlighted **inactive customers** and **single-product holders** as high-risk segments.  
- Showed **credit card ownership** as a retention driver.  
- Delivered actionable insights that helped leadership design targeted campaigns, improve engagement, and reduce churn risk.  

