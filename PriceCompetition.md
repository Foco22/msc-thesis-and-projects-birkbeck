# Competing by Price: E-commerce Offers

## Inspiration

In general, e-commerce businesses face strong **price competition**, especially in retail markets.  
Owners and sales product managers are constantly checking competitors’ prices to understand how attractive their own products are.

**Karun Life** is a Chilean e-commerce company ([karunlife.cl](https://karunlife.cl/?srsltid=AfmBOor97fKzGQ3wt7KMwD8Fkb8fmbB6yntBoHTQDBi_Ro73ob4oSe7X)) that sells **natural and wellness products** such as vitamins and supplements.  
To remain competitive, they need to **monitor competitor prices in real time** to adjust their offers and pricing strategy accordingly.

---

## Reality

This Chilean e-commerce business works with major retailers such as **Mercado Libre**, **Walmart**, and others, in addition to selling products through its own website.  
Their **sales team manually monitors** competitor prices but **has no automated process** or standardized system.  
They need a **faster and more efficient way** to understand how their product prices compare with competitors in real time.

---

## Problem

Without accurate and updated competitor price information:
- The company **may lose sales** when their prices are higher than competitors.  
- Conversely, they might **set prices too low**, unnecessarily **reducing their profit margin**.  

This lack of visibility prevents data-driven pricing decisions and limits their ability to stay competitive in the market.

---

## Solution

Develop a **web-based platform** that allows the sales team to monitor competitors’ prices for each product **in real time**.  

The platform will:
- Use **web scraping** to collect prices from competitors’ websites (e.g., Mercado Libre, Walmart, Falabella).  
- Compare those prices with Karun Life’s own prices.  
- Provide **analytics and visual insights** about competitiveness and pricing gaps.  

This will give Karun Life’s sales team a **data-driven view of the market**, enabling faster and more strategic pricing decisions.

---

## Key Behaviors

### Minimal Tech Plan / Stack

#### MVP Version
- **Web App** hosted on **Vercel**  
- **Daily ETL process** to extract competitor product prices from Chile’s main marketplaces (Mercado Libre, Walmart, Falabella, etc.)  
- **Backend in Python** to manage user authentication, run web scraping tasks, and serve APIs for the frontend  
- **PostgreSQL** database to store users, products, and pricing history  
- **GitHub** repository for version control and CI/CD automation  

---

## Goal

**Deliver an MVP that:**
- Provides a **web app** for the Karun Life sales team to **track and compare product prices** across competitors.  
- Displays **real-time and historical insights** about pricing trends and market competitiveness.  

---

## Summary

| Component | Description |
|------------|-------------|
| **Frontend** | Web App (Vercel) for users to visualize competitor prices |
| **Backend** | Python API for scraping and data management |
| **Database** | PostgreSQL for storing products, users, and price history |
| **Automation** | Daily ETL jobs to refresh competitor pricing data |
| **Deployment** | GitHub Actions + Vercel (CI/CD) |

---

---
