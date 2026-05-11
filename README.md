# Location Intelligence ADK Agent

An AI-powered location intelligence agent built using Google ADK, BigQuery MCP, and Google Maps MCP. This project demonstrates how AI agents can combine enterprise analytics with real-world geospatial insights to support smart business decisions.

---

## Project Overview

[![Google Cloud](https://img.shields.io/badge/Blog-4285F4?style=for-the-badge&logo=google-cloud&logoColor=white)](https://cloud.google.com/blog/products/ai-machine-learning/announcing-official-mcp-support-for-google-services)
[![Codelab](https://img.shields.io/badge/Codelab-58A55d.svg?style=for-the-badge&logo=devbox&logoColor=white)](https://codelabs.developers.google.com/adk-mcp-bigquery-maps#0)


This project showcases an intelligent bakery expansion assistant that helps identify the best location for launching a premium bakery in Los Angeles.

The agent combines:

- **BigQuery MCP** for market analytics and forecasting
- **Google Maps MCP** for location intelligence and nearby business analysis
- **Google ADK** for orchestrating AI workflows and tool calling

The system can analyze:

- Foot traffic patterns
- Demographics
- Competitor pricing
- Revenue forecasting
- Nearby business ecosystems
- Logistics and drive-time validation

---

## Features

- AI-powered business location recommendations
- BigQuery integration using remote MCP servers
- Google Maps integration for real-world validation
- Premium pricing analysis
- Sales forecasting
- Demographic and market intelligence
- Interactive ADK web interface

---
### Architecture Diagram

![Architecture Diagram](architecture_diagram.png)

The diagram above illustrates the flow of information in this demo. The Agent, powered by Gemini 3 Pro Preview, orchestrates requests between the user and Google Cloud services. It uses a remote (Google hosted) MCP server to securely access BigQuery for demographic and sales data, and Google Maps APIs for real-world location analysis and validation.

---

## Repository Structure

```text
Location-Intelligence-ADK-Agent/
├── data/
│   ├── demographics.csv
│   ├── bakery_prices.csv
│   ├── sales_history_weekly.csv
│   └── foot_traffic.csv
│
├── adk_agent/
│   └── mcp_bakery_app/
│       ├── agent.py
│       └── tools.py
│
├── setup/
│   ├── setup_bigquery.sh
│   └── setup_env.sh
│
├── cleanup/
│   └── cleanup_env.sh
│
└── README.md
```

---

## Tech Stack

- Python
- Google ADK
- BigQuery MCP
- Google Maps MCP
- Gemini Models
- Google Cloud Platform

---

## Setup Instructions

### 1. Clone Repository

```bash
git clone https://github.com/google/mcp.git
cd mcp/examples/launchmybakery
```

---

### 2. Authenticate Google Cloud

```bash
gcloud config set project YOUR_PROJECT_ID
gcloud auth application-default login
```

---

### 3. Configure Environment

```bash
chmod +x setup/setup_env.sh
./setup/setup_env.sh
```

This script:

- Enables required APIs
- Creates Maps API Key
- Configures environment variables

---

### 4. Setup BigQuery Resources

```bash
chmod +x setup/setup_bigquery.sh
./setup/setup_bigquery.sh
```

This automatically:

- Creates BigQuery datasets
- Uploads CSV files
- Loads tables into BigQuery

---

### 5. Create Virtual Environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install dependencies:

```bash
pip install google-adk==1.28.0
```

---

### 6. Run ADK Agent

```bash
cd adk_agent/
adk web --allow_origins 'regex:https://.*\.cloudshell\.dev'
```

Open the generated browser link to interact with the AI agent.

---

## Example Prompts

- Find the best zip code in Los Angeles for a premium bakery.
- Analyze bakery competition in Santa Monica.
- Forecast sourdough loaf sales for December 2025.
- Find nearby specialty coffee shops for partnership opportunities.
- Validate drive time to Restaurant Depot for logistics.

---

## Data Intelligence

| Dataset | Purpose |
|---|---|
| `foot_traffic` | Identify high-activity neighborhoods |
| `demographics` | Analyze local population and customer potential |
| `bakery_prices` | Compare competitor pricing |
| `sales_history` | Forecast future revenue and demand |

---

## Cleanup Resources

To avoid unnecessary cloud charges:

```bash
chmod +x cleanup/cleanup_env.sh
./cleanup/cleanup_env.sh
```

---

## Use Case

This project demonstrates how AI agents can combine:

- Enterprise data analytics
- Geospatial intelligence
- Predictive forecasting
- Real-world business validation

to support strategic business expansion decisions.

---

## References

- Google Cloud: https://cloud.google.com/
- Google ADK: https://google.github.io/adk-docs/
- BigQuery: https://cloud.google.com/bigquery
- Google Maps Platform: https://mapsplatform.google.com/
