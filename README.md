# Awesome-Enterprise-Data-Integration

# Top Enterprise Data Integration Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Enterprise ELT/ETL Pipelines, Change Data Capture (CDC), iPaaS & API-Led Integration, Streaming Data Buses, Visual Dataflows & Unified Ingestion Engines*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise Data Integration**. These platforms and engines unify siloed data across transactional databases, SaaS applications, legacy ERPs, cloud object stores, and event streams—handling automated ELT replication, log-based Change Data Capture (CDC), schema drift evolution, visual and code-first ETL transformations, and API/ESB message routing.

**Examples** include Palantir Foundry Data Integration, Fivetran, Airbyte Cloud, Informatica Intelligent Data Management Cloud (IDMC), Qlik Talend Cloud, Matillion, SnapLogic, Boomi, MuleSoft Anypoint Platform, and Databricks Lakeflow (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, modern ELT connector platforms (Airbyte, dlt, Meltano, Singer), real-time CDC engines (Debezium, PeerDB, Apache SeaTunnel, Flink CDC), visual ETL & dataflow suites (Apache NiFi, Apache Hop, KNIME), and enterprise integration frameworks (Apache Camel, Redpanda Connect, n8n) — ideal for data engineers, integration architects, platform teams, and enterprise developers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Palantir Foundry Data Integration](https://palantir.com)**  
  Enterprise data integration and pipelining suite combining 200+ ERP/JDBC/REST/IoT connectors, visual Pipeline Builder, code-based Spark/Python transforms, and end-to-end lineage.

- **[Fivetran](https://fivetran.com)**  
  Fully managed, zero-maintenance automated ELT platform offering 500+ pre-built SaaS, database, and file connectors with automatic schema migrations, incremental syncs, and log-based CDC.

- **[Airbyte Cloud](https://airbyte.com)**  
  Managed cloud ELT platform built on the open-source Airbyte connector catalog featuring a no-code Connector Builder, AI-assisted API mapping, and automated warehouse/lakehouse loading.

- **[Informatica Intelligent Data Management Cloud (IDMC)](https://informatica.com)**  
  Enterprise cloud data integration and management platform powered by CLAIRE AI offering high-scale ETL/ELT, Master Data Management (MDM), data catalog, and application integration.

- **[Qlik Talend Cloud (formerly Talend)](https://qlik.com)**  
  Enterprise data integration, CDC replication, and data quality platform combining visual ETL/ELT job design, API services, and automated data trust scoring across hybrid environments.

- **[Matillion Data Productivity Cloud](https://matillion.com)**  
  Cloud-native visual and code-optional data integration platform engineered to ingest, blend, and push down SQL/Python transformations directly inside Snowflake, Databricks, BigQuery, and Redshift.

- **[SnapLogic](https://snaplogic.com)**  
  Generative integration and iPaaS platform featuring 700+ pre-built "Snaps" and SnapGPT AI pipelines for connecting enterprise applications, data warehouses, and APIs.

- **[Boomi Enterprise Platform](https://boomi.com)**  
  Cloud-native iPaaS and data integration suite combining low-code visual pipelines, Master Data Hub synchronization, EDI/B2B connectors, and distributed hybrid runtime Atoms.

- **[MuleSoft Anypoint Platform (Salesforce)](https://mulesoft.com)**  
  Enterprise API-led connectivity and integration platform bridging legacy mainframes, SAP, Salesforce, databases, and cloud services via reusable Anypoint Connectors and DataWeave transformations.

- **[Databricks Lakeflow](https://databricks.com)**  
  Unified data engineering solution built into Databricks combining Lakeflow Connect (point-and-click SaaS/database ingestion), Lakeflow Pipelines (declarative ETL), and Lakeflow Jobs orchestration.

## Open-Source GitHub Projects

- **[Airbyte (`airbytehq/airbyte`)](https://github.com)**  
  Flagship open-source ELT data integration platform offering 350+ containerized connectors, a low-code YAML/UI Connector Builder, incremental CDC syncs, and Python/Java CDK SDKs.

- **[dlt (`dlt-hub/dlt` - data load tool)](https://github.com)**  
  Modern, lightweight open-source Python library for building declarative, self-healing ELT pipelines with automatic schema inference, state checkpoints, and incremental loading.

- **[Meltano (`meltano/meltano`)](https://github.com)**  
  Open-source DataOps CLI and integration platform orchestrating 600+ Singer `tap-*` extractors and `target-*` loaders alongside `dbt` transformations with Git-native configuration.

- **[Debezium (`debezium/debezium`)](https://github.com)**  
  Industry-standard open-source distributed Change Data Capture (CDC) platform streaming row-level database changes from PostgreSQL, MySQL, Oracle, SQL Server, and MongoDB into Kafka or lakehouses.

- **[Apache NiFi (`apache/nifi`)](https://github.com)**  
  Comprehensive open-source visual dataflow automation system built for enterprise data routing, transformation, mediation, and end-to-end data provenance across HTTP, JDBC, Kafka, SFTP, and IoT.

- **[Apache Hop (`apache/hop`)](https://github.com)**  
  Modern, metadata-driven open-source visual ETL and data orchestration platform (successor to Pentaho Kettle) featuring drag-and-drop pipelines, unit testing, and multi-engine execution.

- **[KNIME Analytics Platform (`knime/knime-core`)](https://github.com)**  
  Full-featured open-source visual data integration, blending, and analytics workbench offering thousands of drag-and-drop nodes as an open alternative to Talend, Matillion, and Alteryx.

- **[Apache Camel (`apache/camel`)](https://github.com)**  
  Versatile open-source enterprise integration framework implementing Enterprise Integration Patterns (EIP) across 300+ components (SAP, JMS, Kafka, JDBC, REST, AMQP, AS4, FTP).

- **[Apache SeaTunnel (`apache/seatunnel`)](https://github.com)**  
  High-performance, distributed open-source data integration platform engineered for massive-scale batch and real-time CDC synchronization across 100+ databases, lakes, and message buses.

- **[Redpanda Connect (formerly Benthos)](https://github.com)**  
  Ultra-fast, single-binary open-source stream processor and integration hub written in Go with stateless Bloblang mappings and native connectors for Kafka, S3, HTTP, gRPC, SQL, and NATS.

- **[PeerDB (`PeerDB-io/peerdb`)](https://github.com)**  
  Fast, PostgreSQL-native open-source ELT and CDC tool written in Go optimized for replicating multi-terabyte Postgres databases into ClickHouse, BigQuery, Snowflake, and S3.

- **[Flink CDC (`apache/flink-cdc`)](https://github.com)**  
  Open-source streaming ELT framework built on Apache Flink supporting schema-evolving, lock-free Change Data Capture directly into Apache Iceberg, Doris, and StarRocks.

- **[Apache Kafka & Kafka Connect (`apache/kafka`)](https://github.com)**  
  Foundational open-source distributed event streaming platform and scalable connector framework for streaming data reliably between operational databases, applications, and data lakes.

- **[CloudQuery (`cloudquery/cloudquery`)](https://github.com)**  
  High-performance open-source ELT framework written in Go utilizing Apache Arrow to extract cloud infrastructure, SaaS, and security APIs into PostgreSQL, ClickHouse, and Parquet.

- **[n8n (`n8n-io/n8n`)](https://github.com)**  
  Self-hostable workflow and iPaaS automation platform uniting 400+ pre-built SaaS/database integrations, webhook triggers, and custom JavaScript/Python code nodes.

- **[Activepieces (`activepieces/activepieces`)](https://github.com)**  
  Open-source, TypeScript-first integration platform featuring an extensible npm-based "Pieces" connector ecosystem for connecting SaaS APIs, databases, and webhooks.

- **[dbt Core (`dbt-labs/dbt-core`)](https://github.com)**  
  Industry-standard open-source SQL transformation framework enabling data teams to transform raw ingested ELT tables into clean, tested, documented warehouse models.

- **[Dagster (`dagster-io/dagster`) & Apache Airflow (`apache/airflow`)](https://github.com)**  
  Leading open-source data orchestrators scheduling, monitoring, and managing dependencies across Airbyte, dlt, Spark, and dbt integration pipelines.

- **[sling (`slingdata-io/sling-cli`)](https://github.com)**  
  Fast, single-binary open-source data movement CLI written in Go for streaming data seamlessly between 30+ SQL databases and cloud object storage formats.

- **[OpenMetadata (`open-metadata/OpenMetadata`) & DataHub (`datahub-project/datahub`)](https://github.com)**  
  Unified open-source metadata repositories and governance platforms providing automated end-to-end lineage, schema discovery, and data quality profiling across integration pipelines.

### Additional Strong Open-Source Options
