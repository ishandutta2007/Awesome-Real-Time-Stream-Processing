# Awesome-Real-Time-Stream-Processing

# Top Real-Time Stream Processing Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Continuous Query Engines, Stream Processors & Real-Time SQL*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Real-Time Stream Processing**. These tools process unbounded data as it arrives—maintaining materialized views, running continuous aggregations, and routing events with sub-second latency—instead of waiting for batch windows to close.

**Examples** include Confluent Cloud (Flink), Redpanda, Materialize, RisingWave, Estuary Flow, Tinybird, Quix, Apache Flink, Kafka Streams, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source foundation**, though the tools serve different architectural roles. **Apache Flink** is the benchmark stream processor with the fastest and most stable failure recovery in independent benchmarking . **RisingWave** is a Postgres-compatible streaming database that keeps state on S3 and scales out as a distributed cluster . **Kafka Streams** is a library that runs inside your JVM without a cluster . **Arroyo** is a lightweight Rust engine (now Cloudflare-owned) for SQL pipelines . The gap versus SaaS is operational simplicity—managed Flink on Confluent, Redpanda Serverless, and Estuary Flow remove cluster management, while open-source Flink requires a dedicated team.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Confluent Cloud for Apache Flink](https://docs.confluent.io/cloud/current/flink/concepts/flink-billing.html)**  
  Serverless Flink SQL with **per-CFU-minute billing** ($0.0035/CFU-minute, ~$0.21/CFU-hour). Each statement has a 1 CFU-minute minimum; the compute pool scales elastically, and `MAX_CFU` caps spending. No Flink-specific networking fees for reading/writing Kafka, though standard Kafka networking rates apply . The most mature managed Flink offering, backed by the creators of Kafka.

- **[Redpanda Serverless](https://www.redpanda.com/blog/new-redpanda-serverless)**  
  Kafka-compatible streaming with **no JVM, no ZooKeeper, no KRaft**. Serverless tier offers 100 MB/s ingress, 300 MB/s egress, 5,000 partitions, and unlimited storage at $0.10/cluster-hour + $0.045/GB ingress + $0.04/GB egress. Claims ~46% more cost-efficient than Confluent Cloud Standard and ~58% more than Amazon MSK Serverless for a representative workload . Includes built-in Schema Registry and Redpanda Connect (CDC/streaming integrations) .

- **[Estuary Flow](https://estuary.dev/)**  
  Real-time streaming ETL and CDC platform with a built-in millisecond broker. Pricing: $0.50/GB data moved + $100/month per active connector after allowance. Free Forever plan: 10 GB/month and 2 active connector instances . Positioned for teams that want managed pipelines without assembling Kafka + Flink + connectors separately.

- **[Materialize Cloud](https://materialize.com/)**  
  Managed streaming database with incremental materialized views based on Timely and Differential Dataflow. Strong consistency guarantees and PostgreSQL wire compatibility. Self-managed Community edition is BSL 1.1 with a 24 GiB memory / 48 GiB disk cap; Cloud and Enterprise are quote-based .

- **[Tinybird](https://www.tinybird.co/)**  
  Managed real-time analytics API platform built on ClickHouse; ingest streams, write SQL, and publish endpoints. Not a general-purpose stream processor—focused on analytical APIs over event data.

- **[Quix](https://quix.io/)**  
  Managed stream processing platform for Python developers, built on Kafka and Flink concepts with a developer-friendly UI. Positioned for teams that want streaming without deep JVM/Flink expertise.

## Open-Source GitHub Projects

- **[Apache Flink](https://github.com/apache/flink)**  
  The benchmark open-source stream processor (Apache-2.0) with stateful computations, exactly-once semantics, and event-time processing. Independent fault-recovery benchmarking found Flink **fastest and most stable under failures** compared to Kafka Streams and Spark Structured Streaming . Supports per-event processing, timers, side outputs for late data, and two-phase-commit Kafka sinks for exactly-once delivery . **Operational cost**: requires a dedicated cluster and significant expertise.

- **[RisingWave](https://github.com/risingwavelabs/risingwave)**  
  Distributed streaming database (Apache-2.0, Rust) with **PostgreSQL wire compatibility**. State, tables, and materialized views live in object storage (S3) with a local cache; compute nodes are stateless, so scaling and recovery don't require moving state between machines. Native PostgreSQL/MySQL CDC, Iceberg integration, and a PostgreSQL dialect . The closest open-source alternative to Materialize for SQL-first streaming.

- **[Kafka Streams](https://kafka.apache.org/documentation/streams/)**  
  Client library (not a cluster) for building streaming applications directly on Kafka. Runs inside your JVM app; no separate processing cluster. `exactly_once_v2` is the recommended setting since Kafka 2.5 . **Trade-off**: scaling is tied to partition count, and sources/sinks are Kafka-only. Benchmarking showed performance instability after failures due to repartitioning strategy .

- **[Arroyo](https://github.com/ArroyoSystems/arroyo)**  
  Rust-native stream processing engine (Apache-2.0 / MIT) built on Apache Arrow and DataFusion, with SQL pipelines and a single-binary deployment. Acquired by Cloudflare in April 2025 and now powers SQL transformations in Cloudflare Pipelines. Latest tagged release is v0.15 (December 2025); commits continue but releases have slowed . Lightweight alternative to Flink for simpler SQL pipelines.

- **[Apache Spark Structured Streaming](https://spark.apache.org/docs/latest/structured-streaming-programming-guide.html)**  
  Micro-batch streaming on the Spark SQL engine. Latency floor ~100ms in micro-batch; Real-time Mode (stateless only) reached 63ms p50 in a laptop benchmark . Fault recovery is suitable but with higher event latency than Flink . **Best when you already run Spark** and can reuse DataFrame code and clusters.

### Additional Strong Open-Source Options

- **ksqlDB** — Streaming SQL on Kafka (Confluent Community License, not OSI-approved). Purpose-built for Kafka stream processing; license may matter for commercial redistribution.
- **Apache Beam** — Unified batch/streaming programming model portable across runners (Flink, Spark, Dataflow). A portability layer, not an engine itself.
- **Timeplus Proton** — Single-binary streaming SQL engine (Apache-2.0) with columnar analytics. Scale-out requires Timeplus Enterprise .

**Frameworks for building custom systems**: For **sub-second stateful processing with complex event-time logic**, **Apache Flink** is the strongest open-source choice, backed by independent fault-recovery benchmarks . For **SQL-first streaming with materialized views and PostgreSQL compatibility**, **RisingWave** offers distributed scale-out with S3-backed state . For **Kafka-to-Kafka microservices without a processing cluster**, **Kafka Streams** is the lowest-operational-overhead option . For **lightweight SQL pipelines**, **Arroyo** provides a single-binary Rust engine . For **managed operations without cluster ownership**, **Confluent Cloud Flink** or **Redpanda Serverless** abstract the infrastructure at per-minute or per-GB cost .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Stream processors vs. streaming databases**: Flink, Kafka Streams, Arroyo, and Spark are **processors**—they transform streams and write to sinks; you query results elsewhere. RisingWave and Materialize are **databases**—they maintain materialized views you query directly with SQL . These solve different problems.
- **Fault tolerance is not equal**: Flink showed the fastest and most stable recovery in independent benchmarking; Kafka Streams showed instability due to repartitioning; Spark had higher latency but suitable stability . Evaluate against your recovery time and consistency requirements.
- **Licensing varies**: RisingWave, Flink, Arroyo, and Spark are Apache-2.0. Materialize is BSL 1.1 (converts to Apache-2.0 after four years) with a resource-capped Community edition . ksqlDB uses the Confluent Community License. Verify compatibility before embedding.
- **Managed pricing units differ**: Confluent bills per CFU-minute ; Redpanda bills per cluster-hour + GB ingress/egress ; Estuary bills per GB moved + per active connector . The cheapest option depends on your statement complexity, data volume, and connector count.

---

**Made for data engineers, platform teams, and architects evaluating real-time stream processing infrastructure.**  
Let's make stream processing choices more open, benchmark-driven, and honestly scoped.
