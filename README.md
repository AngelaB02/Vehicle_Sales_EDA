# Improving Dealership Profit Margins Through Data-Driven Auction Sourcing

## 📌 Case Study Overview & Business Problem
At wholesale auto auctions, dealership acquisition teams use the **Manheim Market Report (MMR)** as the standard benchmark for a car's estimated market value. Paying well above MMR cuts into retail profit margins, while spotting undervalued vehicles creates strong opportunities to buy inventory at a better margin.

Analyzing **505,072 cleaned 2015 wholesale auction records**, this case study examines which **car models, condition scores, mileage ranges, states, and buying months** regularly sell above or below MMR—turning those insights into practical purchasing rules for dealership acquisition teams.

### Core KPIs Defined
* **Price Spread (`selling_price - mmr`):** The net dollar difference above or below the MMR benchmark.
* **MMR Ratio (`selling_price / mmr`):** How close the final sale price is to market value (`1.0000` = exact match with MMR).



* **Tools Used:** SQL (DuckD, SQLite), Python (Pandas), Tableau Public
* **Full Analysis & SQL Queries:** [View Jupyter Notebook](vehicle-sales-data-analysis.ipynb) | [View on Kaggle](https://www.kaggle.com/code/angelab02/vehicle-sales-data-analysis)

## 📊 Interactive Dashboard Preview
> **[👉 Explore the Dashboard on Tableau Public]()**

### Page 1: Executive Overview & Sourcing Strategy
*(Covers overall 2015 KPIs, Top/Bottom 10 Vehicle Configurations, State Arbitrage, and Monthly Buying Windows)*
![Dashboard Page 1]()

### Page 2: Vehicle Condition, Age & Feature Impact
*(Covers Odometer Mileage, Vehicle Age, Condition Score Tiers, Transmission, and Exterior/Interior Colors)*
![Dashboard Page 2]()
