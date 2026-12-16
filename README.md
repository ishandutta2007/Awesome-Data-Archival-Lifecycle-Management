<div align="center">
  <img src="./assets/banner.svg" alt="Awesome Data Archival & Lifecycle Management Banner" width="100%"/>
</div>

<div align="center">

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a> <a href="https://img.shields.io/badge/License-MIT-green.svg?style=flat-square" alt="License: MIT"/></a> <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

</div>

# 🗄️ Awesome Data Archival & Lifecycle Management (ILM)

> **Curated list of top SaaS platforms and open-source GitHub projects for Information Lifecycle Management (ILM), automated cold-tiering, TTL partition expiration, database archival, WORM compliance storage, and snapshot time travel.**

**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Data Archival & Lifecycle Management (ILM)**. These tools automate hot-to-cold storage tiering, enforce Time-to-Live (TTL) partition expirations and GDPR/regulatory retention schedules, archive aging operational database rows into compressed columnar object formats, and provide point-in-time snapshot recovery and immutable WORM (Write-Once-Read-Many) compliance archives.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [⚖️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global **Enterprise Data Archival & Information Lifecycle Management (ILM)** market is estimated at **$10B–$14B+ in 2026** (growing at ~12%–15% CAGR), driven by exponential AI/analytics data growth, cloud storage cost optimization, and strict regulatory mandates (GDPR, SEC 17a-4, HIPAA). The sector is **moderately concentrated at the hyperscaler/lakehouse layer**—where AWS, Microsoft Azure, Google Cloud, Databricks, and Snowflake capture the majority of cloud-native workloads—while remaining **moderately fragmented across specialized compliance archiving, database tiering, and open-source backup/table-format tools**.

---

## ☁️ SaaS / Hosted Platforms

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

---

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub_Stars (descending):

- **[Rclone](https://github.com/rclone/rclone)** <a href="https://github.com/rclone/rclone/stargazers"><img src="https://img.shields.io/github/stars/rclone/rclone?style=social&color=white" alt="GitHub_Stars"/></a>  
  Command-line cloud storage Swiss army knife used to automate scheduled cold-tier archival syncs, client-side encryption, and age-based file purging across 70+ cloud providers.

- **[MinIO](https://github.com/minio/minio)** <a href="https://github.com/minio/minio/stargazers"><img src="https://img.shields.io/github/stars/minio/minio?style=social&color=white" alt="GitHub_Stars"/></a>  
  High-performance, Kubernetes-native S3-compatible object store featuring full S3 Object Lifecycle Management (ILM) tiering, expiration rules, and SEC 17a-4(f) compliant Object Lock (WORM).

- **[ClickHouse](https://github.com/ClickHouse/ClickHouse)** <a href="https://github.com/ClickHouse/ClickHouse/stargazers"><img src="https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white" alt="GitHub_Stars"/></a>  
  Ultra-fast columnar OLAP database with declarative SQL `TTL` expressions that automatically downsample, recompress, move rows to cold S3 disks, or delete expired data.

- **[Paperless-ngx](https://github.com/paperless-ngx/paperless-ngx)** <a href="https://github.com/paperless-ngx/paperless-ngx/stargazers"><img src="https://img.shields.io/github/stars/paperless-ngx/paperless-ngx?style=social&color=white" alt="GitHub_Stars"/></a>  
  Self-hosted OCR document archival platform converting physical and digital records into standardized, long-term PDF/A archives with retention tags and full-text search.

- **[Apache Airflow](https://github.com/apache/airflow)** <a href="https://github.com/apache/airflow/stargazers"><img src="https://img.shields.io/github/stars/apache/airflow?style=social&color=white" alt="GitHub_Stars"/></a>  
  Industry-standard workflow orchestrator for scheduling cold-tier Parquet archival jobs, partition-drop DAGs, and automated GDPR Right-to-Erasure purges.

- **[Restic](https://github.com/restic/restic)** <a href="https://github.com/restic/restic/stargazers"><img src="https://img.shields.io/github/stars/restic/restic?style=social&color=white" alt="GitHub_Stars"/></a>  
  Fast, encrypted, deduplicated open-source backup and archival engine supporting incremental snapshots, automated retention policies (`keep-daily/weekly/yearly`), and S3/cloud backends.

- **[SeaweedFS](https://github.com/seaweedfs/seaweedfs)** <a href="https://github.com/seaweedfs/seaweedfs/stargazers"><img src="https://img.shields.io/github/stars/seaweedfs/seaweedfs?style=social&color=white" alt="GitHub_Stars"/></a>  
  Distributed object and blob storage system supporting automatic TTL expiration at the volume/object level and transparent warm-to-cold cloud tiering.

- **[TimescaleDB](https://github.com/timescale/timescaledb)** <a href="https://github.com/timescale/timescaledb/stargazers"><img src="https://img.shields.io/github/stars/timescale/timescaledb?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source PostgreSQL time-series engine featuring automated chunk partitioning, native columnar compression policies (90%+ reduction), and scheduled data retention drops.

- **[Ceph](https://github.com/ceph/ceph)** <a href="https://github.com/ceph/ceph/stargazers"><img src="https://img.shields.io/github/stars/ceph/ceph?style=social&color=white" alt="GitHub_Stars"/></a>  
  Enterprise unified distributed storage platform offering S3 RGW bucket lifecycle policies, multi-site archival replication, and immutable object locking.

- **[Dagster](https://github.com/dagster-io/dagster)** <a href="https://github.com/dagster-io/dagster/stargazers"><img src="https://img.shields.io/github/stars/dagster-io/dagster?style=social&color=white" alt="GitHub_Stars"/></a>  
  Asset-oriented data orchestrator ideal for managing data retention pipelines, freshness policies, and scheduled cold-storage compaction.

- **[Duplicati](https://github.com/duplicati/duplicati)** <a href="https://github.com/duplicati/duplicati/stargazers"><img src="https://img.shields.io/github/stars/duplicati/duplicati?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source encrypted backup client with block-level deduplication, automated retention rules, and native support for S3, Azure Blob, GCS, and B2 cold storage.

- **[Kopia](https://github.com/kopia/kopia)** <a href="https://github.com/kopia/kopia/stargazers"><img src="https://img.shields.io/github/stars/kopia/kopia?style=social&color=white" alt="GitHub_Stars"/></a>  
  Cross-platform, encrypted, deduplicated backup and archival tool with granular snapshot retention policies, compression, and S3/GCS/Azure/WebDAV backends.

- **[BorgBackup](https://github.com/borgbackup/borg)** <a href="https://github.com/borgbackup/borg/stargazers"><img src="https://img.shields.io/github/stars/borgbackup/borg?style=social&color=white" alt="GitHub_Stars"/></a>  
  Deduplicating, authenticated, and encrypted archiver widely trusted for space-efficient long-term Linux/database snapshots with granular pruning schedules.

- **[Velero](https://github.com/vmware-tanzu/velero)** <a href="https://github.com/vmware-tanzu/velero/stargazers"><img src="https://img.shields.io/github/stars/vmware-tanzu/velero?style=social&color=white" alt="GitHub_Stars"/></a>  
  Kubernetes-native backup, scheduled retention, and disaster recovery tool for cluster resources and persistent volume snapshots.

- **[Apache Iceberg](https://github.com/apache/iceberg)** <a href="https://github.com/apache/iceberg/stargazers"><img src="https://img.shields.io/github/stars/apache/iceberg?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source high-performance table format featuring native snapshot expiration, time-travel queries, hidden partitioning, and orphan-file cleanup across petabyte-scale data lakes.

- **[Delta Lake](https://github.com/delta-io/delta)** <a href="https://github.com/delta-io/delta/stargazers"><img src="https://img.shields.io/github/stars/delta-io/delta?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source ACID storage layer bringing time travel, versioned transaction logs, automated `VACUUM` retention policies, and Z-Order/Liquid Clustering compaction to data lakes.

- **[Longhorn](https://github.com/longhorn/longhorn)** <a href="https://github.com/longhorn/longhorn/stargazers"><img src="https://img.shields.io/github/stars/longhorn/longhorn?style=social&color=white" alt="GitHub_Stars"/></a>  
  Cloud-native distributed block storage for Kubernetes with recurring snapshot/backup schedules, retention policies, and S3/NFS archival targets.

- **[Apache Hudi](https://github.com/apache/hudi)** <a href="https://github.com/apache/hudi/stargazers"><img src="https://img.shields.io/github/stars/apache/hudi?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source transactional data lake platform supporting incremental archival compaction, timeline time-travel, record-level TTL deletion, and automated cleaner services.

- **[LakeFS](https://github.com/treeverse/lakeFS)** <a href="https://github.com/treeverse/lakeFS/stargazers"><img src="https://img.shields.io/github/stars/treeverse/lakeFS?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source data version control platform providing Git-like branching, zero-copy cloning, garbage collection, and retention lifecycle policies atop S3, GCS, and Azure Blob.

- **[pgBackRest](https://github.com/pgbackrest/pgbackrest)** <a href="https://github.com/pgbackrest/pgbackrest/stargazers"><img src="https://img.shields.io/github/stars/pgbackrest/pgbackrest?style=social&color=white" alt="GitHub_Stars"/></a>  
  Enterprise-grade PostgreSQL backup and Point-in-Time Recovery (PITR) manager enforcing WAL archival, retention windows, and S3/GCS/Azure immutable archive storage.

- **[Unity Catalog (Open Source)](https://github.com/unitycatalog/unitycatalog)** <a href="https://github.com/unitycatalog/unitycatalog/stargazers"><img src="https://img.shields.io/github/stars/unitycatalog/unitycatalog?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source, multimodal catalog for centralized governance, access control, and lifecycle metadata across open data lakehouse tables.

- **[Barman](https://github.com/EnterpriseDB/barman)** <a href="https://github.com/EnterpriseDB/barman/stargazers"><img src="https://img.shields.io/github/stars/EnterpriseDB/barman?style=social&color=white" alt="GitHub_Stars"/></a>  
  Backup and Recovery Manager for PostgreSQL supporting automated WAL archiving, retention policies, and remote cloud object storage integration.

- **[pg_partman (PostgreSQL Partition Manager)](https://github.com/pgpartman/pg_partman)** <a href="https://github.com/pgpartman/pg_partman/stargazers"><img src="https://img.shields.io/github/stars/pgpartman/pg_partman?style=social&color=white" alt="GitHub_Stars"/></a>  
  Essential PostgreSQL extension automating time-based and serial table partition creation, cold-storage detachment, and automated old-partition TTL retention/dropping.

- **[Apache Polaris](https://github.com/apache/polaris)** <a href="https://github.com/apache/polaris/stargazers"><img src="https://img.shields.io/github/stars/apache/polaris?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source, vendor-neutral catalog for Apache Iceberg providing cross-engine governance, credential vending, and table lifecycle management.

- **[pt-archiver (Percona Toolkit)](https://github.com/percona/percona-toolkit)** <a href="https://github.com/percona/percona-toolkit/stargazers"><img src="https://img.shields.io/github/stars/percona/percona-toolkit?style=social&color=white" alt="GitHub_Stars"/></a>  
  Battle-tested open-source utility for safely archiving and purging millions of historical MySQL/InnoDB rows to archive tables or files without production lock contention.

- **[Project Nessie](https://github.com/projectnessie/nessie)** <a href="https://github.com/projectnessie/nessie/stargazers"><img src="https://img.shields.io/github/stars/projectnessie/nessie?style=social&color=white" alt="GitHub_Stars"/></a>  
  Git-like transactional catalog for Apache Iceberg enabling multi-table snapshot retention, branch expiration policies, and reproducible point-in-time historical audits.

- **[Apache Ozone](https://github.com/apache/ozone)** <a href="https://github.com/apache/ozone/stargazers"><img src="https://img.shields.io/github/stars/apache/ozone?style=social&color=white" alt="GitHub_Stars"/></a>  
  Scalable, redundant, distributed object store for big data workloads with S3 compatibility, bucket/key lifecycle management, and snapshot support.

- **[Ghostferry (Shopify)](https://github.com/Shopify/ghostferry)** <a href="https://github.com/Shopify/ghostferry/stargazers"><img src="https://img.shields.io/github/stars/Shopify/ghostferry?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source Go library for live-migrating and archiving large MySQL datasets between instances with minimal downtime.

- **[Piler (Open Source Email Archiver)](https://github.com/jsuto/piler)** <a href="https://github.com/jsuto/piler/stargazers"><img src="https://img.shields.io/github/stars/jsuto/piler?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source enterprise email archiving solution providing deduplicated storage, legal-hold retention rules, and e-discovery search for compliance audits.

---

## 🤝 How to Contribute

Contributions are welcome! Please open a Pull Request to add or update SaaS platforms or open-source projects. Keep descriptions factual, include official links, and follow the existing table/list formatting.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Data-Archival-Lifecycle-Management&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Data-Archival-Lifecycle-Management&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Data Archival & Lifecycle Management**! 🙏

If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute
- 📢 **Share** it with your data engineering, DBA, and compliance teams

You can also support ongoing maintenance and curation:

<a href="https://github.com/sponsors/ishandutta2007"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Sponsor%20on%20GitHub-ea4aaa?style=for-the-badge&logo=github-sponsors&logoColor=white" alt="Sponsor on GitHub"/></a>

---

## ⚖️ Disclaimer

Pricing, free-tier limits, company revenue/valuations, and GitHub Stars_Counts are accurate as of December 2026 and are subject to change. Always verify current terms on the respective vendor's official website.
