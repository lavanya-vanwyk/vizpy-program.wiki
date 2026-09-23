This project relies on a modern data stack to handle orchestration, storage, and in-memory processing. Instead of relying on traditional cron jobs and standard Python file I/O, the pipeline utilizes **Prefect** for workflow orchestration, **Apache Parquet** for persistent storage, and **PyArrow** as the computational bridge between the two.

## 1. Orchestration: Prefect

In early iterations of the project, execution was handled by a procedural `main.py` script. Moving to a production-grade pipeline required transitioning to a Directed Acyclic Graph (DAG) architecture. **Prefect** is used to manage this execution lifecycle.

### Application in this Project

* **Python-Native DAGs:** By wrapping standard Python functions with `@task` and `@flow` decorators, Prefect automatically builds a dependency graph (e.g., ensuring `extract_and_load_bronze` completes successfully before `run_dbt_models` begins).
* **Resilience & Retries:** External API calls to the World Bank are inherently flaky. Prefect tasks are configured with parameters like `retries=2, retry_delay_seconds=10` to handle transient network errors automatically.
* **State & Observability:** Prefect captures terminal output, logs, and state transitions (Pending $\rightarrow$ Running $\rightarrow$ Completed/Failed). If the pipeline fails, the exact point of failure is immediately identifiable without digging through unstructured console text.

---

## 2. Persistent Storage: Apache Parquet

Once data is extracted and validated, it must be stored in the **Bronze Layer**. Plain text CSVs are inefficient for analytical workloads because they require full table scans to read a single column. **Apache Parquet** solves this as a column-oriented storage format.

### Application in this Project

* **Columnar Efficiency:** Downstream dbt models (via DuckDB) often only select specific columns (e.g., `year` and `internet_users_pct`). Parquet allows the query engine to read only those specific columns from the disk, drastically reducing I/O bandwidth.
* **Compression:** Data is compressed using the Snappy codec, minimizing the disk footprint of the data lake.
* **Hive Partitioning:** Parquet files are saved into a directory structure based on the reporting year (`data/bronze/internet_usage/year=YYYY/`). DuckDB uses partition pruning to ignore irrelevant folders during queries.

---

## 3. The I/O Engine: Why PyArrow?

While Parquet dictates *how data rests on the disk*, **PyArrow** dictates *how data moves through memory*.

When data is fetched from the World Bank API and validated by Pydantic, it exists in memory as a list of Python dictionaries (which are fundamentally row-based). Writing row-based Python objects directly to a columnar Parquet file requires a translation layer.

PyArrow is the Python implementation of **Apache Arrow**, an in-memory columnar data format. It is used in this project for three critical reasons:

### A. Fast In-Memory Translation

PyArrow efficiently converts the list of row-based Python dictionaries into an Arrow Table (`pa.Table.from_pylist`). Because Arrow’s in-memory layout closely mirrors Parquet’s on-disk layout, the subsequent write operation (`pq.write_to_dataset`) is incredibly fast.

### B. Native Partitioning Management

Writing Hive-partitioned files manually would require writing custom Python loop logic to create directories and group data. PyArrow handles this natively with a single argument:

```python
pq.write_to_dataset(
    table,
    root_path=output_dir,
    partition_cols=["year"] # PyArrow automatically chunks and routes data to the correct folders
)

```

### C. Zero-Copy Integration with DuckDB

The choice of PyArrow creates a highly optimized synergy with DuckDB in the Silver layer. DuckDB is natively designed to interface with Arrow memory structures. By standardizing the Bronze layer ingestion on PyArrow/Parquet, downstream engines like DuckDB can query the data utilizing zero-copy reads—meaning data does not need to be serialized and deserialized multiple times to be analyzed.