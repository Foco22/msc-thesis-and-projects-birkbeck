# Monitor Your Products: Agent to Detect Description and Picture Quality

## Inspiration

Unimarc is one of the three largest supermarket chains in Chile, just below Jumbo and Walmart.  
Like most supermarkets, it initially operated only physical stores, but over the past eight years, the company has undergone a strong **digital transformation** and now runs its own **e-commerce platform**.

This digital shift led to the expansion of eCommerce teams and the creation of different specialized units, such as the **catalog team**, responsible for uploading product photos and descriptions.  
However, there is **no guarantee** that all products are correctly uploaded or that there are no issues across the e-commerce platform.

---

## Reality

The catalog team uploads product data and images, but **no system continuously checks** whether everything is correctly displayed or functioning.  
There are no automated controls to verify that all products across stores have complete descriptions, valid images, or correct category assignments.

This presents a **major opportunity for agentic systems** — autonomous agents that can constantly monitor, detect, and report product inconsistencies, missing images, or content issues in the e-commerce platform.

---

## Problem

The main issue is the **lack of real-time monitoring** and quality assurance for product data.  
Missing images, incorrect descriptions, or outdated product details directly impact conversion and customer trust.  

There should be an **automated system** that:
- Constantly monitors e-commerce product pages,  
- Detects missing or broken product information,  
- Alerts the catalog team automatically, and  
- (Optionally) suggests or generates replacements — e.g., **generate a new product image using AI** or **search for a similar one on the web**.

---

## Solution

A platform that **analyzes all e-commerce products daily per store** and generates insights for the catalog team.  

Since each store can have around **8,000 SKUs**, the MVP will focus on the **Pareto principle** — the 20% of products that generate 80% of the total sales.  
The system will prioritize those for monitoring, reporting, and automatic correction.

---

## Key Behaviors

### Minimal Tech Plan / Stack

#### MVP Version

- **Backend:** FastAPI or Flask backend with ETL logic executed daily.  
- **Web Scraping:** Selenium or BeautifulSoup for product data and image extraction.  
- **Frontend:** Streamlit or Vercel app for dashboard visualization and reporting.  
- **GitHub:** Version control and CI/CD workflows.  
- **Storage:** Cloud storage (e.g., AWS S3 or GCS) for JSON backups of ETL runs.  
- **PostgreSQL:** Database for daily product extractions, API metadata, and product status tracking.  
- **OpenAI API:**  
  - Generate missing product images based on descriptions.  
  - Analyze textual descriptions for completeness, grammar, or quality.  

---

## Goal

Develop a platform that enables **daily monitoring** of e-commerce product data — including descriptions, titles, and images — across multiple stores.  

The platform should:
- Detect missing or incorrect product information,  
- Provide actionable insights for the catalog and content teams, and  
- Suggest or generate similar product images when any are missing.

---

## Metrics to Optimize

- **Data Quality** % of products with complete descriptions
                    % of products with valid, non-broken images
- **Increase Revenue**: Increase the revenue for shops based on their inmprovments.

---

