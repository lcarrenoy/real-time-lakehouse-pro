# real-time-lakehouse-pro

> ⭐ **FLAGSHIP PROJECT**

> Medallion architecture (Bronze/Silver/Gold) with batch+streaming simultaneously. Full IaC with Terraform + Kubernetes HPA + Great Expectations + Grafana. SLA 99.9%.

**Stack:** Azure Databricks · Delta Lake · Kafka · Airflow · ADLS · Great Expectations · Terraform · Kubernetes · Grafana

**KPIs:** Terraform IaC · K8s + HPA · SLA 99.9%

---

## Problem Statement

<!-- Describe the business problem this project solves -->

## Architecture

```mermaid
flowchart TD
    subgraph Ingestion
        A[Data Sources] --> B[Raw Layer]
    end
    subgraph Processing
        B --> C[Transform / Model]
        C --> D[Output / Features]
    end
    subgraph Serving
        D --> E[API / Dashboard]
        E --> F[Monitoring]
    end
```

## Tech Decisions & Trade-offs

| Decision | Choice | Reason |
|----------|--------|--------|
|          |        |        |

## Results

| Metric | Value |
|--------|-------|
| KPI 1  | —     |
| KPI 2  | —     |

## How to Run

```bash
git clone https://github.com/lcarrenoy/real-time-lakehouse-pro.git
cd real-time-lakehouse-pro
uv sync
cp .env.example .env
uv run python src/main.py
```

---

*Part of [Luis Carreño's Portfolio](https://github.com/lcarrenoy) · AI Engineer · Financial Engineering · Score 9.8/10*
