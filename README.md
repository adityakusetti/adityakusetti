# Hi, I'm Aditya Kusetti 👋

**MS Data Analytics Engineering @ Northeastern University** (expected Dec 2027)
I build data pipelines people can trust, and AI tools that are measured before they're trusted.

🔎 **Open to Spring 2027 co-ops (January to August)** in data engineering, analytics engineering and AI engineering.

---

## 🚀 Featured Projects

### 🚲 Bluebikes Live Analytics Platform
Batch and micro-batch pipelines for Boston's bike-share system.
- Collects live status for about **630 stations every 5 minutes**, plus **11.9M historical trips** in BigQuery
- **8 dbt models with 21 data tests**, incremental fact table partitioned by date and clustered by station
- Freshness monitoring with Grafana alerts that caught a **6.8-day** and a **3.8-day** data outage
- LightGBM demand forecast that cuts error **19.9%** vs a seasonal baseline
- Served through FastAPI on Cloud Run, Tableau Public and Streamlit

**Stack:** Python · SQL · dbt · BigQuery · PostgreSQL · FastAPI · Grafana · Streamlit
🔗 [Live App](https://bluebikes-live.streamlit.app) <!-- add: · [Code](https://github.com/adityakusetti/YOUR-BLUEBIKES-REPO) -->

### 🧪 Grainline: AI-Assisted Review for Data Changes
Checks SQL and data-pipeline changes before they reach dashboards.
- Reruns changed SQL on sample data to flag dropped rows, duplicate keys and changed numbers
- Benchmark of planted problems over 3 runs: **rules + LLM caught 94% (34 of 36)** vs 75% for the LLM alone
- LLM findings are advisory, so only rule checks can block a merge
- Runs in GitHub Actions with **26 unit tests** plus secret and personal-data scans

**Stack:** Python · SQL · Groq · GitHub Actions · Streamlit
🔗 [Code](https://github.com/adityakusetti/Grainline) · [Live App](https://grainline-ai.streamlit.app)

### 🔍 AI-Powered Job & Co-op Finder
Multi-API ingestion with search and a cited AI assistant.
- Merges job APIs with different schemas into one MongoDB Atlas collection on an Airflow schedule
- Idempotent upserts, so reruns never create duplicates
- Semantic search reached **nDCG@10 of 0.72** vs 0.52 for a BM25 ranker written from scratch, on 15 labeled queries
- RAG assistant that answers with numbered citations

**Stack:** Python · Airflow · MongoDB Atlas · Hugging Face · Groq · Streamlit
🔗 [Live App](https://jobfinder-search.streamlit.app) <!-- add: · [Code](https://github.com/adityakusetti/YOUR-JOBFINDER-REPO) -->

### 🤖 Bluebikes Ops Agent
An AI agent that answers plain-language questions about station data through a read-only MCP server with 5 tools. A prompt injection planted in the data partly fooled the model, and a SQL guard backed by 22 tests blocked it.
<!-- add the repo link here once it's public -->

---

## 🛠️ Tech Stack

**Languages:** Python · SQL · JavaScript · R · Go
**Data:** dbt · BigQuery · Snowflake · PostgreSQL · MongoDB Atlas · Airflow
**AI:** LLM APIs · AI Agents · MCP · RAG · Claude Code · Cursor
**Tools:** Docker · GitHub Actions · FastAPI · Tableau · Grafana · Streamlit
**Certified:** Microsoft Azure Data Fundamentals (DP-900)

---

## 📫 Connect

[LinkedIn](https://linkedin.com/in/adityakusetti) · [Email](mailto:kusetti.a@northeastern.edu)
