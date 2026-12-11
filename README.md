# E-Commerce Product Price and Demand Intelligence System

A data engineering and machine learning system that ingests product catalog metrics, stores historical pricing snapshots in SQLite, computes statistical features, and serves buying recommendations through a FastAPI service and a Streamlit dashboard.

## System Architecture

```text
DummyJSON REST API
        |
        v
HTTP Ingestion Pipeline (Notebook)
        |
        v
SQLite Database (ecommerce_price_intelligence.db)
  |-- products (static catalog metadata)
  |-- price_history (chronological price, rating, and availability ledger)
        |
        +-------------------------------+
        |                               |
        v                               v
FastAPI Service (Port 8000)     Streamlit Dashboard (Port 8501)
