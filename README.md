# Improving Dealership Profit Margins Through Data-Driven Auction Sourcing
**Tools Used:** SQL (DuckD, SQLite), Python (Pandas), Tableau Public
**Full Analysis & SQL Queries:** [View Jupyter Notebook](vehicle-sales-data-analysis.ipynb) | [View on Kaggle](https://www.kaggle.com/code/angelab02/vehicle-sales-data-analysis)


## 📌 Case Study Overview & Business Problem
At wholesale auto auctions, dealership acquisition teams use the **Manheim Market Report (MMR)** as the standard benchmark for a car's estimated market value. Paying well above MMR cuts into retail profit margins, while spotting undervalued vehicles creates strong opportunities to buy inventory at a better margin.

Analyzing **505,072 cleaned 2015 wholesale auction records**, this case study examines which **car models, condition scores, mileage ranges, states, and buying months** regularly sell above or below MMR—turning those insights into practical purchasing rules for dealership acquisition teams.

### Core KPIs Defined
* **Price Spread (`selling_price - mmr`):** The net dollar difference above or below the MMR benchmark.
* **MMR Ratio (`selling_price / mmr`):** How close the final sale price is to market value (`1.0000` = exact match with MMR).


## 📊 Dashboard Preview
[View the Live Dashboard on Tableau Public](https://public.tableau.com/app/profile/angela.b02/viz/VehicleSalesAnalysis_17964117288890/Dashboard1)

### Page 1: Executive Overview & Acquisition Strategy
*(Covers overall 2015 KPIs, Top/Bottom 10 Vehicle Configurations, State Arbitrage, and Monthly Buying Windows)*
![Dashboard Page 1](Dashboard_1.png)

### Page 2: Vehicle Quality, Age & Feature Performance
*(Covers Odometer Mileage, Vehicle Age, Condition Score Tiers, Transmission, and Exterior/Interior Colors)*
![Dashboard Page 2](Dashboard_2.png)
