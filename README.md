# Europe Energy Pulse

An end-to-end Databricks lakehouse project analyzing Europe’s electricity generation mix and day-ahead electricity prices using data from the ENTSO-E Transparency Platform.

## Project Goal

The project explores how electricity generation from renewable energy sources relates to day-ahead electricity prices across European bidding zones.

It demonstrates a complete data workflow from API ingestion and data transformation to automated pipelines, monitoring, AI-generated insights, and a publicly deployed Streamlit application.

## Planned Architecture

```text
ENTSO-E API
    ↓
Bronze Delta Tables
    ↓
Silver Data Cleaning and Validation
    ↓
Gold Analytics Tables
    ↓
Databricks Multi-Task Job
    ↓
Public Streamlit Application
    ↓
n8n AI Insight Agent
```

## Planned Features

* ENTSO-E API ingestion for generation and day-ahead price data
* Bronze, Silver, and Gold lakehouse architecture
* XML parsing and data cleaning with PySpark
* Automated data-quality checks
* Pipeline logging and monitoring
* Hourly electricity-mix and price analysis
* Public Streamlit dashboard
* AI-generated daily energy insights
* GitHub documentation and version control

## Technology Stack

* Databricks
* Apache Spark and PySpark
* Delta Lake
* SQL
* Python
* Streamlit
* n8n
* GitHub

## Project Status

Phase 0: Repository and API setup in progress.
