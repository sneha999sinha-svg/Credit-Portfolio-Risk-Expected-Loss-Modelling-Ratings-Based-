# Credit Portfolio Risk & Expected Loss Modeling (Ratings-Based)

## Project Overview
This project demonstrates the development of a **ratings-based credit portfolio model** to assess **expected loss** and understand the impact of rating changes on bond valuations.  
Using historical rating transitions, recovery rates, and bond cash flows, the project simulates portfolio losses and evaluates the asymmetric impact of **upgrades and downgrades**.

---

## Key Objectives
- Analyze **10-year historical rating transitions** for a sample of 1,000 bonds  
- Calculate **Loss Given Default (LGD)** and recovery rates based on S&P and Moody’s ratings  
- Compute **expected loss (EL)** under standard cash flow analysis and **Gaussian copula simulations**  
- Assess the impact of rating changes on bond valuations and credit portfolio risk  
- Provide insights on **asymmetric downside risk** for credit portfolios

---

## Methodology

### 1. Data Preparation
- Collected 10 years of historical rating data for 1,000 bonds  
- Categorized bonds based on **S&P / Moody’s ratings**  

### 2. Rating Transition Matrix
- Constructed a **transition matrix** to capture upgrades, downgrades, and defaults  
- Mapped rating transitions to **LGD and recovery rates**  

### 3. Expected Loss Calculation
- Calculated **bond-level gain/loss and probability-weighted outcomes**  
- Aggregated across portfolio to compute overall **expected loss**  

### 4. Simulation Analysis
- Applied **Gaussian copula modeling** to simulate correlated credit events  
- Assessed how rating volatility affects **portfolio expected loss**  

### 5. Observations
- Bonds at lower ratings (e.g., CCC) have **higher coupons but greater volatility** and higher potential losses  
- Portfolio is **asymmetrically sensitive**: downgrades drastically reduce value, while upgrades provide marginal upside  

---

## Risk & Controls Relevance
- Demonstrates **credit portfolio risk management** and **expected loss assessment**  
- Highlights **rating sensitivity, LGD impacts, and correlated credit risk**  
- Aligns with industry-standard **risk analysis and portfolio monitoring practices**  

---

## Tools & Technologies
- Microsoft Excel for modeling and simulation  
- Python (optional, for Gaussian copula simulations)  
- Data analysis and visualization techniques for **rating transitions and portfolio metrics**

---

## Disclaimer
This project is for **educational and demonstration purposes only**.  
It does not represent live trading, investment advice, or production-level credit decisions.
