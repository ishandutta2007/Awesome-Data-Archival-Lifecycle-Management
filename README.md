# Awesome-Data-Archival-Lifecycle-Management

## Top Data Archival & Lifecycle Management Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Information Lifecycle Management (ILM), Automated Cold-Tiering & TTL Expiration, Database Archival & Partition Retention, WORM Compliance Storage & Snapshot Time Travel*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Data Archival & Lifecycle Management (ILM)**. These tools automate hot-to-cold storage tiering, enforce Time-to-Live (TTL) partition expirations and GDPR/regulatory retention schedules, archive aging operational database rows into compressed columnar object formats, and provide point-in-time snapshot recovery and immutable WORM (Write-Once-Read-Many) compliance archives.



**Examples** include MongoDB Atlas Data Lifecycle Manager (Online Archive), Snowflake Time Travel & Fail-safe, AWS S3 Lifecycle Policies, Databricks Unity Catalog, Google BigQuery Partition Expiration, Azure Blob Lifecycle Management, Delphix, Solix Enterprise Data Management, Informatica Data Archive, and Archive360 (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for open table time-travel & snapshot lifecycle (`Apache Iceberg`, `Delta Lake`, `Apache Hudi`, `Project Nessie`, `LakeFS`), S3 object storage ILM & WORM compliance (`MinIO`, `SeaweedFS`, `Ceph`, `Rclone`), database partitioning, archival & TTL automation (`pg_partman`, `TimescaleDB`, `Archivist / Ghostferry`, `ClickHouse TTL`), and enterprise document/email archival & backup (`Kopia`, `Restic`, `BorgBackup`, `OpenArchiver`, `Paperless-ngx`) — ideal for data engineers, DBAs, and compliance architects building cost-efficient, sovereign data lifecycle stacks.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[AWS S3 Lifecycle & S3 Glacier](https://amazon.com)** | Cloud object lifecycle automation engine transitioning aging objects across S3 Standard, Infrequent Access, Intelligent-Tiering, and Glacier Deep Archive with Object Lock WORM compliance. | Starts at $0.023/GB/mo (S3 Standard); Glacier Deep Archive from $0.00099/GB/mo | 5 GB S3 Standard storage, 20K GET & 2K PUT requests/mo for 12 months (Glacier excluded) | ~$638B+ annual revenue (Amazon) / ~$107B+ (AWS) |
| **[Google BigQuery Partition Expiration & Time Travel](https://google.com)** | Serverless warehouse lifecycle management automating partition-level TTL expiration, long-term physical storage discounts, and 7-day point-in-time snapshot recovery. | Active storage from $0.023/GiB/mo (long-term ~$0.01/GiB/mo); On-demand queries $6.25/TiB | Free forever: 10 GB active storage/mo and 1 TiB query data processed/mo | ~$350B+ annual revenue (Alphabet / Google) |
| **[Azure Blob Storage Lifecycle Management](https://microsoft.com)** | Rule-based cloud storage policy engine automating transitions across Hot, Cool, Cold, and Archive tiers alongside immutable time-based retention locks. | Hot tier from ~$0.018/GB/mo; Archive tier from $0.00099/GB/mo (180-day minimum) | 5 GB Hot LRS storage, 20K read & 10K write ops/mo for 12 months + $200 30-day credit | ~$260B+ annual revenue (Microsoft) |
| **[Databricks Unity Catalog & Delta Lake Vacuum](https://databricks.com)** | Unified lakehouse governance and lifecycle suite managing automated table retention (`VACUUM`), predictive storage optimization, and cross-cloud compliance policies. | Starts at $0.07/DBU (Jobs/Compute from ~$0.15/DBU) + underlying cloud VM & storage costs | Free Edition (serverless, limited quotas, no card) + 14-day free trial ($400 DBU credits) | $190B valuation (2026) / ~$7B+ ARR |
| **[Snowflake Time Travel & Fail-Safe](https://snowflake.com)** | Built-in cloud warehouse data lifecycle engine supporting up to 90-day point-in-time SQL queries (`AT`/`BEFORE`), zero-copy cloning, and automated table retention policies. | Starts at $2.00/credit (Standard Edition) + ~$23/TB/mo compressed storage | 30-day free trial with $400 usage credits (no credit card required) | $4.68B annual revenue (FY26) / ~$70B–$100B+ market cap |
| **[MongoDB Atlas Data Lifecycle Manager (Online Archive)](https://mongodb.com)** | Automated data tiering service that seamlessly moves aging MongoDB operational documents into queryable, low-cost cloud object storage (Parquet) based on custom TTL rules. | Dedicated M10+ cluster from $0.08/hr (~$56.94/mo) + $5.00/TB queried in Online Archive | Free forever M0 tier (512 MB shared storage); Online Archive requires paid M10+ tier | ~$2.5B annual revenue (FY26) / ~$22B–$27B market cap |
| **[Informatica Enterprise Data Archive](https://informatica.com)** | Enterprise application retirement and database archiving platform compressing inactive ERP/CRM records into immutable, queryable archives for regulatory compliance. | IPU consumption-based; AWS Marketplace benchmark ~$131,760/yr for 120 IPUs/mo (~$91.50/IPU/mo) | 30-day free trials for core IDMC cloud modules; Free Data Loader ($0); Archive via PoC | ~$1.7B annual revenue (2025/2026) / ~$7.5B–$8B market cap |
| **[Delphix (by Perforce)](https://delphix.com)** | Automated DevOps data lifecycle and virtualization platform delivering time-travel data bookmarking, continuous database snapshots, and integrated PII masking. | Enterprise subscription based on TB of source data managed (custom quote via Perforce sales) | No permanent free plan; PoC / evaluation environment available via Perforce sales team | ~$644M annual revenue (Perforce Software) |
| **[Solix Common Data Platform (CDP)](https://solix.com)** | Enterprise Information Lifecycle Management (ILM) suite offering active database archiving, legacy application decommissioning, and automated retention policy enforcement. | Enterprise subscription/consumption-based by data volume & deployment (custom quote) | 30-day free trial available for select Solix cloud ecosystem components | ~$25M–$60M annual revenue (est.) |
| **[Archive360](https://archive360.com)** | Cloud-native enterprise information archiving and records management platform engineered for regulated e-discovery, retention scheduling, and immutable compliance storage. | Enterprise quote-based by data volume (GB/PB) & modules (deployed in customer Azure) | No self-serve free trial; custom product demo & consultation available on request | ~$25M annual revenue (est.) |



## Open-Source GitHub Projects



- **[Apache Iceberg](https://github.com)**  

  Open-source high-performance table format featuring native snapshot expiration, time-travel queries, hidden partitioning, and orphan-file cleanup across petabyte-scale data lakes.



- **[Delta Lake](https://github.com)**  

  Open-source ACID storage layer bringing time travel, versioned transaction logs, automated `VACUUM` retention policies, and Z-Order/Liquid Clustering compaction to data lakes.



- **[MinIO](https://github.com)**  

  High-performance, Kubernetes-native S3-compatible object store featuring full S3 Object Lifecycle Management (ILM) tiering, expiration rules, and SEC 17a-4(f) compliant Object Lock (WORM).



- **[LakeFS](https://github.com)**  

  Open-source data version control platform providing Git-like branching, zero-copy cloning, garbage collection, and retention lifecycle policies atop S3, GCS, and Azure Blob.



- **[pg_partman (PostgreSQL Partition Manager)](https://github.com)**  

  Essential PostgreSQL extension automating time-based and serial table partition creation, cold-storage detachment, and automated old-partition TTL retention/dropping.



- **[TimescaleDB](https://github.com)**  

  Open-source PostgreSQL time-series engine featuring automated chunk partitioning, native columnar compression policies (90%+ reduction), and scheduled data retention drops.



- **[ClickHouse (MergeTree TTL & Tiered Storage)](https://github.com)**  

  Ultra-fast columnar OLAP database with declarative SQL `TTL` expressions that automatically downsample, recompress, move rows to cold S3 disks, or delete expired data.



- **[Apache Hudi](https://github.com)**  

  Open-source transactional data lake platform supporting incremental archival compaction, timeline time-travel, record-level TTL deletion, and automated cleaner services.



- **[Project Nessie](https://github.com)**  

  Git-like transactional catalog for Apache Iceberg enabling multi-table snapshot retention, branch expiration policies, and reproducible point-in-time historical audits.



- **[Restic](https://github.com)** & **[Kopia](https://github.com)**  

  Fast, encrypted, deduplicated open-source backup and archival engines supporting incremental snapshots, automated retention policies (`keep-daily/weekly/yearly`), and S3/cloud backends.



- **[BorgBackup](https://github.com)**  

  Deduplicating, authenticated, and encrypted archiver widely trusted for space-efficient long-term Linux/database snapshots with granular pruning schedules.



- **[SeaweedFS](https://github.com)**  

  Distributed object and blob storage system supporting automatic TTL expiration at the volume/object level and transparent warm-to-cold cloud tiering.



- **[Ceph](https://github.com)**  

  Enterprise unified distributed storage platform offering S3 RGW bucket lifecycle policies, multi-site archival replication, and immutable object locking.



- **[Rclone](https://github.com)**  

  Command-line cloud storage Swiss army knife used to automate scheduled cold-tier archival syncs, client-side encryption, and age-based file purging across 70+ cloud providers.



- **[pgBackRest](https://github.com)** & **[Barman](https://github.com)**  

  Enterprise-grade PostgreSQL backup and Point-in-Time Recovery (PITR) managers enforcing WAL archival, retention windows, and S3/GCS immutable archive storage.



- **[Ghostferry (Shopify)](https://github.com)** & **[pt-archiver (Percona Toolkit)](https://github.com)**  

  Battle-tested open-source utilities for safely archiving and purging millions of historical MySQL/InnoDB rows to archive tables or cold storage without production lock contention.



- **[Paperless-ngx](https://github.com)**  

  Self-hosted OCR document archival platform converting physical and digital records into standardized, long-term PDF/A archives with retention tags and full-text search.



- **[MailArchiva / Piler (Open Source Email Archiver)](https://github.com)**  

  Open-source enterprise email archiving solution providing deduplicated storage, legal-hold retention rules, and e-discovery search for compliance audits.



### Additional Strong Open-Source Options



- **[Unity Catalog (Open Source)](https://github.com)** and **[Apache Polaris](https://github.com)** for centralized governance and lifecycle metadata across open data lakehouse tables.

- **[Velero](https://github.com)** for Kubernetes cluster resource and persistent volume snapshot backups, scheduled retention, and disaster recovery migration.

- **[Apache Airflow](https://github.com)** and **[Dagster](https://github.com)** for orchestrating scheduled cold-tier Parquet archival jobs and GDPR Right-to-Erasure purges.

- **[ZFS (OpenZFS)](https://github.com)** for copy-on-write filesystem snapshots, cryptographic checksums, and native `zfs send/receive` archival replication.
