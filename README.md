# EnergyPulse: MENA Climate & Energy Intelligence Lakehouse

![EnergyPulse Architecture](energypulse_architecture.png)

## 🚀 Project Overview

**EnergyPulse** is an enterprise-grade Data Lakehouse designed to process, analyze, and serve near-real-time climate and energy market data for the MENA region. 

This platform leverages a **Modern Micro-Batch Architecture** to deliver high-frequency insights with low latency while maintaining the governance and ACID compliance of a warehouse through the use of Open Table Formats.

### 💡 The Value Proposition
This project solves a critical "Energy Intelligence" gap by unifying disparate data sources:
*   **Grid Load:** Historical generation data from [Ember](https://ember-energy.org/data/yearly-electricity-data/) (Batch).
*   **Renewables:** Solar irradiance & PV nowcasts from [Solcast](https://docs.solcast.com.au/) (NRT).
*   **Environmental:** Global air quality data from [OpenAQ](https://docs.openaq.org/about/about) and weather data from [Open-Meteo](https://open-meteo.com/) (NRT).
*   **Economics:** Forex rates from [ExchangeRate.host](https://exchangerate.host/documentation) for energy trading analysis (NRT).

---

## 🏗️ Architecture & Tech Stack

The platform is built on **Micro-Batching principles**, striking a balance between operational simplicity and low-latency data availability using a robust **Iceberg-based Storage Layer**.

| Component | Technology | Why this choice? |
| :--- | :--- | :--- |
| **Orchestration** | **Apache Airflow** | The "Brain" of the pipeline. Manages high-frequency ingestion DAGs, dbt transformations, and backfills. |
| **Ingestion** | **Python (Requests/Pandas)** | Modular collectors poll APIs and land data as Parquet files in the landing zone. |
| **Storage Layer** | **Apache Iceberg** (S3/GCS) | **Vendor Neutrality.** Data lives in open formats with full ACID support, enabling time travel and schema evolution. |
| **Compute Engine** | **Google BigQuery** | Serverless SQL analysis on top of Iceberg. Handles heavy lifting for the Silver/Gold layers. |
| **Transformation** | **dbt (data build tool)** | Implements incremental materialization to process new batches efficiently with full testing and version control. |
| **Infrastructure** | **Terraform** | Full Infrastructure-as-Code (IaC) for reproducible and scalable cloud resources. |

---

## 🔄 Data Flow

1.  **Ingestion**: 
    *   **Airflow** triggers Python **Collectors** every 15-30 minutes.
    *   Data is fetched from APIs, normalized, and written to the **Immutable Landing Zone** (S3/GCS) as Parquet.
2.  **Storage (Bronze)**:
    *   New batches are appended to **Apache Iceberg** tables, ensuring transactional integrity.
3.  **Warehousing**:
    *   **BigQuery** queries the Iceberg tables directly via external table definitions.
    *   **dbt** performs incremental transformations to create **Silver** (Cleaned) and **Gold** (Aggregated KPIs) layers.
4.  **Serving**:
    *   BI Tools (Looker/Superset) query the Gold layer for near-real-time dashboards.

---

## 🛠️ Key Features for Production Readiness

*   **Incremental Processing**: dbt only transforms the latest data batch, minimizing compute costs and latency.
*   **Immutable Landing Zone**: All raw data is preserved before processing, allowing for 100% replayability in case of failure.
*   **Schema Evolution**: Apache Iceberg handles column changes seamlessly without requiring full table rewrites.
*   **Cost Efficiency**: Uses serverless compute (Airflow/BigQuery) so you only pay for what you use during batch cycles.

## 🚀 Getting Started

### Prerequisites
*   Python 3.10+
*   Cloud Provider Account (GCP preferred)
*   Terraform
*   Docker (for running Airflow locally)

<!-- ### Quick Start
```bash
# 1. Clone the repository
git clone https://github.com/yourusername/energypulse.git

# 2. Infra Setup
cd terraform
terraform init && terraform apply

# 3. Start Airflow
docker-compose up -d

# 4. Trigger Ingestion
airflow dags trigger energy_pulse_ingestion
``` -->

---
