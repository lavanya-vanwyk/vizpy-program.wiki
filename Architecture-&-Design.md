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

### Data Pipeline Breakdown

* **Bronze Layer (Raw):** Stores the raw, unmodified data as an append-only ledger using formats like Parquet inside an Object Store (e.g., MinIO).
* **Silver Layer (Cleaned):** Validates, deduplicates, and standardizes fields into structured, typed relational tables.
* **Gold Layer (Curated):** Transforms data into a star schema (fact and dimension tables) optimized for fast business intelligence, reporting, and analytics.
