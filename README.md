
<div align="center">

# 🚀 MarketLogic Analytics

### AI-Powered Business Intelligence & Multi-Agent Workflow Automation

**Transforming Data into Insights | Empowering Smarter Business Decisions**

![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Generative AI](https://img.shields.io/badge/Generative_AI-Multi_Agent-8B5CF6?style=for-the-badge)
![Supabase](https://img.shields.io/badge/Supabase-Database-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Lovable](https://img.shields.io/badge/Lovable-AI_Dashboard-FF4785?style=for-the-badge)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-Data_Management-34A853?style=for-the-badge&logo=googlesheets&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Data_Processing-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Groq](https://img.shields.io/badge/Groq-AI_Inference-F55036?style=for-the-badge)
![Gmail](https://img.shields.io/badge/Gmail-Automated_Reporting-EA4335?style=for-the-badge&logo=gmail&logoColor=white)

</div>

---

## 📌 Project Overview

**MarketLogic Analytics** is an AI-powered business intelligence and workflow automation project designed to transform fragmented retail, marketing, customer, and inventory data into consolidated, actionable business insights.

The solution integrates six business data sources, JavaScript-based data processing, specialized AI agents, automated executive reporting, centralized database storage, and an interactive analytics dashboard.

The project demonstrates how Business Analysis, Data Analytics, Generative AI, and Workflow Automation can work together to support informed business decisions.

| Project Attribute | Details |
|---|---|
| Project Name | MarketLogic Analytics |
| Industry | Beauty, Cosmetics & E-commerce |
| Business Platforms | Nykaa and Purplle |
| Project Type | Generative AI & Workflow Automation |
| Architecture | Multi-Agent AI System |
| Automation Platform | n8n |
| Database | Supabase |
| Dashboard | Lovable |
| AI Model Integration | Groq |
| Reporting | Google Sheets & Gmail |
| Target Users | Business Analysts, Marketing Teams, Inventory Teams and Leadership |

---

## 🎯 Business Problem

Retail and e-commerce businesses generate large volumes of data across multiple platforms and business functions.

However, pricing information, customer reviews, website analytics, social media engagement, advertising performance, and inventory data are often maintained separately.

This fragmented approach creates several business challenges:

- Data scattered across multiple sources.
- Time-consuming manual data consolidation.
- Limited visibility into overall business performance.
- Difficulty identifying relationships between business functions.
- Delayed identification of inventory and marketing risks.
- Inconsistent reporting across departments.
- Limited access to consolidated business recommendations.
- Increased dependency on manual analysis.

### Key Business Question

> How can businesses transform disconnected data into a unified intelligence system that identifies risks, opportunities, and actionable recommendations?

---

## 💡 Proposed Solution

MarketLogic Analytics addresses these challenges through an integrated AI-powered workflow that combines:

- Automated data collection and normalization.
- Multi-source data consolidation.
- Specialized AI-driven business analysis.
- Cross-functional evaluation of business insights.
- Automated executive report generation.
- Centralized database storage.
- Interactive business intelligence visualization.

The objective is not simply to automate reporting, but to convert business data into meaningful insights that support decision-making.

---

## 🎯 Project Objectives

- Consolidate six business data sources into one workflow.
- Reduce dependency on manual data preparation.
- Analyze pricing and customer feedback.
- Evaluate website traffic and social media engagement.
- Monitor inventory availability and advertising performance.
- Identify business risks and growth opportunities.
- Generate actionable AI-powered recommendations.
- Automate executive-level business reporting.
- Establish centralized storage using Supabase.
- Provide consolidated business visibility through Lovable.

---

## 📊 Business Data Sources

The workflow processes six key business datasets.

| Data Source | Business Focus | Analysis Objective |
|---|---|---|
| Pricing Data | Product Pricing | Compare pricing across platforms and identify pricing opportunities |
| Customer Reviews | Customer Experience | Analyze ratings, feedback and customer sentiment |
| Google Analytics 4 | Website Performance | Evaluate traffic, sessions, engagement and conversions |
| Instagram Reels | Social Media | Analyze content engagement and audience behavior |
| Meta Ads | Digital Marketing | Evaluate campaign performance, advertising spend and ROAS |
| Inventory | Stock Management | Monitor stock availability and inventory-related risks |

These datasets provide a cross-functional view of retail and e-commerce performance.

---

## ⚙️ End-to-End n8n Workflow

The complete workflow integrates data collection, normalization, consolidation, multi-agent AI analysis, executive reporting, and dashboard integration.

![MarketLogic Analytics n8n Workflow](Market_Logic%20N8N%20Workflow.webp)

---

## 🏗️ Solution Architecture

```mermaid
flowchart TD

    T["Manual Trigger"]

    T --> P["Pricing Data"]
    T --> R["Customer Reviews"]
    T --> G["Google Analytics 4"]
    T --> I["Instagram Reels"]
    T --> M["Meta Ads"]
    T --> S["Inventory Data"]

    P --> N1["Data Normalization"]
    R --> N1

    G --> N2["Data Normalization"]
    I --> N2

    M --> N3["Data Normalization"]
    S --> N3

    N1 --> A["Pricing and Reviews Merge"]
    N2 --> B["GA4 and Reels Merge"]
    N3 --> C["Meta Ads and Inventory Merge"]

    A --> GS1["Google Sheets"]
    B --> GS2["Google Sheets"]
    C --> GS3["Google Sheets"]

    GS1 --> D["Consolidated Data"]
    GS2 --> D
    GS3 --> D

    D --> GS4["Consolidated Google Sheets"]
    GS4 --> J["JavaScript Processing"]

    J --> MA["Master AI Coordinator"]
    MA --> JS["AI Output Processing"]

    JS --> AA["Agent A: Pricing and Reviews"]
    JS --> AB["Agent B: Behavior and Engagement"]
    JS --> AC["Agent C: Inventory and Ads"]

    AA --> MERGE["Merge All Agent Outputs"]
    AB --> MERGE
    AC --> MERGE

    MERGE --> E["Evaluation AI"]
    E --> EC["Evaluation Code"]

    EC --> REPORT["Google Sheets Executive Report"]
    EC --> MAIL["Gmail Automated Report"]

    REPORT --> HTTP["HTTP Request"]
    HTTP --> DB["Supabase Database"]
    DB --> L["Lovable Dashboard"]
```

---

## 🔄 Workflow Breakdown

### 1️⃣ Data Collection

The workflow begins with a manual trigger that retrieves business data from six Google Sheets sources.

Each source represents a different business function, enabling cross-functional analysis within a single workflow.

### 2️⃣ Data Normalization

JavaScript Code nodes prepare the individual datasets before consolidation.

Key processing activities include:

- Standardizing data structures.
- Formatting input values.
- Organizing relevant business fields.
- Preparing datasets for merging.
- Maintaining consistency across data sources.

### 3️⃣ Business Data Consolidation

The six datasets are organized into three business-focused groups.

| Business Group | Combined Data |
|---|---|
| Pricing & Customer Experience | Pricing + Customer Reviews |
| Customer Behavior & Engagement | GA4 + Instagram Reels |
| Inventory & Marketing Performance | Meta Ads + Inventory |

The individual groups are subsequently consolidated into a unified business dataset.

### 4️⃣ Intermediate Google Sheets Reporting

Google Sheets nodes store intermediate and consolidated datasets.

This supports:

- Data visibility.
- Structured reporting.
- Review of processed information.
- Traceability across workflow stages.

### 5️⃣ Master AI Coordinator

The Master AI Coordinator processes the consolidated business information and prepares it for specialized AI analysis.

Its role is to provide structured business context to the three AI agents.

### 6️⃣ Specialized AI Agents

Three dedicated AI agents analyze different business functions.

Each agent focuses on a specific business domain, allowing the workflow to generate more targeted insights.

### 7️⃣ Merge All Agent Outputs

The outputs generated by Agent A, Agent B, and Agent C are combined through a Merge node.

The unified output is then passed to Evaluation AI for cross-functional business analysis.

### 8️⃣ Evaluation AI

Evaluation AI synthesizes the merged agent outputs and generates a consolidated executive business report.

It identifies:

- Key business insights.
- Cross-functional relationships.
- Potential business risks.
- Growth opportunities.
- Actionable recommendations.

### 9️⃣ Evaluation Code

The Evaluation Code node processes and structures the AI-generated report for downstream reporting and database integration.

### 🔟 Automated Reporting and Integration

The final report is directed to:

- Google Sheets for structured reporting.
- Gmail for automated report delivery.
- Supabase through an HTTP Request node for centralized storage.
- Lovable for business intelligence visualization.

---

## 🤖 Multi-Agent AI Architecture

The project uses a specialized multi-agent approach rather than relying on a single AI agent for every business function.

### 🧠 Master AI Coordinator

**Role:** Business Data Coordinator

- Processes consolidated business information.
- Prepares context for specialized analysis.
- Supports coordination across business functions.
- Passes structured information to downstream agents.

---

### 💰 Agent A — Pricing & Customer Reviews Analyst

**Input:** Pricing Data + Customer Reviews

**Business Responsibilities:**

- Analyze product pricing across platforms.
- Evaluate customer ratings and feedback.
- Identify pricing-related opportunities.
- Examine relationships between pricing and customer sentiment.
- Highlight customer experience concerns.
- Recommend pricing and customer experience improvements.

**Expected Business Value:**

Improved pricing visibility, customer understanding, and identification of competitive opportunities.

---

### 📱 Agent B — Customer Behavior & Engagement Analyst

**Input:** Google Analytics 4 + Instagram Reels

**Business Responsibilities:**

- Analyze website traffic and user behavior.
- Evaluate sessions and engagement metrics.
- Identify conversion-related opportunities.
- Assess Instagram Reels performance.
- Examine relationships between social engagement and website activity.
- Recommend customer engagement improvements.

**Expected Business Value:**

Better understanding of customer behavior, digital engagement, and potential conversion opportunities.

---

### 📦 Agent C — Inventory & Advertising Analyst

**Input:** Inventory Data + Meta Ads

**Business Responsibilities:**

- Evaluate inventory levels and stock availability.
- Identify low-stock and out-of-stock risks.
- Analyze advertising campaign performance.
- Evaluate advertising spend and ROAS.
- Identify inventory constraints affecting marketing performance.
- Recommend inventory planning and advertising optimization actions.

**Expected Business Value:**

Better alignment between inventory availability, advertising investment, and business demand.

---

### 🔍 Evaluation AI — Executive Report Generator

**Input:** Combined Outputs of Agent A, Agent B and Agent C

Evaluation AI acts as the final business intelligence layer.

Its responsibilities include:

- Combining insights from all three AI agents.
- Identifying relationships across business functions.
- Consolidating important business findings.
- Highlighting potential risks and opportunities.
- Generating actionable recommendations.
- Creating a unified executive business report.

| Executive Report Component | Purpose |
|---|---|
| Executive Summary | Consolidated business performance overview |
| Top Insights | Important findings from specialized agents |
| Recommendations | Suggested business improvement actions |
| Risks | Potential operational and business concerns |
| Opportunities | Potential areas for growth and optimization |

AI-generated findings require business validation before implementation.

---

## 📧 Automated Business Reporting

The workflow uses Google Sheets and Gmail to distribute structured business information.

### Google Sheets

- Stores intermediate business datasets.
- Maintains consolidated information.
- Records final executive reports.
- Supports review and historical analysis.

### Gmail

- Delivers executive business reports.
- Shares key findings and recommendations.
- Supports timely stakeholder communication.
- Reduces manual report distribution effort.

---

## 🗄️ Supabase — Centralized Database

Supabase serves as the centralized database layer in the proposed end-to-end architecture.

The HTTP Request node transfers the processed executive report from n8n to Supabase using its REST API.

### Database Structure

**Table Name:** `marketlogic_dashboard`

| Column Name | Data Type | Purpose |
|---|---|---|
| id | int8 | Unique record identifier |
| created_at | timestamptz | Record creation timestamp |
| Workflow_name | text | Workflow identification |
| report_type | text | Report classification |
| ai_summary | text | AI-generated executive summary |
| full_report | jsonb | Complete structured report |

The JSONB data type provides flexibility to store structured report information without creating separate database columns for every new AI-generated field.

### Role of Supabase

- Centralized business report storage.
- Structured and flexible data management.
- API-based integration with n8n.
- Historical report availability.
- Backend data source for the Lovable dashboard.
- Foundation for future analytics expansion.

Production implementation requires appropriate authentication, Row Level Security policies, and database access controls.

---

## 📈 Lovable — Business Intelligence Dashboard

Lovable serves as the business-facing visualization layer of MarketLogic Analytics.

The dashboard is designed to convert stored business information into an interactive and user-friendly interface for decision-makers.

### Dashboard Capabilities

| Dashboard Module | Business Purpose |
|---|---|
| Executive Overview | Consolidated business performance |
| Business KPIs | Monitor key performance indicators |
| Pricing Intelligence | Compare pricing across retail platforms |
| Customer Reviews | Analyze customer ratings and sentiment |
| Google Analytics | Monitor website traffic and engagement |
| Instagram Reels | Evaluate social media performance |
| Meta Ads | Analyze campaign performance and ROAS |
| Inventory | Monitor stock availability and inventory risks |
| Workflow Monitor | Provide visibility into workflow status |
| AI Insights | Display executive insights and recommendations |

### Key Performance Indicators

The dashboard design includes metrics such as:

- Total Revenue
- Total Orders
- Total Products
- Average Order Value
- Conversion Rate
- Website Sessions
- Total Inventory
- Average ROAS
- Customer Satisfaction
- Customer Sentiment
- Social Media Engagement

### Business Command Center

The dashboard is intended to provide leadership with a consolidated view of:

- Business performance.
- Pricing opportunities.
- Marketing effectiveness.
- Customer experience.
- Inventory risks.
- AI-generated recommendations.

Live KPI visualization depends on successful database connectivity, structured metric availability, and dashboard data mapping.

---

## 🔗 System Integration

The project combines automation, AI analysis, reporting, database management, and visualization within one architecture.

| Technology | Integration Role |
|---|---|
| Google Sheets | Business data input and report storage |
| n8n | End-to-end workflow orchestration |
| JavaScript | Data normalization and output processing |
| Groq | AI model inference |
| AI Agents | Specialized business analysis |
| Merge Nodes | Data and AI output consolidation |
| HTTP Request | REST API-based data transfer |
| Supabase | Centralized database |
| Lovable | Interactive business dashboard |
| Gmail | Automated report delivery |

### End-to-End Data Journey

**Data Collection → Data Normalization → Data Consolidation → Master AI Coordinator → Specialized AI Agents → Evaluation AI → Executive Reporting → Supabase → Lovable Dashboard**

---

## 📋 Business Analysis Framework — 5P

### 1. Problem

Business data is distributed across multiple platforms and departments, making consolidated analysis difficult.

### 2. Pain

Manual consolidation, fragmented reporting, delayed insights, and limited cross-functional visibility affect decision-making.

### 3. Priorities

- Data consistency.
- Automated reporting.
- Cross-functional analysis.
- Business risk identification.
- Actionable recommendations.
- Centralized business visibility.

### 4. Proposal

Develop an AI-powered multi-agent workflow that consolidates business data, generates executive insights, automates reporting, and supports dashboard visualization.

### 5. Proof

The project demonstrates:

- Six-source data integration architecture.
- JavaScript-based data processing.
- Three specialized AI agents.
- Consolidated Evaluation AI reporting.
- Google Sheets and Gmail reporting workflows.
- Supabase database structure.
- Lovable dashboard design.

Quantitative business benefits and production-level performance require further testing and validation.

---

## 📈 Expected Business Impact

| Business Area | Expected Benefit |
|---|---|
| Operational Efficiency | Reduced manual data consolidation and reporting effort |
| Business Intelligence | Consolidated visibility across business functions |
| Pricing Strategy | Identification of pricing improvement opportunities |
| Customer Experience | Better understanding of customer feedback |
| Marketing Performance | Improved visibility into advertising effectiveness |
| Inventory Management | Earlier identification of potential stock risks |
| Stakeholder Reporting | More consistent executive communication |
| Decision-Making | Actionable, cross-functional business recommendations |
| Scalability | Foundation for integrating additional data sources |

The project demonstrates potential business value rather than claiming measured production savings or revenue improvements.

---

## 👥 Target Users

| User Group | Business Value |
|---|---|
| Business Analysts | Consolidated data and cross-functional insights |
| Data Analysts | Structured datasets and performance analysis |
| Marketing Teams | Campaign and engagement visibility |
| Inventory Teams | Stock monitoring and risk identification |
| E-commerce Managers | Pricing and platform performance insights |
| Business Leadership | Executive reporting and strategic recommendations |

---

## 👩‍💻 My Individual Contribution

As part of the MarketLogic Analytics collaborative project, my contribution focused on business intelligence, workflow integration, database management, and dashboard development.

Key contribution areas included:

- Understanding business reporting requirements.
- Supporting cross-functional business analysis.
- Working with the consolidated executive report.
- Configuring HTTP Request-based integration in n8n.
- Creating the Supabase database table structure.
- Working on API connectivity between n8n and Supabase.
- Developing the Lovable dashboard interface.
- Defining business KPIs and dashboard requirements.
- Supporting the visualization of AI-generated business insights.
- Troubleshooting database and workflow integration issues.
- Presenting the business value of Supabase and Lovable integration.

This project provided practical experience in combining business analysis with Generative AI, workflow automation, database integration, and business intelligence.

---

## 🛠️ Tools & Technologies

<div align="center">

| Technology | Application |
|---|---|
| **n8n** | Workflow Automation |
| **Generative AI** | Business Intelligence |
| **Groq** | AI Model Integration |
| **JavaScript** | Data Transformation |
| **Google Sheets** | Data Management |
| **Supabase** | PostgreSQL Database |
| **REST API** | System Integration |
| **JSON / JSONB** | Structured Data Storage |
| **Lovable** | Dashboard Development |
| **Gmail** | Automated Reporting |
| **GitHub** | Project Documentation |

</div>

---

## 🎓 Skills Demonstrated

### Business Analysis

- Business Problem Identification
- Requirement Analysis
- Business Process Understanding
- KPI Identification
- Cross-functional Business Analysis
- Executive Reporting
- Business Recommendation Development

### Data Analytics

- Data Consolidation
- Data Normalization
- Data Transformation
- Customer Sentiment Analysis
- Pricing Analysis
- Marketing Performance Analysis
- Inventory Analysis
- Dashboard Design

### Generative AI

- Multi-Agent AI Architecture
- AI Agent Configuration
- Prompt Engineering
- AI Output Evaluation
- Structured Report Generation
- AI-powered Business Insights

### Workflow Automation & Integration

- n8n Workflow Development
- JavaScript Code Nodes
- Merge Nodes
- HTTP Request Nodes
- REST API Integration
- Supabase Database Management
- JSON and JSONB Data Handling
- Automated Email Reporting
- Dashboard Integration

---

## 🚧 Challenges & Limitations

The project highlights several practical challenges associated with AI-powered business automation.

- Maintaining consistency across multiple data sources.
- Handling different data structures and formats.
- Managing AI-generated output quality.
- Resolving API authentication and schema-related issues.
- Mapping database fields to dashboard components.
- Managing platform usage and AI credit limitations.
- Ensuring business recommendations are supported by source data.
- Implementing appropriate database security and access controls.

The dashboard's complete live integration and production readiness require further validation.

AI-generated recommendations should support human decision-making rather than replace business judgment.

---

## 🔮 Future Enhancements

- Integrate direct business platform APIs.
- Implement scheduled workflow execution.
- Introduce webhook-based event triggering.
- Enhance automated data validation.
- Add structured KPI storage for dashboard calculations.
- Implement historical performance tracking.
- Introduce automated business risk alerts.
- Improve AI output validation.
- Enable role-based dashboard access.
- Implement database security policies.
- Enhance real-time dashboard synchronization.
- Introduce predictive business analytics.
- Add human approval for critical business recommendations.

---

## 📂 Repository Structure

```text
MarketLogic-Analytics-AI-Automation/
│
├── README.md
└── Market_Logic N8N Workflow.webp
```

---

## 📌 Project Documentation Note

This repository showcases the MarketLogic Analytics project through its business problem, solution architecture, n8n workflow visualization, multi-agent AI design, reporting approach, database integration, and dashboard concept.

The executable n8n workflow JSON, original datasets, API credentials, and additional supporting files are not currently included.

This repository is intended for portfolio, learning, and project demonstration purposes.

---

## 🔐 Data Privacy & Security

- API credentials are not included in this repository.
- Confidential business information should not be publicly shared.
- AI-generated insights require appropriate validation.
- Production deployment requires secure authentication and database access controls.

---

## 🌟 Key Learnings

This project strengthened my understanding of how Business Analysis, Data Analytics, Generative AI, and Workflow Automation can be combined to solve cross-functional business problems.

The most important learning was that successful AI solutions begin with understanding the business problem, not simply selecting the technology.

Technology enables automation, but business context, data quality, and human judgment determine the effectiveness of the solution.

---

## 🤝 Collaboration

MarketLogic Analytics is a collaborative Generative AI project combining business analysis, data processing, AI-driven insights, workflow automation, and dashboard development.

The project reflects the importance of teamwork, knowledge sharing, and cross-functional collaboration in building integrated business solutions.

---

<div align="center">

## 👩‍💻 Chetana Singh

**Business Analyst | Data Analytics | Generative AI | Workflow Automation**

[![GitHub](https://img.shields.io/badge/GitHub-Csingh2888-181717?style=for-the-badge&logo=github)](https://github.com/Csingh2888)

---

### 💡 From Fragmented Data to Unified Business Intelligence

**Business Understanding + Data Analytics + Generative AI + Automation**

⭐ If you find this project interesting, consider starring this repository.

</div>
