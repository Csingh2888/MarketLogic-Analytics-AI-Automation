
<div align="center">

# 🚀 MarketLogic Analytics

### AI-Powered Omnichannel Customer Insight & Competitive Intelligence Platform

**Transforming Fragmented Data into Actionable Business Intelligence**

![n8n](https://img.shields.io/badge/n8n-Workflow_Automation-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![GenAI](https://img.shields.io/badge/Generative_AI-Multi_Agent_System-8B5CF6?style=for-the-badge)
![Supabase](https://img.shields.io/badge/Supabase-Database-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Lovable](https://img.shields.io/badge/Lovable-Interactive_Dashboard-FF4785?style=for-the-badge)
![Groq](https://img.shields.io/badge/Groq-LLM_Inference-F55036?style=for-the-badge)
![JavaScript](https://img.shields.io/badge/JavaScript-Data_Processing-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-Data_Integration-34A853?style=for-the-badge&logo=googlesheets&logoColor=white)
![Julius AI](https://img.shields.io/badge/Julius_AI-Visual_Analytics-6366F1?style=for-the-badge)

**Business Analysis | Generative AI | Workflow Automation | Business Intelligence**

---

| 📊 Data Sources | 🤖 Specialized AI Agents | 🔄 Merge Pipelines | 📈 Executive Report |
|:---:|:---:|:---:|:---:|
| 6 | 3 | 3 | 1 Unified Report |

</div>

---

## 📌 Project Overview

MarketLogic Analytics is an AI-powered omnichannel business intelligence platform designed to integrate multiple business data sources, automate data processing, generate intelligent insights, and deliver actionable recommendations through interactive executive dashboards.

The platform combines competitive pricing, customer reviews, website analytics, social media engagement, advertising performance, and inventory data into a unified analytical ecosystem.

Using n8n workflow automation, specialized AI agents, Supabase database integration, and Lovable dashboards, the solution demonstrates how fragmented business information can be transformed into meaningful business intelligence.

**Industry:** Beauty, Cosmetics & E-commerce Retail

**Project Type:** Generative AI & Business Intelligence Automation

**Program:** Technical Business Analyst Upskilling Program

**Developed By:** Team MarketLogic

---

## 🎯 Business Problem

Businesses collect large volumes of data across multiple platforms, but these datasets often remain disconnected.

Traditional reporting requires analysts to manually collect, clean, consolidate, and interpret information from different systems.

### Key Business Challenges

- Multiple disconnected business data sources.
- Time-consuming manual data aggregation.
- Inconsistent data formats and reporting structures.
- Limited visibility into competitor pricing.
- Delayed identification of customer concerns.
- Difficulty measuring marketing effectiveness.
- Inventory shortages and missed revenue opportunities.
- Delayed business insights and strategic decisions.

These challenges increase operational effort and make it difficult for organizations to respond quickly to changing market conditions.

---

## 💡 Project Objectives

- Automate data collection and consolidation.
- Standardize datasets into a common structure.
- Analyze competitor pricing and market positioning.
- Understand customer sentiment and buying behavior.
- Evaluate website traffic and social media engagement.
- Identify inventory risks and advertising inefficiencies.
- Generate AI-powered executive business reports.
- Centralize business insights using Supabase.
- Visualize key business metrics through Lovable.
- Support faster, data-driven decision-making.

---

## 👥 Target Users

| Stakeholder | Business Value |
|---|---|
| Business Analysts | Automated data processing and business insights |
| Marketing Teams | Campaign performance and ROAS analysis |
| Pricing Teams | Competitive pricing and discount opportunities |
| Inventory Managers | Stock monitoring and replenishment priorities |
| Product Managers | Customer feedback and product performance |
| Business Leadership | Executive reporting and strategic recommendations |

---

## 📊 Six Business Data Sources

| Data Source | Key Metrics | Business Purpose |
|---|---|---|
| 🛍️ Competitor Pricing – Nykaa & Purplle | MRP, selling price, discounts | Pricing intelligence |
| ⭐ Customer Reviews | Ratings, reviews, sentiment | Customer satisfaction |
| 📈 Google Analytics 4 | Sessions, conversions, purchases, revenue | Website performance |
| 📱 Instagram Reels | Views, likes, comments, shares | Customer engagement |
| 📢 Meta Ads | Spend, impressions, CTR, ROAS | Advertising effectiveness |
| 📦 Inventory | Stock levels, availability, reorder status | Inventory optimization |

The workflow ingests these six datasets through Google Sheets and processes them into a unified analytical structure.

---

## 🏗️ End-to-End Solution Architecture

```mermaid
flowchart TD
    T[Workflow Trigger]

    T --> P[Competitor Pricing]
    T --> R[Customer Reviews]
    T --> G[Google Analytics 4]
    T --> I[Instagram Reels]
    T --> M[Meta Ads]
    T --> S[Inventory]

    P --> N[Data Cleaning and Normalization]
    R --> N
    G --> N
    I --> N
    M --> N
    S --> N

    N --> M1[Merge 1: Pricing and Reviews]
    N --> M2[Merge 2: GA4 and Reels]
    N --> M3[Merge 3: Inventory and Ads]

    M1 --> C[Combined Data]
    M2 --> C
    M3 --> C

    C --> MC[Master AI Coordinator]

    MC --> A[Agent A: Pricing and Reviews]
    MC --> B[Agent B: Behavior and Engagement]
    MC --> D[Agent C: Inventory and Ads]

    A --> MA[Merge All Agent Outputs]
    B --> MA
    D --> MA

    MA --> E[Evaluation AI]
    E --> F[Structured Executive Report]

    F --> GS[Google Sheets]
    F --> GM[Gmail]
    GS --> HTTP[HTTP Request]
    HTTP --> SB[Supabase Database]
    SB --> L[Lovable Dashboard]

    classDef source fill:#E8F1FF,stroke:#2563EB,color:#111827
    classDef agent fill:#EDE9FE,stroke:#7C3AED,color:#111827
    classDef output fill:#DCFCE7,stroke:#16A34A,color:#111827

    class P,R,G,I,M,S source
    class MC,A,B,D,E agent
    class GS,GM,SB,L output
```

---

## ⚙️ n8n Workflow – Step-by-Step Process

### 1️⃣ Data Collection & Workflow Trigger

The workflow collects six business datasets from Google Sheets.

The solution architecture supports manual execution, scheduled automation, and webhook-based triggering, depending on the configured workflow version.

### 2️⃣ Data Cleaning & Normalization

JavaScript Code nodes process and standardize the extracted datasets.

Key activities include:

- Converting data into a common structure.
- Standardizing field names and data formats.
- Preparing relevant business metrics.
- Structuring information for AI-based analysis.
- Improving consistency across multiple datasets.

### 3️⃣ Business-Focused Merge Pipelines

The normalized datasets are grouped into three logical business categories.

| Merge Pipeline | Combined Datasets | Analysis Focus |
|---|---|---|
| Merge 1 | Pricing + Customer Reviews | Competitive pricing and sentiment |
| Merge 2 | GA4 + Instagram Reels | Customer behavior and engagement |
| Merge 3 | Inventory + Meta Ads | Stock availability and advertising |

The three pipelines are subsequently consolidated before being passed to the Master AI Coordinator.

---

## 🧠 Multi-Agent AI Architecture

### 🤖 Master AI Coordinator

The Master AI Coordinator acts as the central orchestration layer of the platform.

It understands the consolidated datasets, identifies the business context, and coordinates analytical tasks across three specialized AI agents.

**Key Responsibilities:**

- Understand merged business datasets.
- Identify relevant analytical requirements.
- Coordinate domain-specific AI agents.
- Structure information for specialized analysis.
- Support modular and scalable AI architecture.

---

### 🟢 AI Agent A – Pricing & Customer Reviews Analyst

**Input:** Competitor Pricing + Customer Reviews

**Key Responsibilities:**

- Compare product pricing across Nykaa and Purplle.
- Identify pricing gaps and discount opportunities.
- Evaluate competitive market positioning.
- Analyze customer reviews and ratings.
- Identify positive and negative customer sentiment.
- Highlight product strengths and recurring complaints.
- Recommend pricing and positioning strategies.

**Business Outcome:** Competitive pricing intelligence and improved understanding of customer expectations.

---

### 🔵 AI Agent B – Customer Behavior & Engagement Analyst

**Input:** Google Analytics 4 + Instagram Reels

**Key Responsibilities:**

- Analyze website traffic and user behavior.
- Evaluate sessions, purchases, and conversions.
- Monitor Instagram Reels engagement.
- Identify content performance trends.
- Analyze customer journey and drop-off points.
- Identify opportunities to improve conversion rates.
- Recommend customer engagement and content strategies.

**Business Outcome:** Better customer engagement and identification of conversion opportunities.

---

### 🟣 AI Agent C – Inventory & Advertising Analyst

**Input:** Inventory + Meta Ads

**Key Responsibilities:**

- Evaluate stock levels and product availability.
- Identify low-stock and out-of-stock risks.
- Analyze Meta Ads campaign performance.
- Evaluate advertising spend and ROAS.
- Identify inventory constraints affecting campaigns.
- Recommend replenishment priorities.
- Identify advertising budget optimization opportunities.

**Business Outcome:** Improved inventory planning and marketing spend effectiveness.

---

## 🔍 Evaluation AI – Executive Intelligence Layer

After the three specialized AI agents complete their analysis, their outputs are consolidated using a Merge node.

The merged output is passed to Evaluation AI, which synthesizes the findings into a unified executive business report.

### Key Responsibilities

- Consolidate insights from Agents A, B, and C.
- Identify key business trends.
- Highlight critical business risks.
- Identify revenue and growth opportunities.
- Generate actionable recommendations.
- Prepare a clear executive business summary.
- Support strategic business decision-making.

An Evaluation Code node then structures the AI-generated report for downstream reporting and database integration.

### Executive Report Components

| Component | Description |
|---|---|
| Executive Summary | Overall business performance |
| Key Insights | Important findings across business functions |
| Business Risks | Pricing, inventory, marketing and customer risks |
| Opportunities | Potential business improvement areas |
| Recommendations | AI-generated suggested business actions |

---

## 📤 Automated Report Delivery

The final executive report is distributed through multiple channels.

| Output Channel | Purpose |
|---|---|
| Google Sheets | Structured report storage and reference |
| Gmail | Automated executive report delivery |
| Supabase | Centralized database for processed insights |
| Lovable | Interactive business intelligence dashboard |

This approach enables stakeholders to access business insights through spreadsheets, email, and a centralized dashboard.

---

## 🗄️ Supabase – Centralized Database Integration

Supabase serves as the centralized database layer of the MarketLogic Analytics platform.

After Evaluation AI generates the unified business report, the processed output is structured and transferred to Supabase using an HTTP Request node in n8n.

### Key Features

- Centralized storage of processed business insights.
- Structured data management using PostgreSQL.
- API-based integration with n8n.
- Data accessibility for downstream applications.
- Database integration with Lovable.
- Support for historical reporting and future expansion.

### Why Supabase?

Supabase bridges the gap between workflow automation and business visualization.

Instead of relying only on static spreadsheets or email reports, processed business information can be stored in a centralized database and retrieved by the dashboard.

```mermaid
flowchart LR
    A[Evaluation AI] --> B[Evaluation Code]
    B --> C[Google Sheets]
    B --> D[Gmail]
    C --> E[HTTP Request]
    E --> F[Supabase]
    F --> G[Lovable Dashboard]
```

This architecture separates data processing, storage, and visualization into distinct layers.

---

## 📈 Lovable Dashboard – Business Command Center

Lovable serves as the interactive business interface of the platform.

The dashboard retrieves processed data from Supabase and presents business KPIs, executive summaries, pricing comparisons, inventory risks, marketing performance, customer sentiment, and AI-generated recommendations in one centralized interface.

### Dashboard Modules

| Dashboard Module | Key Functionality |
|---|---|
| Executive Summary | Consolidated business performance |
| Overview | Key business metrics and trends |
| Pricing & Revenue | Competitor and platform comparisons |
| Inventory | Stock availability and replenishment risks |
| Marketing Performance | Campaign spend, CTR and ROAS |
| Customer Insights | Customer behavior and sentiment |
| Business Alerts | Identification of business risks |
| AI Recommendations | Suggested strategic business actions |
| Workflow Health | Workflow and system monitoring |
| Reports | Access to generated business reports |

### Key Performance Indicators

- Total Revenue
- Total Orders
- Conversion Rate
- Average Order Value (AOV)
- Return on Ad Spend (ROAS)
- Customer Sentiment Distribution
- Product Performance
- Inventory Health
- Platform-wise Revenue
- Campaign Performance

### Business Value

The Lovable dashboard transforms complex AI-generated reports into accessible visual insights, helping decision-makers understand business performance and prioritize actions.

Dashboard freshness depends on successful workflow execution and database updates.

---

## 📉 Julius AI – Visual Analytics & Executive Reporting

Julius AI complements the automated workflow by transforming processed business datasets into meaningful visual analytics.

### Analytical Capabilities

- Interactive charts and visual reports.
- Product-level purchase analysis.
- Competitor pricing comparisons.
- Discount and rating impact analysis.
- Campaign performance and ROAS comparisons.
- Inventory and advertising relationship analysis.
- Website traffic and conversion analysis.
- Executive summaries and recommendations.

### Project Demonstration Findings

| Metric | Demonstration Result |
|---|---|
| Total GA4 Purchases | 3,264 |
| Best-Performing Product | Hydro Boost Gel |
| Highest Product Purchases | 184 |
| Lowest-Performing Product | Salicylic Cleanser |
| Lowest Product Purchases | 24 |
| Leading Platform by Purchases | Nykaa |
| Nykaa Purchases | 1,718 |
| Best-Performing Campaign | Beauty Boost |
| Beauty Boost Average ROAS | 3.45x |

These figures are taken from the project's Julius AI demonstration report and are not independently verified commercial results.

---

## 💼 Key Business Insights

### 💰 Pricing Intelligence

- Identify products priced above competitors.
- Evaluate discount effectiveness.
- Identify product repositioning opportunities.
- Recommend targeted pricing strategies.

### ❤️ Customer Sentiment

- Identify low-rated products.
- Highlight recurring customer complaints.
- Understand product strengths and weaknesses.
- Identify customer experience improvement opportunities.

### 📢 Marketing Performance

- Identify high-performing advertising campaigns.
- Highlight underperforming marketing channels.
- Evaluate advertising spend effectiveness.
- Identify conversion optimization opportunities.

### 📦 Inventory & Revenue Optimization

- Identify stock shortage risks.
- Prioritize replenishment for high-demand products.
- Align inventory availability with marketing campaigns.
- Identify potential revenue leakage.

---

## 📋 Example Business Recommendations

| Business Observation | Recommended Action |
|---|---|
| High-performing advertising campaigns | Evaluate reallocating incremental budget toward high-ROAS campaigns |
| High traffic but low conversions | Improve landing pages and product information |
| Low stock with strong demand | Prioritize inventory replenishment |
| High ratings but low purchases | Review pricing, positioning and conversion barriers |
| High Instagram engagement | Introduce product-specific calls to action |
| Weak campaign performance | Review targeting, creative content and advertising spend |

AI-generated recommendations are intended to support human decision-making rather than replace business judgment.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and AI orchestration |
| Groq | LLM inference for AI agents |
| JavaScript | Data transformation and normalization |
| Google Sheets | Data ingestion and report storage |
| Gmail | Automated report delivery |
| Supabase | PostgreSQL database and API integration |
| Lovable | Interactive business dashboard |
| Julius AI | Visual analytics and executive reporting |
| ChatGPT | AI-assisted analysis and insight development |
| Claude | AI-assisted reasoning and recommendations |
| Gemini | AI-assisted data understanding |
| HTTP Request | Communication between integrated services |
| Webhook | Event-driven workflow triggering |

---

## 📈 Expected Business Impact

| Business Area | Expected Benefit |
|---|---|
| Operational Efficiency | Reduced repetitive manual reporting |
| Decision-Making | Faster access to consolidated insights |
| Pricing Strategy | Improved competitive visibility |
| Marketing Optimization | Better understanding of advertising effectiveness |
| Inventory Management | Earlier identification of stock risks |
| Customer Experience | Improved visibility into customer feedback |
| Executive Reporting | Consistent and structured business summaries |
| Scalability | Modular architecture for additional data sources |

The project demonstrates potential business benefits. Actual time savings, revenue improvements, and ROI would require measurement in a production environment.

---

## 👩‍💻 My Individual Contribution – Chetana Singh

My contribution focused on the executive reporting, database integration, and business visualization components of the MarketLogic Analytics project.

### Key Contribution Areas

- Understanding the consolidated output from Evaluation AI.
- Working on executive report delivery and integration.
- Exploring Supabase as a centralized database solution.
- Working on HTTP Request-based data integration.
- Connecting processed business insights with Lovable.
- Developing the interactive business dashboard.
- Presenting business KPIs and AI-generated recommendations.
- Contributing to project documentation and presentation.
- Collaborating with team members on end-to-end integration.

### Business Analysis Perspective

My focus was on transforming AI-generated outputs into meaningful, accessible business intelligence that supports stakeholder understanding and strategic decision-making.

---

## 🧩 Key Challenges Addressed

- Managing multiple disconnected datasets.
- Standardizing inconsistent data structures.
- Designing business-focused merge pipelines.
- Coordinating multiple specialized AI agents.
- Structuring AI-generated executive reports.
- Integrating n8n with external applications.
- Configuring database and dashboard connectivity.
- Maintaining consistency across reporting outputs.
- Translating technical outputs into business insights.

---

## 📂 Suggested Repository Structure

```text
MarketLogic-Analytics-AI-Automation/
│
├── README.md
│
├── workflows/
│   └── MarketLogic-n8n-Workflow.json
│
├── datasets/
│   ├── Pricing.csv
│   ├── Reviews.csv
│   ├── GA4.csv
│   ├── Instagram-Reels.csv
│   ├── Meta-Ads.csv
│   └── Inventory.csv
│
├── screenshots/
│   ├── Project-Banner.png
│   ├── n8n-Workflow.png
│   ├── Solution-Architecture.png
│   ├── Lovable-Dashboard.png
│   ├── Supabase-Database.png
│   └── Julius-AI-Report.png
│
├── reports/
│   └── Executive-Business-Report.pdf
│
└── presentation/
    └── MarketLogic-Final-Presentation.pptx
```

---

## 🖼️ Project Screenshots

<!-- Upload the images before enabling these sections.

### End-to-End n8n Workflow
![n8n Workflow](screenshots/n8n-Workflow.png)

### Solution Architecture
![Architecture](screenshots/Solution-Architecture.png)

### Lovable Executive Dashboard
![Lovable Dashboard](screenshots/Lovable-Dashboard.png)

### Supabase Database Integration
![Supabase Database](screenshots/Supabase-Database.png)

### Julius AI Visual Analytics
![Julius AI Report](screenshots/Julius-AI-Report.png)

-->

---

## 🚀 How to Run the Project

### Prerequisites

- n8n account or self-hosted instance.
- Google Sheets and Gmail credentials.
- Groq API credentials.
- Supabase project and database configuration.
- Lovable project connected to Supabase.
- Relevant business datasets.

### Setup Instructions

1. Clone or download the repository.
2. Import the n8n workflow JSON into n8n.
3. Configure Google Sheets and Gmail credentials.
4. Configure the Groq Chat Model credentials.
5. Update the Google Sheets dataset references.
6. Configure Supabase database tables and API access.
7. Update the HTTP Request node configuration.
8. Connect the Lovable dashboard to Supabase.
9. Execute the workflow and validate all outputs.
10. Configure scheduled or webhook execution if required.

Never upload API keys, passwords, access tokens, or private customer information to a public repository.

---

## ⚠️ Current Limitations

- Data quality depends on the accuracy of source datasets.
- AI-generated insights require business validation.
- API usage may be subject to rate limits and subscription restrictions.
- Dashboard updates depend on successful data synchronization.
- Production-level security and scalability require additional validation.
- Actual business ROI has not been independently measured.

---

## 🔮 Future Roadmap

- [ ] Expand e-commerce integrations to Amazon and Flipkart.
- [ ] Introduce predictive demand forecasting.
- [ ] Develop Power BI executive dashboards.
- [ ] Enable real-time streaming data ingestion.
- [ ] Build a conversational AI business assistant.
- [ ] Integrate Slack and CRM-based business alerts.
- [ ] Develop personalized product recommendations.
- [ ] Introduce machine learning for advanced pattern detection.
- [ ] Enhance automated data quality validation.

---

## 🎓 Skills Demonstrated

![Business Analysis](https://img.shields.io/badge/Business_Analysis-2563EB?style=flat-square)
![Generative AI](https://img.shields.io/badge/Generative_AI-7C3AED?style=flat-square)
![Prompt Engineering](https://img.shields.io/badge/Prompt_Engineering-9333EA?style=flat-square)
![Data Analytics](https://img.shields.io/badge/Data_Analytics-0891B2?style=flat-square)
![Workflow Automation](https://img.shields.io/badge/Workflow_Automation-EA4B71?style=flat-square)
![API Integration](https://img.shields.io/badge/API_Integration-059669?style=flat-square)
![Business Intelligence](https://img.shields.io/badge/Business_Intelligence-D97706?style=flat-square)
![Data Storytelling](https://img.shields.io/badge/Data_Storytelling-DB2777?style=flat-square)

- Business problem identification and solution design.
- Multi-agent AI orchestration.
- Data integration and transformation.
- Prompt engineering.
- API and database integration.
- Executive dashboard development.
- Business intelligence and data storytelling.
- Cross-functional team collaboration.

---

## 👥 Meet Team MarketLogic

| Team Member | Role |
|---|---|
| Sohinee Sinha | Team Lead |
| Anny J | Team Member |
| Chetana Singh | Team Member |
| Sristika B | Team Member |
| Dharani | Team Member |
| Rashmi Ram | Team Member |

This project was developed collaboratively as part of the Technical Business Analyst Upskilling Program.

---

## 📢 Project Disclaimer

MarketLogic Analytics is a collaborative learning and portfolio project demonstrating the application of Generative AI, business analysis, workflow automation, and business intelligence.

The project is intended for educational and demonstration purposes. The displayed analytical results should not be interpreted as independently verified business performance of Nykaa, Purplle, or any other organization.

---

## 🤝 Connect With Me

**Chetana Singh**

Business Analyst | Data Analytics | Generative AI | Workflow Automation

![GitHub](https://img.shields.io/badge/GitHub-Portfolio-181717?style=for-the-badge&logo=github)

---

<div align="center">

### ⭐ From Fragmented Data to Actionable Insights

**Collect → Transform → Analyze → Evaluate → Visualize → Decide**

**AI-Powered | Automated | Intelligent | Business-Focused**

If you find this project interesting, consider giving the repository a ⭐.

**Developed with collaboration, curiosity and continuous learning by Team MarketLogic.**

</div>

