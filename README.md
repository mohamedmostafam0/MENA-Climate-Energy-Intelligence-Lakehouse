# EnergyPulse: MENA Climate & Energy Intelligence Lakehouse

![EnergyPulse Architecture](energypulse_architecture.png)

## 🚀 Project Overview

**EnergyPulse** is an enterprise-grade Data Lakehouse designed to process, analyze, and serve real-time climate and energy market data for the MENA region. 

Unlike traditional warehouses that struggle with latency, or pure data lakes that become swamps, this platform leverages a **Modern Streaming Architecture** to deliver insights with sub-second latency while maintaining the governance and ACID compliance of a warehouse.

### 💡 The Value Proposition
This project solves a critical "Energy Intelligence" gap by unifying disparate data sources:
*   **Grid Load:** Historical generation data from [Ember](https://ember-energy.org/data/yearly-electricity-data/) (Batch).
*   **Renewables:** Solar irradiance & PV nowcasts from [Solcast](https://docs.solcast.com.au/) (Streaming).
*   **Environmental:** Global air quality data from [OpenAQ](https://docs.openaq.org/about/about) and weather data from [Open-Meteo](https://open-meteo.com/) (Real-time).
*   **Economics:** Forex rates from [ExchangeRate.host](https://exchangerate.host/documentation) for energy trading analysis (Real-time).

---

## 🏗️ Architecture & Tech Stack

This platform is built on the **Kappa Architecture** principles (treating batch as a special case of streaming) with a robust **Iceberg-based Storage Layer**.

| Component | Technology | Why this choice? |
| :--- | :--- | :--- |
| **Streaming Backbone** | **Apache Kafka** + **Apache Flink** | Decouples producers from consumers. Flink handles stateful event-time processing (watermarks, windowing) that Lambda implementation cannot. |
| **Storage Layer** | **Apache Iceberg** (S3) | **Vendor Neutrality.** Data lives in open formats (Parquet) with full ACID support, accessible by any engine (Spark, Trino, BigQuery). |
| **Compute Engine** | **Google BigQuery** | Serverless, high-performance SQL analysis on top of Iceberg external tables. Zero operational overhead for the warehouse layer. |
| **Orchestration** | **Apache Airflow** | Manages backfills, dbt runs, and batch ingestions as DAGs. |
| **Transformation** | **dbt (data build tool)** | Brings software engineering practices (testing, version control, CI/CD) to SQL transformations. |
| **Infrastructure** | **Terraform** | Full Infrastructure-as-Code (IaC) for reproducible disaster recovery. |

---

## 🔄 Data Flow

1.  **Ingestion**: 
    *   Python **Collectors** poll APIs and publish normalized events to **Kafka**.
    *   Batch files are processed by a **Batch Loader** and funneled into the same pipeline.
2.  **Processing**:
    *   **Flink** consumes Kafka topics, performs stateful deduplication, and writes to **Apache Iceberg** tables in S3 (Bronze Layer).
3.  **Warehousing**:
    *   **BigQuery** mounts the Iceberg tables as external tables.
    *   **dbt** transforms raw data into **Silver** (Cleaned) and **Gold** (Aggregated KPIs) layers.
4.  **Serving**:
    *   BI Tools (Superset/Looker) query the Gold layer for dashboards.
    *   Operational APIs serve real-time metrics.

---

## 🛠️ Key Features for Production Readiness

*   **Immutable Landing Zone**: All raw data is preserved in S3 before processing (Replayability).
*   **Dead Letter Queues (DLQ)**: Bad data is isolated, never dropped, ensuring 100% data auditability.
*   **Data Contracts**: Schema validation at the Kafka entry point prevents downstream breakage.
*   **Cost Optimization**: Leveraging Iceberg for storage allows BigQuery to query only what is needed, avoiding expensive streaming insert costs.

## 🚀 Getting Started

### Prerequisites
*   Docker & Docker Compose
*   Python 3.10+
*   Terraform
*   GCP Credentials

<!-- ### Quick Start
```bash
# 1. Clone the repository
git clone https://github.com/yourusername/energypulse.git

# 2. Infra Setup
cd terraform
terraform init && terraform apply

# 3. Start Local Services
docker-compose up -d

# 4. Deploy Flink Jobs
./scripts/deploy_flink.sh
``` -->

---

