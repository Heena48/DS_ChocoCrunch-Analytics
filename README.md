# 🍫✨ ChocoCrunch Analytics: Sweet Stats & Sour Truths

## 📌 Overview
ChocoCrunch Analytics is a nutrition analytics project focused on the global chocolate market.  
The goal is to extract product data from the **OpenFoodFacts API**, clean and transform it, enrich with derived nutrition metrics, store it in a SQL database, perform **Exploratory Data Analysis (EDA)**, and visualize findings via **Power BI dashboards**.

---

## 🛠 Skills Demonstrated
- Python ETL (Extract, Transform, Load)
- Data Cleaning & Missing Value Imputation
- Feature Engineering (derived metrics)
- SQL Table Design & Querying
- Exploratory Data Analysis (EDA)
- Power BI Dashboard Development

---

## 📥 Workflow

### 1. Data Collection
- Extracted ~12,000 chocolate product records via **https://world.openfoodfacts.org/api/v2/search**.  
- Key fields: `product_code`, `product_name`, `brand`, `nutriments`.

### 2. Data Cleaning
- Handled missing values (drop/impute).  
- Normalized numeric fields.  
- Ensured consistent `product_code` usage across tables.

### 3. Feature Engineering
Derived new metrics:
- `sugar_to_carb_ratio` → sugar ÷ carbs  
- `calorie_category` → Low / Moderate / High  
- `sugar_category` → Low / Moderate / High  
- `is_ultra_processed` → based on NOVA group  

### 4. SQL Database Design
Created 3 tables:
- **product_info** → product details  
- **nutrient_info** → nutritional values  
- **derived_metrics** → engineered features  

### 5. SQL Queries (27 total)
Examples:
- Top 10 products by calories  
- Average sugar per NOVA group  
- Count of ultra-processed products per brand  
- Products flagged as both High Calorie & High Sugar  

### 6. Exploratory Data Analysis (EDA)
- Histograms: calorie & sugar distributions  
- Scatter plots: calories vs sugars  
- Boxplots: sugar-to-carb ratio across brands  
- Heatmaps: correlations among nutrients  
- Category comparisons (calorie & sugar tiers, NOVA groups)  

### 7. Power BI Dashboard
- Connected SQL database to Power BI.  
- Examples:
  - Bar chart: products per calorie_category  
  - Pie chart: NOVA group distribution  
  - Treemap: brand vs calorie_category  
  - KPI cards: avg calories, avg sugars, ultra-processed count  
  - Scatter plot: calories vs sugar content  
  - Stacked bar: ultra-processed vs minimally processed per brand  

---

## 📊 Key Insights
- **High-risk brands:** Certain brands consistently show high calorie & sugar averages.  
- **Ultra-processed dominance:** Majority of products fall under NOVA group 4 (ultra-processed).  
- **Sugar-to-carb imbalance:** Several products have sugar ratios > 0.7.  
- **Market trends:** High calorie & high sugar categories dominate the dataset.  
- **Public health implication:** Ultra-processed chocolates are strongly associated with higher calories & sugars.  


  
