# Target Architecture (Medallion Pattern)

Instead of manually reading local CSVs directly into plotting memory, this program uses an **ELT pipeline** using the **Medallion Architecture (Bronze, Silver, Gold)** accessed through a public API with multi-year data.

```mermaid
graph TD
    %% Define Nodes
    A[Public API / Source Data] -->|Extract & Load via Python| B[Bronze Layer]
    B -->|Validation & Cleaning via DuckDB / Polars / Pydantic| C[Silver Layer]
    C -->|Transformations & Modeling via dbt / SQL| D[Gold Layer]

    %% Layer Descriptions
    subgraph Bronze [Bronze Layer]
        B -.- B_Desc[Raw append-only storage <br> Parquet / Object Store / MinIO]
    end

    subgraph Silver [Silver Layer]
        C -.- C_Desc[Typed, deduplicated, <br> standardized relational tables]
    end

    subgraph Gold [Gold Layer]
        D -.- D_Desc[Dimensional model <br> Star Schema: Fact & Dims for BI/Analytics]
    end

    %% Styling
    style B fill:#CD7F32,stroke:#333,stroke-width:2px,color:#fff
    style C fill:#C0C0C0,stroke:#333,stroke-width:2px,color:#000
    style D fill:#FFD700,stroke:#333,stroke-width:2px,color:#000
    style B_Desc fill:none,stroke:none,color:#666
    style C_Desc fill:none,stroke:none,color:#666
    style D_Desc fill:none,stroke:none,color:#666
```

## Data Pipeline Breakdown

* **Bronze Layer (Raw):** Stores the raw, unmodified data as an append-only ledger using formats like Parquet inside an Object Store (e.g., MinIO).
* **Silver Layer (Cleaned):** Validates, deduplicates, and standardizes fields into structured, typed relational tables.
* **Gold Layer (Curated):** Transforms data into a star schema (fact and dimension tables) optimized for fast business intelligence, reporting, and analytics.

## Ingestion & Dynamic Sourcing (Bronze Layer)

Reading a hardcoded static file (file_name = 'data.csv') is the biggest tell of a beginner project. Upgrade the extraction phase:

    Live Data Source: Switch from a static file to ingesting live data from the World Bank API (e.g., Internet users indicator IT.NET.USER.ZS and Total Population indicator SP.POP.TOTL) or the ITU (International Telecommunication Union) open dataset.

    Storage Format: Convert the ingest sink from plain text CSV to Apache Parquet. Showcase partition strategies (e.g., partitioning raw incoming payloads by ingestion date or region: /raw/internet_usage/year=2024/data.parquet).

    Metadata Tracking: Add technical ingestion metadata columns to every load: _ingested_at, _source_file_or_api, and _batch_id.

## Schema Design & Data Modeling (Silver & Gold Layers)

In production data engineering, nested Python dictionaries (population_per_continent[continent]['population']) are anti-patterns. Replace in-memory nested structures with analytical modeling.

## Silver Layer (Cleaning & Normalization):

    Parse country codes to ISO-3 standard.

    Standardize column types (e.g., enforce BIGINT on population counts, SMALLINT on years).

    Handle edge cases: missing values, non-reporting countries, and duplicate records.

## Gold Layer (Dimensional Star Schema via SQL/dbt):

    dim_geography: geo_id (PK), country_name, iso_code, continent, income_group

    dim_time: time_id (PK), year, decade

    fact_internet_adoption: fact_id (PK), geo_id (FK), time_id (FK), total_population, internet_users_count, penetration_rate_pct
