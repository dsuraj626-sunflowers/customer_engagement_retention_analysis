# customer_engagement_retention_analysis

Customer Engagement & Product Utilization Analytics for Retention Strategy

## 📌 Project Overview
Banks increasingly recognize that customer behavior, engagement, and relationship depth—rather than demographics alone—determine long-term retention. Financially strong customers (high balance or salary) often churn silently due to low platform activity or limited product adoption. 

This project analyzes banking customer data using **SQL** to evaluate behavioral churn drivers, measure product utilization impact, and identify disengaged high-value accounts to design targeted retention strategies.

---

## 🎯 Objectives
- **Engagement vs. Churn:** Evaluate the relationship between customer activity (`IsActiveMember`) and account attrition (`Exited`).
- **Product Depth Impact:** Measure how multi-product adoption (`NumOfProducts`) influences customer stickiness and loyalty.
- **At-Risk Premium Identification:** Detect high-balance customers exhibiting low engagement to prevent silent churn.
- **Retention Framework:** Establish composite engagement profiles to guide cross-selling and loyalty programs.

---

## 🗂️ Dataset Schema
The dataset contains customer demographic, financial, and behavioral attributes:
- **Customer Identifiers & Demographics:** `CustomerId`, `Surname`, `Geography`, `Gender`, `Age`
- **Financial & Credit Metrics:** `CreditScore`, `Balance`, `EstimatedSalary`, `Tenure`
- **Engagement & Product Indicators:** `NumOfProducts`, `HasCrCard`, `IsActiveMember`
- **Target Variable:** `Exited` (`1` = Churned, `0` = Retained)

---

## 📊 Key Performance Indicators (KPIs) & Analytical Metrics

1. **Engagement Retention Ratio**
   - **Definition:** Comparative evaluation of customer churn rates and account retention between active members (`IsActiveMember = 1`) and inactive members (`IsActiveMember = 0`).
   - **Finding:** Active members show a churn rate of **[X]%**, compared to **[Y]%** among inactive members.

2. **Product Depth Index**
   - **Definition:** Segmentation of total customer volume and corresponding churn rates across product utilization tiers (`NumOfProducts` = 1, 2, 3, and 4).
   - **Finding:** Customers holding **2 products** demonstrate the lowest churn rate (**[X]%**), whereas single-product and 3+ product tiers show elevated attrition.

3. **High-Balance Disengagement Rate**
   - **Definition:** Identification and churn risk quantification of high-balance customers (`Balance > 100,000`) who exhibit low engagement (`IsActiveMember = 0`).
   - **Finding:** Out of **[Total Count]** inactive high-balance customers, **[Churned Count]** exited, representing a **[X]%** churn risk among premium accounts.

4. **Credit Card Stickiness Score**
   - **Definition:** Comparative attrition analysis between credit cardholders (`HasCrCard = 1`) and non-cardholders (`HasCrCard = 0`).
   - **Finding:** Cardholders recorded a **[X]%** churn rate versus **[Y]%** for non-cardholders.

5. **Relationship Strength Index (Engagement Profiles)**
   - **Definition:** Multi-dimensional segmentation combining behavioral activity (`IsActiveMember`) and product depth (`NumOfProducts`) to classify customers into actionable loyalty tiers (*Active Engaged*, *Active Low-Product*, *Inactive High-Balance*, and *Inactive Disengaged*).

---

## 🛠️ Tools & Methodology
- **SQL (MySQL / PostgreSQL):** Data validation, conditional segmentation (`CASE WHEN`), multi-dimensional aggregations (`GROUP BY`), and KPI computation.
- **Analytical Workflow:**
  1. **Data Validation:** Verified binary indicators (`HasCrCard`, `IsActiveMember`, `Exited`) and checked balance/salary distributions.
  2. **Behavioral Profiling:** Categorized accounts into engagement tiers based on activity status and product count.
  3. **Financial Cross-Analysis:** Evaluated high-balance accounts against engagement status to isolate silent churn risks.

---

## 💡 Strategic Recommendations
- **Activate High-Balance Dormant Accounts:** Launch dedicated relationship manager outreach and personalized digital nudges for inactive customers holding balances above 100,000.
- **Optimize 2-Product Bundling:** Incentivize single-product customers to adopt a second core banking product (e.g., savings + credit card/loan) where retention stability peaks.
- **Audit Multi-Product Friction (3+ Products):** Investigate service bottlenecks or fee structures causing elevated churn among customers holding 3 or 4 products.

---

## 📂 Repository Structure
```text
├── analysis_queries.sql        # SQL scripts for segmentation and KPI calculations
├── Research_Paper.pdf          # Detailed EDA, methodology, and findings
├── Executive_Summary.pdf       # Stakeholder summary and policy recommendations
└── README.md                   # Project documentation
