## Technical Rationale: Core Technologies

### Why DuckDB?

DuckDB serves as the embedded, in-process OLAP execution engine for this pipeline. It provides fast analytical query performance without the operational complexity, network latency, or cost overhead of maintaining a dedicated cloud data warehouse (e.g., Snowflake, BigQuery) or a distributed cluster (e.g., Spark).

* **Direct Vectorized Queries on Storage:** DuckDB executes vectorized queries directly against raw files (Parquet, CSV, JSON) via virtual tables, eliminating the need for an expensive intermediate database copy before staging.
* **Seamless dbt Integration:** Paired with `dbt-duckdb`, it enables production-grade SQL data transformations, schema testing, and documentation directly on top of the local data lake.
* **Resource Efficiency:** Zero external daemon processes or socket connections are required—it runs natively inside the execution environment, making it ideal for self-contained, reproducible CI/CD test runs.

---

### Storage Optimization: Apache Parquet

Transitioning from plain-text CSV to **Apache Parquet** delivers significant performance and storage benefits for analytical workloads:

* **Columnar Storage & Snappy Compression:** Analytical queries typically project a subset of columns (e.g., `year`, `internet_users_pct`). Columnar layout avoids loading unneeded fields into memory and drastically reduces on-disk storage requirements.
* **Hive Partitioning Strategy:** Raw Bronze data is written to a partitioned folder hierarchy:
```text
data/bronze/internet_usage/year=YYYY/data.parquet

```


DuckDB leverages **partition pruning** to scan only the specific directories required by a query’s `WHERE` clause, bypassing irrelevant years entirely.
* **Audit Metadata Tracking:** Every partitioned file records technical lineage columns alongside analytical metrics:
* `ingested_at`: UTC timestamp recording when the record was validated.
* `source_origin`: Identifies the upstream API endpoint or source dataset.



---

### Workflow Orchestration: Prefect

To eliminate fragile manual script executions, **Prefect** orchestrates the end-to-end ELT lifecycle as a resilient, observable workflow:

* **Python-Native DAGs:** Pipelines are defined declaratively using `@task` and `@flow` decorators without requiring cumbersome XML or boilerplate DSLs.
* **State Management & Retries:** Automatic retry policies with exponential backoff handle transient network failures when communicating with external World Bank endpoints.
* **Observability & Logging:** Native runtime logging captures task execution states, record volumes, and downstream `dbt build` terminal output for end-to-end operational visibility.