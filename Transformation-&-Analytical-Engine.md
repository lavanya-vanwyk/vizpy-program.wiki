## Why DuckDB?
DuckDB acts as a high-performance, in-process analytical database that removes the heavy infrastructure costs and complexity of traditional cloud data lakes. Given that it is still retaining its original csv functionality and goal, it queries raw [Bronze] JSON, CSV, and Parquet files directly, allowing you to ingest and transform data without moving into the folder first.

## Apache Parquet and Prefect
Implementing a medallion architecture (Bronze, Silver, Gold) using Prefect and Apache Parquet involves writing specialized tasks for each data stage and utilizing Prefect's built-in logger to track the pipeline's health. Prefect lets you build, schedule, and monitor resilient data pipelines and tasks using plain Python code.

Storage Format: Convert the ingest sink from plain text CSV to Apache Parquet. Showcase partition strategies (e.g., partitioning raw incoming payloads by ingestion date or region: /raw/internet_usage/year=2024/data.parquet).

Metadata Tracking: Add technical ingestion metadata columns to every load: _ingested_at, _source_file_or_api, and _batch_id.


