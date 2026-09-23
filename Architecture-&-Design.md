
# Medallion Pattern Pipeline

Moving away from reading unvalidated local CSVs into in-memory dictionaries, this project implements an automated **ELT pipeline** using the **Medallion Architecture (Bronze $\rightarrow$ Silver $\rightarrow$ Gold)** backed by dynamic ingestion from the World Bank API.

```mermaid
flowchart TD
    API["World Bank API<br/>(SP.POP.TOTL & IT.NET.USER.ZS)"] -->|Extract & Validate via Pydantic| B

    subgraph Bronze ["Bronze Layer (Raw)"]
        B["Hive-Partitioned Parquet<br/>/data/bronze/internet_usage/year=YYYY/"]
    end

    B -->|Clean & Deduplicate via dbt-duckdb| C

    subgraph Silver ["Silver Layer (Staging)"]
        C["stg_country_population<br/>Typed Views & Quality Assertions"]
    end

    C -->|Dimensional Modeling & Window Functions| D

    subgraph Gold ["Gold Layer (Marts)"]
        D["Star Schema: Fact & Dimensions<br/>fct_internet_adoption | dim_geography | dim_time"]
    end

    D --> BI["Analytics & BI Ready"]

    style B fill:#CD7F32,stroke:#333,stroke-width:2px,color:#fff
    style C fill:#A8A8A8,stroke:#333,stroke-width:2px,color:#000
    style D fill:#FFD700,stroke:#333,stroke-width:2px,color:#000

```

---

## 1. Bronze Layer: Ingestion & Raw Sourcing

The Bronze layer ingests immutable, append-only raw data from external endpoints without applying destructive transformations.

* **Source System:** World Bank Indicators API (`SP.POP.TOTL` for total population, `IT.NET.USER.ZS` for internet penetration).
* **Storage Format:** Compressed Apache Parquet using Snappy compression.
* **Partitioning Strategy:** Partitioned by reporting year (`year=YYYY/`) using standard Hive-style folder structures for partition pruning during downstream reads.
* **Pre-Ingestion Contract:** Enforced via Pydantic models to catch structural drift before storage; malformed records are diverted to a quarantine log rather than crashing execution.
* **Metadata Lineage:** Every record captures audit columns: `ingested_at` (UTC timestamp) and `source_origin`.

---

## 2. Silver Layer: Cleaning & Normalization

The Silver layer acts as an intermediate staging area that transforms raw file objects into trusted, queryable relational structures using DuckDB.

* **Schema Standardization:** Explicit type casting (`BIGINT` for raw counts, `DECIMAL(5,2)` for percentages, `INTEGER` for time keys).
* **Data Cleansing:** Standardizes geography by enforcing ISO 3166-1 alpha-3 standards and filtering out regional/aggregate non-country entities.
* **Deduplication:** Implements window partitioning (`QUALIFY ROW_NUMBER() OVER (PARTITION BY iso_code, reporting_year ORDER BY ingested_at DESC) = 1`) to guarantee idempotent loads.

---

## 3. Gold Layer: Dimensional Modeling (Star Schema)

The Gold layer reorganizes the cleansed data into a dimensional model optimized for fast OLAP operations, analytical queries, and dashboard reporting.

```
                  ┌─────────────────┐
                  │  dim_geography  │
                  ├─────────────────┤
                  │ PK  geo_id      │
                  │     iso_code    │
                  │     country_name│
                  └────────┬────────┘
                           │ 1
                           │
                           │ N
┌──────────────┐  1      N ┌┴───────────────────────────┐
│   dim_time   ├───────────┤   fct_internet_adoption     │
├──────────────┤           ├─────────────────────────────┤
│ PK  time_id  │           │ PK  fact_id                 │
│     year     │           │ FK  geo_id                  │
│     decade   │           │ FK  time_id                 │
└──────────────┘           │     total_population        │
                           │     internet_users_pct      │
                           │     internet_users_count    │
                           │     yoy_pct_point_change    │
                           └─────────────────────────────┘

```

### Table Specifications

* **`dim_geography`**: Unique country entities identified by a surrogate key hash (`geo_id`).
* **`dim_time`**: Granular annual records including calculated decade buckets for long-range cohort analysis.
* **`fct_internet_adoption`**: Core analytical metrics joining geographic and temporal dimensions:
* **Absolute Counts:** Calculated metric `(total_population * internet_users_pct / 100)`.
* **Window Metrics:** Year-over-Year change in penetration rate using SQL `LAG()` over country-year partitions.