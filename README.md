# Retail Sales Analytics — Superstore Sales Analysis

An end-to-end exploratory data analysis (EDA) portfolio project examining retail sales, profitability, discount impact, and customer/regional performance using **Python**, **Pandas**, **NumPy**, and **Matplotlib**.

---

## Project Overview

The goal of this project is to transform raw retail transaction data (`Sample - Superstore.csv`) into actionable business insights by evaluating revenue drivers, margin leaks, seasonal sales trends, and product-level profitability.

### Business Questions Explored
- What are the overall sales, profit, quantity, and discount benchmarks across the 4-year period (2014–2017)?
- Which product categories, regions, states, customer segments, and shipping modes drive the highest revenue and profit margins?
- How do monthly sales and profit trend over time, and what are the month-over-month growth swings?
- At what discount levels does transaction profitability turn negative?
- Which individual products generate the highest profits and steepest losses?

---

## Dataset Summary

- **File:** `Sample - Superstore.csv`
- **Dimensions:** 9,994 records × 21 columns
- **Date Coverage:** January 3, 2014 – December 30, 2017
- **Data Quality:** 0 missing values, 0 duplicate rows
- **Scale:** 5,009 unique orders | 793 unique customers | 1,862 unique products | 531 cities | 49 U.S. states | 4 regions

---

## Tech Stack

- **Python 3**
- **Pandas** — data cleaning, datetime conversion, grouping, aggregation, and KPI calculation
- **NumPy** — numerical computations and array indexing
- **Matplotlib** — bar charts, horizontal bar charts, line charts, subplots, and pie charts
- **Jupyter Notebook**

---

## Repository Structure

```text
├── Retail_Sales_Analystics.ipynb        # Main cleaned & executed EDA notebook
├── Retail_Sales_Analystics_backup.ipynb # Backup of the original notebook
├── Sample - Superstore.csv              # Source retail sales dataset
└── README.md                            # Project documentation
```

---

## Notebook Structure

1. **Project Overview** — Objectives, dataset overview, tools, and expected outcomes
2. **Importing Libraries** — Pandas, NumPy, Matplotlib
3. **Dataset Loading** — Loading CSV data with `cp1252` encoding
4. **Data Exploration** — Shape, columns, sample rows, and data types
5. **Data Cleaning and Preparation** — Missing value checks, duplicate checks, and datetime conversion (`Order Date`, `Ship Date`)
6. **Exploratory Data Analysis (Sections 6.1–6.16)**
   - **6.1–6.4:** Business dimensions, statistical summary, frequency distributions, and unique entity counts
   - **6.5 & 6.15:** Regional sales, profit, profit margin, contribution share, and average order value
   - **6.6 & 6.14:** Product category sales, profit, profit margin, contribution share, and average order value
   - **6.7 & 6.16:** Customer segment sales, profit, charts, profit margin, and contribution share
   - **6.8:** Shipping mode sales and profitability analysis
   - **6.9:** State-wise sales analysis (Top 10 & Bottom 10 states)
   - **6.10–6.11:** Monthly sales/profit trends and Month-over-Month (MoM) growth analysis
   - **6.12:** Impact of discount tiers on average profit
   - **6.13:** Top 10 most profitable vs. Top 10 loss-making products
7. **Key Business Insights**
8. **Business Recommendations**
9. **Project Conclusion**

---

## Key Analytical Insights

- **Overall Performance:** Total revenue reached **\$2,297,200.86** with **\$286,397.02** in total profit across 37,873 units sold (average discount: 15.62%).
- **Category Profitability:** **Technology** led in sales (**\$836,154.03**, 36.4% share), profit (**\$145,454.95**), and profit margin (**17.40%**). **Furniture** trailed sharply in margin (**2.49%**, \$18,451.27 profit on \$741,999.80 sales).
- **Regional & State Leaders:** The **West** region generated the highest sales (**\$725,457.82**), profit (**\$108,418.45**), and profit margin (**14.94%**), while **Central** posted the lowest profit margin (**7.92%**). **California** (\$457,687.63) and **New York** (\$310,876.27) were the top-selling states.
- **Customer Segments:** **Consumer** contributed the largest revenue share (**50.6%**), while **Home Office** achieved the highest profit margin (**14.03%**, compared to Corporate at **13.03%** and Consumer at **11.55%**).
- **Discount Threshold:** Average profit peaked at a **10% discount** (**\$96.06**) and stayed positive through **20%**, but **every discount level from 30% to 80% produced negative average profit**, with **50% discounts** averaging **-\$310.70**.
- **Seasonality & Products:** Sales peaked in **November 2017** (**\$118,447.83**) and profit peaked in **December 2016** (**\$17,885.31**). The *Canon imageCLASS 2200 Advanced Copier* was the most profitable product (**\$25,199.93**), while the *Cubify CubeX 3D Printer Double Head Print* generated the largest loss (**-\$8,879.97**).

---

## Business Recommendations

1. **Focus on High-Margin Categories & Audit Furniture:** Sustain growth in Technology while reviewing Furniture pricing, shipping costs, and discounting to raise its 2.49% margin.
2. **Improve Central Region Margins:** Investigate discount practices and product mix in the Central region (7.92% margin vs. 14.94% in the West).
3. **Restrict Heavy Discounting:** Establish approval thresholds for discounts of **30% or higher**, where average transaction profit turns negative.
4. **Target High-Margin Segments:** Retain the high-volume Consumer base while expanding high-margin Home Office offerings.
5. **Review Loss-Making SKUs:** Reprice, reduce discounting on, or phase out the bottom 10 loss-making products.
6. **Align Inventory with Seasonal Demand:** Prepare inventory and fulfillment capacity ahead of Q4 peaks (September–December).

---

## How to Run Locally

1. Clone or download this repository.
2. Ensure Python 3 and the required libraries are installed:
   ```bash
   pip install pandas numpy matplotlib jupyter
   ```
3. Launch Jupyter Notebook and open `Retail_Sales_Analystics.ipynb`:
   ```bash
   jupyter notebook Retail_Sales_Analystics.ipynb
   ```
4. Run all cells sequentially (`Kernel` → `Restart & Run All`).
