# Awesome-Incremental-Cloud-Data-Ingestion

# Top Incremental Cloud Data Ingestion Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Incremental File & Object-Storage Ingestion, Change Data Capture (CDC), ELT Connectors, Schema Evolution & Lakehouse Streaming*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Incremental Cloud Data Ingestion**. These systems continuously discover and ingest newly arrived files from cloud object storage (S3, GCS, Azure Blob) and stream incremental database row changes via Change Data Capture (CDC) into cloud data warehouses and open lakehouse table formats (Apache Iceberg, Delta Lake, Apache Hudi)—handling state checkpointing, automatic schema inference/evolution, dead-letter queues, and exactly-once delivery.

**Examples** include Databricks Auto Loader, Fivetran, Airbyte Cloud, Confluent Cloud, Estuary Flow, Stitch, Rivery (Boomi Data Integration), AWS Glue, Matillion, and Snowflake Snowpipe (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for open-source ELT & incremental ingestion pipelines (`Airbyte`, `dlt (data load tool)`, `Meltano`, `Singer`, `CloudQuery`), real-time log-based CDC engines (`Debezium`, `PeerDB`, `Flink CDC`, `Maxwell`, `pg_ivm`), cloud-storage incremental lakehouse loaders (`Apache Spark Structured Streaming`, `Apache Hudi DeltaStreamer`, `Kafka Connect`), and lightweight streaming bridges (`Benthos / Redpanda Connect`, `Vector`, `Apache NiFi`) — ideal for data engineers, lakehouse architects, and open-source builders.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Databricks Auto Loader](https://databricks.com)**  
  Incremental cloud-storage ingestion engine using Structured Streaming, directory listing, and S3/GCS/Azure file-notification queues to process millions of new JSON, CSV, Parquet, Avro, and binary files with automatic schema evolution.

- **[Fivetran](https://fivetran.com)**  
  Fully managed automated ELT platform delivering incremental database replication, high-volume log-based CDC, SaaS API connectors, and automatic schema drift handling into warehouses and Iceberg/Delta lakes.

- **[Airbyte Cloud](https://airbyte.com)**  
  Managed cloud edition of the open-source Airbyte ELT platform offering 550+ incremental connectors, Change Data Capture (CDC), and managed cloud infrastructure.

- **[Confluent Cloud](https://confluent.io)**  
  Cloud-native Apache Kafka and Apache Flink streaming platform with 120+ fully managed source/sink connectors, Schema Registry, and Tableflow for real-time Iceberg/Delta ingestion.

- **[Estuary Flow](https://estuary.dev)**  
  Real-time DataOps and incremental CDC/ELT platform unifying sub-second streaming replication and batch backfills into cloud warehouses, lakes, and operational databases.

- **[Stitch (Qlik)](https://stitchdata.com)**  
  Cloud-first, developer-friendly ETL service built on the Singer specification for scheduled incremental replication from SaaS apps and databases into data warehouses.

- **[Rivery (Boomi Data Integration)](https://rivery.io)**  
  Cloud ELT and data pipeline orchestration platform featuring incremental CDC ingestion, API-to-warehouse connectors, and automated schema mapping.

- **[AWS Glue (Glue Streaming & Bookmarks)](https://amazon.com)**  
  Serverless data integration service using Job Bookmarks and Spark Structured Streaming to incrementally track and ingest newly added S3 partitions and JDBC tables.

- **[Matillion Data Productivity Cloud](https://matillion.com)**  
  Cloud-native data integration and transformation platform supporting incremental CDC pipelines, low-code connectors, and pushdown warehouse ELT.

- **[Snowflake Snowpipe & Snowpipe Streaming](https://snowflake.com)**  
  Serverless continuous data ingestion service automatically loading micro-batches from cloud storage event notifications and low-latency streaming rows directly into Snowflake tables.

## Open-Source GitHub Projects

- **[Airbyte (`airbytehq/airbyte`)](https://github.com)**  
  ELv2 / MIT open-source data integration platform featuring 550+ connectors, cursor-based incremental syncs, Debezium-powered CDC, and a low-code Connector Development Kit (CDK).

- **[dlt - data load tool (`dlt-hub/dlt`)](https://github.com)**  
  Apache-2.0 lightweight Python library for building incremental ELT pipelines with automatic state checkpointing, schema inference/evolution, and native Iceberg/Delta/DuckDB/Snowflake/BigQuery destinations.

- **[Debezium (`debezium/debezium`)](https://github.com)**  
  Apache-2.0 industry-standard distributed Change Data Capture (CDC) platform tailing transaction logs from PostgreSQL, MySQL, MongoDB, SQL Server, Oracle, and Db2 into Kafka and object stores.

- **[Apache Spark Structured Streaming (`apache/spark`)](https://github.com)**  
  Apache-2.0 scalable stream-processing engine providing file-source checkpointing (`cloudFiles` / S3/GCS/ABFS triggers), RocksDB state stores, and incremental `MERGE INTO` writes to Delta Lake and Apache Iceberg.

- **[Apache Hudi DeltaStreamer (`apache/hudi`)](https://github.com)**  
  Apache-2.0 incremental lakehouse ingestion utility continuously pulling new files from S3/GCS/DFS or events from Kafka/Debezium with built-in upserts, deduplication, and schema evolution.

- **[Flink CDC (`apache/flink-cdc`)](https://github.com)**  
  Apache-2.0 end-to-end streaming data integration framework built on Apache Flink supporting lock-free full-to-incremental database snapshots, schema evolution, and direct Iceberg/Doris/StarRocks sinks.

- **[PeerDB (`PeerDB-io/peerdb`)](https://github.com)**  
  AGPL-3.0 / Apache-2.0 ultra-fast Postgres-specialized CDC and incremental replication engine built in Go streaming terabytes of changes to ClickHouse, BigQuery, Snowflake, Kafka, and S3 Parquet.

- **[Meltano (`meltano/meltano`)](https://github.com)**  
  MIT-licensed DataOps and CLI-first ELT platform wrapping 600+ open-source Singer taps and targets with Git-versioned state bookmarks and dbt transformation integration.

- **[CloudQuery (`cloudquery/cloudquery`)](https://github.com)**  
  MPL-2.0 high-performance ELT framework written in Go using Apache Arrow to incrementally extract cloud infrastructure, SaaS APIs, and databases into PostgreSQL, ClickHouse, BigQuery, and S3.

- **[Benthos / Redpanda Connect (`redpanda-data/connect`)](https://github.com)**  
  Apache-2.0 declarative YAML stream processor and connector bridge ingesting S3/GCS bucket notifications, Kafka, NATS, and HTTP webhooks with stateless transformations and backpressure.

- **[Apache NiFi (`apache/nifi`)](https://github.com)**  
  Apache-2.0 visual flow-based data routing and ingestion platform featuring `ListS3`/`FetchS3Object` incremental state tracking, data provenance lineage, and backpressure control.

- **[Apache SeaTunnel (`apache/seatunnel`)](https://github.com)**  
  Apache-2.0 next-generation distributed data integration engine supporting high-throughput incremental batch and CDC streaming across 100+ databases, object stores, and lakehouse formats.

- **[Kafka Connect & Iceberg Sink (`apache/iceberg`)](https://github.com)**  
  Apache-2.0 open table format ecosystem featuring the official Iceberg Kafka Connect Sink for continuous, exactly-once streaming ingestion into partitioned Iceberg tables.

- **[Maxwell's Daemon (`zendesk/maxwell`)](https://github.com)**  
  Apache-2.0 lightweight Java application created at Zendesk reading MySQL binlogs and writing incremental row updates as clean JSON streams to Kafka, Kinesis, or Pub/Sub.

- **[Vector (`vectordotdev/vector`)](https://github.com)**  
  MPL-2.0 ultra-fast Rust observability and event data router incrementally tailing files, S3 buckets, and Kafka topics to ship compressed Parquet/JSON batches to cloud storage.

- **[Watermill (`ThreeDotsLabs/watermill`) & GlassFlow](https://github.com)**  
  MIT-licensed Go event-driven streaming library and lightweight Python/Go ingestion tools for building custom incremental event-to-ClickHouse/Iceberg pipelines.

- **[Sling (`slingdata-io/sling-cli`)](https://github.com)**  
  Apache-2.0 fast Go CLI and YAML data-movement tool executing incremental watermark-based replication between SQL databases, S3/GCS Parquet files, and cloud warehouses.

### Additional Strong Open-Source Options

- **[Apache Kafka (`apache/kafka`)](https://github.com)** for the distributed event-streaming log backbone buffering incremental file notifications and CDC change streams.
- **[Wal2json (`eulerto/wal2json`)](https://github.com)** for a BSD-3-Clause PostgreSQL logical decoding output plugin formatting Write-Ahead Log (WAL) changes into clean JSON payloads.
- **[ClickHouse S3Queue Engine (`ClickHouse/ClickHouse`)](https://github.com)** for native Auto-Loader-style incremental ingestion that tracks and streams newly arrived S3 Parquet/JSON files directly into ClickHouse tables.
- **[Dagster (`dagster-io/dagster`)](https://github.com)** and **[Kestra (`kestra-io/kestra`)](https://github.com)** for event-driven S3 sensor triggers and asset-aware incremental partition materialization.
