#  Call Center Opportunity: Detect Insights from Raw Data

## Inspiration

Unimarc is one of the three largest supermarket chains in Chile, just below Jumbo and Walmart.  
Like most supermarkets, it initially operated only physical sales, but over the past eight years, the company has undergone a strong digital transformation and now runs its own **e-commerce platform**.

This digital shift led to the expansion of the eCommerce teams and the creation of a **Customer Service (SAC)** department responsible for all sales and post-sales inquiries.

In this context, the SAC team receives thousands of customer calls daily — questions about products, orders, and other issues.  
All these calls are stored on a platform, but **no one analyzes or studies them**.  
It’s valuable **raw data that remains unused**, with huge potential to improve operations.

---

## Reality

There are countless interactions, calls, and issues stored every day — yet **no system analyzes them**.  
The SAC team currently tracks only basic operational metrics such as:

- Number of cases handled today  
- Number of cases handled per agent  
- NPS (Net Promoter Score)

However, **no one reads or processes the actual call data**, leaving actionable insights on the table.

---

## Problem

If we don’t know **what’s happening**, how can we improve it?

The company has raw metrics but lacks qualitative understanding.  
Identifying the real customer pain points and detecting **underperforming agents** could be a key factor in improving eCommerce operations.

Additionally, new agents require training when they start.  
Why not have a system that uses **real call data** to create **practical training scenarios** for onboarding and coaching?

---

## Solution

A platform that:

1. **Transcribes call audio into text** using Speech-to-Text (STT).  
2. **Analyzes conversation content and metadata** to evaluate customer experience and agent performance.  
3. **Generates training cases** based on real customer interactions for new agent training.

This system would allow a complete understanding of customer experiences and operational performance while turning raw conversations into actionable insights.

---

## Key Behaviors

### Minimal Tech Plan / Stack

#### MVP Version

- **STT (Whisper)** for audio transcription  
- **Backend** for APIs and audio processing  
- **Frontend** (Streamlit or Vercel) for visualization  
- **GitHub** for version control  
- **Cloud Storage** to store audio files  
- **PostgreSQL** for transcripts and user database  
- **LLM** for sentiment analysis and script adherence detection  

---

## Goal

Develop a platform that allows **better measurement of customer experience** in call center operations by adding metrics such as:

- Sentiment analysis  
- Script adherence  
- Agent performance scoring  

Additionally, create a training section that helps new agents practice with **real, anonymized call scenarios** based on historical data.

---

## Metrics to Optimize

- **NPS (Net Promoter Score)** of the Call Center   (Increase)
- **Reduction in Repeat Contact Rate** (customers calling multiple times for the same issue)  (Decrease)
- **Average Call Duration** (Decrease)

---

## Expected Impact

- Improved visibility of customer issues and operational bottlenecks  
- Reduced cost-to-serve through fewer repeat calls  
- Faster agent training and improved customer satisfaction  
- Actionable insights for management based on real call data

---

## Future Enhancements

- Real-time agent feedback and alerts  
- Predictive analysis for churn and complaint escalation

---
