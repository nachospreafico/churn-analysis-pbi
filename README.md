# 📊 Customer Churn Analysis Dashboard

![Dashboard Preview](./images/dashboard_preview.jpg)

## 🧭 Project Overview

This Power BI project explores **customer churn behavior** using a telecom dataset.  
The goal is to identify key factors influencing churn, highlight high-risk customer segments, and provide actionable insights to support retention strategies.

The dashboard delivers a complete **data-to-insight view** — from descriptive KPIs to segment-level analysis across demographics, geography, and customer behavior.

---

## 🎯 Objectives

- Analyze customer churn patterns by demographics, contract type, payment method, and tenure.
- Identify high-churn regions and customer segments.
- Build an interactive, business-ready dashboard with clear KPIs and storytelling visuals.
- Demonstrate Power BI skills in data modeling, DAX measures, and design consistency.

---

## 🧩 Dataset

**Rows:** 7,043  
**Columns:** 21

**Key Features**

- **Demographics:** Gender, SeniorCitizen, Partner, Dependents
- **Account Info:** Tenure, Contract Type, Payment Method
- **Services:** Internet Type, Tech Support, Streaming, etc.
- **Financial:** Monthly Charges, Total Charges

---

## ⚙️ Data Model

The Power BI data model includes:

- **Fact Table:** Customer activity and churn status
- **Dimension Tables:** Customer details, city details, tenure band mapping and age band mapping.
- Relationships follow a **star schema** for optimized query performance.

---

## 📈 Dashboard Features

- **KPIs:** Total Customers, New Joiners, Total Churn, and Churn Rate (%)
- **Breakdowns:**
  - Churn by Gender
  - Churn by Age Group
  - Churn by Tenure
  - Churn by Internet Type, Contract, and Payment Method
  - Highest Churn Rate by State
- **Interactivity:** Slicers for _Monthly Charge Band_ and _Marital Status_

---

## 🔍 Key Insights

1. Overall churn rate is **27%**, signaling a need for improved customer retention.
2. **Month-to-Month contracts** have the highest churn (**~47%**).
3. Customers **aged 50+** show **~31% churn**, suggesting disengagement in senior segments.
4. **North Carolina, Wisconsin, and Texas** are the **top churn-risk states** (>34%).
5. **Credit Card payments** correlate with the **lowest churn (≈15%)** among payment methods.

---

## 🎨 Design & Color Palette

Based on a **blue-violet primary palette** with warm coral accents:

| Color       | Usage                     | HEX       |
| ----------- | ------------------------- | --------- |
| Primary     | Main visuals & highlights | `#4A44F2` |
| Secondary   | Supporting visuals        | `#9B9FF2` |
| Neutral     | Background                | `#F2F2F2` |
| Accent      | Highlights                | `#F25C54` |
| KPI Good    | Green                     | `#4CAF50` |
| KPI Warning | Yellow                    | `#FFCA28` |
| KPI Bad     | Red                       | `#E53935` |

---

## 🧠 Tools & Technologies

- **Power BI Desktop** – data modeling, DAX, dashboard design
- **Excel** – data preprocessing

---

## 🪄 Skills Demonstrated

- Data cleaning and transformation
- Power Query Editor and DAX measures
- Data modeling with star schema
- Visual storytelling and layout consistency
- KPI and conditional formatting logic
- Insight communication for business context

---

## 🚀 How to Use

1. Download the `.pbix` file from this repository.
2. Open it in **Power BI Desktop** (May 2023 or newer).
3. Explore filters and visuals interactively.

---

## 🧑‍💻 Author

**Ignacio Spreafico**  
Data & Business Analyst | Driving Decisions with Python, SQL & Power BI | Statistics & Machine Learning
📍 Barcelona, Spain  
🔗 [LinkedIn](https://www.linkedin.com/in/ignacio-spreafico/)
🔗 [GitHub](https://www.github.com/nachospreafico)

---

## 🏷️ License

This project is open-source and available under the [MIT License](LICENSE).
