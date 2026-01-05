# Superstore Profitability & Pricing Analysis

## Project Overview

This project analyzes retail transaction data to understand the key drivers of
revenue, profitability, and losses across customers, products, pricing strategies,
and operations. The analysis focuses on identifying where revenue generation does
not translate into profit and isolating the factors responsible for margin erosion.

The project is structured as a sequence of focused analytical notebooks, each
addressing a specific business question, followed by a consolidated insights
document that synthesizes findings across all analyses.

---

## Objectives

- Assess revenue concentration and customer value dynamics
- Identify product categories and sub-categories driving profits and losses
- Evaluate the impact of discounting on profitability
- Determine whether operational factors contribute to extreme losses
- Isolate loss concentration using flag-based indicators

---

## Dataset Overview

The analysis is based on a retail “Superstore” transactional dataset containing
order-level records across customers, products, pricing, and fulfillment. The
dataset includes information on order dates, customer segments, product
hierarchies, pricing and discounts, quantities, profits, and shipping details.

The data represents multiple years of retail transactions and supports analysis
across customer behavior, product profitability, pricing effectiveness, and
operational performance.

---

## Repository Structure

```text
├── data/
│   ├── 01_raw/
│   │   └── superstore_raw.csv
│   │
│   ├── 02_cleaned/
│   │   └── superstore_cleaned.csv
│   │
│   └── 03_features/
│       └── superstore_feature_engineered.csv
│
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_feature_engineering.ipynb
│   ├── 03_customer_economics.ipynb
│   ├── 04_product_segment_profitability.ipynb
│   ├── 05_pricing_discount_analysis.ipynb
│   └── 06_operational_efficiency.ipynb
│
├── insights/
│   └── business_insights.md
│
└── README.md
```

---

## Analysis Flow

### 1. Data Cleaning
- Validated data types and date fields
- Addressed inconsistent categorical values
- Imputed missing values using logical business rules
- Corrected anomalous date records

### 2. Feature Engineering
- Derived pricing, revenue, and profitability metrics
- Created order-level and aggregated features
- Introduced flag-based indicators to identify high-value, high-profit,
  and extreme-loss orders

### 3. Customer Economics
- Analyzed revenue concentration across customers
- Evaluated customer profitability distribution
- Examined order behavior and customer value patterns

### 4. Product & Segment Profitability
- Assessed category and sub-category profitability
- Identified structurally loss-making products
- Evaluated profitability differences across customer segments

### 5. Pricing & Discounting Analysis
- Examined discount distribution and usage
- Quantified the relationship between discount levels and profit margins
- Identified high-discount, loss-making products
- Evaluated pricing sensitivity across sub-categories

### 6. Operational Efficiency
- Analyzed shipping delays and shipping mode usage
- Compared operational characteristics of flagged vs non-flagged orders
- Determined whether operational factors explain extreme losses

---

## Key Findings

- Revenue is moderately concentrated, providing scale benefits without excessive
  dependency on a small customer base.
- Product profitability varies widely, with Tables and Bookcases emerging as
  persistent loss drivers despite strong sales volumes.
- Discounting is the primary driver of margin erosion, with higher discounts
  consistently associated with lower and negative profit margins.
- Operational factors such as shipping delays and shipping mode selection do not
  materially explain extreme losses.
- A small, identifiable subset of orders drives the majority of losses, enabling
  targeted monitoring and control.

For a consolidated interpretation of findings across all analyses, see the
[Business Insights Summary](insights/business_insights.md).

---

## Tools & Technologies

- Python (Pandas, NumPy)
- Data visualization using Matplotlib and Seaborn
- Jupyter Notebook
- Git & GitHub for version control

---

## Notes

- All notebooks are executed end-to-end, with outputs saved for static viewing on GitHub.
- Visualizations are embedded within notebooks to preserve analytical context.
- The insights document is designed for business stakeholders and can be read
  independently of the notebooks.

---

## Author

**Pooja Bangaru**  
Data Analyst / Business Analyst  
📧 Email: poojabangaru98@gmail.com  
🔗 LinkedIn: https://www.linkedin.com/in/pooja-bangaru-0983a51a5/