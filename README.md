# AI-Powered Marketing Campaign Attribution & ROI Tracking System (B2B FinTech)

## Overview
This project involved designing, deploying, and automating an **end-to-end marketing campaign attribution and ROI tracking system** for a US-focused B2B fintech platform.

The system measures the effectiveness of **offline (physical postcard)** and **email marketing campaigns** by identifying whether campaign recipients later:
- Register on the platform
- Generate revenue
- Register related or secondary business entities

Because direct attribution is not always possible in B2B marketing, the solution was built using a **probabilistic matching framework** that combines rule-based logic, fuzzy matching, and **LLM-assisted AI matching**.  
The entire pipeline was **productionized on AWS**, automated with scheduled runs, and integrated with Power BI for ongoing reporting.

---

## Business Context
The company runs outbound marketing campaigns targeting US businesses through:
- Physical postcards sent to business addresses
- Email campaigns sent to curated contact lists

Marketing and leadership teams needed a reliable system to:
- Track campaign-driven registrations
- Attribute downstream revenue to campaigns
- Measure return on investment (ROI)
- Capture indirect conversions (e.g., registrations from related businesses owned by the same individual)

Traditional deterministic matching approaches were insufficient due to variations in business names, ownership structures, and registration details.

---

## Problem Statement
Key challenges included:
- No direct identifier linking campaign recipients to platform registrations
- Business owners registering **different or related entities**
- Inconsistent business names, addresses, and contact information
- High risk of undercounting true campaign impact

The requirement was to build a **scalable, automated, and defensible attribution system** that minimizes missed conversions while maintaining confidence and auditability.

---

## System Architecture
The solution was implemented as a production-ready data pipeline:

1. Campaign datasets (email and mailed lists) are fetched from source systems  
2. Newly registered users are extracted from the platform database  
3. Matching logic is executed using rule-based, fuzzy, and AI-based approaches  
4. Probability-scored matches are generated and validated  
5. Revenue and feature usage data is linked to matched registrations  
6. Results are written to a structured Excel output  
7. Power BI consumes the Excel output for reporting and ROI analysis  

The pipeline runs automatically on a scheduled basis without manual intervention.

---

## Data Sources
- Physical mail campaign datasets (business names, addresses, recipient details)
- Email campaign datasets
- Platform registration data
- KYC and KYB verification details
- Business owner and bank-related metadata
- Revenue and feature usage databases

---

## Attribution Methodology

### 1. Rule-Based Matching
- Exact or near-exact matches on structured fields  
- Used as high-confidence matches  

### 2. Fuzzy Matching
- Applied to business names, addresses, and owner details  
- Captured spelling variations and formatting inconsistencies  

### 3. AI-Based Matching (LLM-Assisted)
- Used large language models to evaluate semantic similarity between:
  - Campaign recipients
  - Newly registered businesses  
- Detected **cross-entity registrations**, where:
  - A recipient registers a different but related business
  - Ownership or contextual signals indicate a likely relationship  

Each potential match was assigned a **probability score**, rather than a binary yes/no classification.

---

## Cross-Entity & Ownership Resolution
A key enhancement was identifying indirect conversions where:
- A person received marketing for one business
- Later registered a **different business entity**
- Ownership or contextual data suggested a strong relationship

These registrations were attributed back to the original campaign, significantly improving coverage and reducing missed conversions.

---

## Revenue & ROI Attribution
For matched registrations:
- Linked users to downstream revenue sources:
  - Subscriptions
  - Wallet usage
  - Payment-related fees
- Enabled calculation of:
  - Campaign conversion rates
  - Revenue per campaign
  - Return on investment (ROI)

This allowed marketing performance to be evaluated based on **real revenue impact**, not just sign-ups.

---

## Deployment & Automation

### Cloud Deployment
- Hosted on **AWS EC2** as a dedicated analytics service
- Source code maintained in **GitHub**
- Development performed using **Cursor AI**

### CI/CD Pipeline
- Implemented a CI/CD pipeline to:
  - Automatically deploy code changes from GitHub to the EC2 instance
  - Ensure consistent and reliable updates without manual intervention

### Scheduled Execution
- Configured a **cron job** to run the attribution pipeline daily
- During each run:
  - Newly registered users are checked against email and postcard datasets
  - Matching and scoring logic is executed
  - Attribution outputs are updated

This ensured campaign tracking remained continuously up to date.

---

## Reporting & Visualization
- Attribution results written to a structured **Excel dataset**
- Excel output connected to **Power BI**
- Dashboards provided visibility into:
  - Campaign conversions
  - Revenue attribution
  - ROI by campaign type
  - Trend analysis over time

---

## Tools & Technologies
- **Python** – data processing, matching logic, scoring
- **SQL / MySQL (AWS)** – data extraction
- **Power BI** – visualization and ROI reporting
- **Excel** – reporting data layer
- **AWS EC2** – hosting and execution environment
- **GitHub** – version control
- **CI/CD Pipeline** – automated deployment
- **Cron Jobs** – scheduled automation
- **LLMs via OpenRouter API**
  - ChatGPT
  - Perplexity
- **Cursor AI** – assisted development

---

## Key Insights
- Probabilistic attribution significantly outperformed deterministic matching
- AI-based matching uncovered conversions that would otherwise be missed
- Cross-entity resolution revealed meaningful indirect campaign impact
- Revenue-based attribution provided more actionable insights than sign-up counts alone

---

## Business Impact
- Enabled automated, continuous measurement of marketing campaign effectiveness  
- Improved attribution accuracy across offline and digital campaigns  
- Captured indirect conversions via related-entity registrations  
- Reduced manual analysis through full pipeline automation  
- Helped marketing teams optimize spend based on real ROI  
- Established a scalable attribution framework for future campaigns  

---

## Limitations & Considerations
- Attribution is probabilistic, not deterministic
- Confidence thresholds require calibration over time
- Model performance depends on data completeness and KYC accuracy

---

## Why This Project Matters
This project demonstrates the application of **modern analytics, AI, and cloud engineering** to solve a real-world B2B attribution problem where traditional methods fail.

It highlights:
- Practical use of LLMs in production systems
- Strong data engineering and analytical design
- Full ownership from data ingestion to deployment and reporting
- Focus on business outcomes rather than vanity metrics

---

## Confidentiality Note
- All identifiers, datasets, and metrics are anonymized
- No customer names, exact figures, or proprietary logic are disclosed
- This repository focuses on methodology, architecture, and impact
