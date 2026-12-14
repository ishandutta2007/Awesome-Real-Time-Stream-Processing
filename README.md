# Awesome-Real-Time-Stream-Processing

![Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-✔-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/Stream%20Processing-Real--Time-58a6ff?style=flat-square&logo=apachekafka&logoColor=white" alt="Stream Processing"/>
  <img src="https://img.shields.io/badge/SaaS%20%26%20Open%20Source-Curated-a371f7?style=flat-square&logo=github&logoColor=white" alt="SaaS & Open Source"/>
  <img src="https://img.shields.io/badge/License-MIT-f78166?style=flat-square" alt="License"/>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" /></a>
</p>

## 🎯 Sector Overview & Market Dynamics

The **Real-Time Stream Processing** market is estimated at **$25-30B (2025)** spanning managed services, streaming databases, and open-source engines. The sector is **moderately concentrated** at the enterprise tier (Confluent, Databricks, Snowflake dominate managed Flink/Spark) but **highly fragmented** in the open-source/streaming-database layer where RisingWave, Materialize, Arroyo, and Timeplus compete on SQL ergonomics, storage architecture, and operational simplicity. No single winner-take-all dynamic exists—workload diversity (ETL vs. analytics vs. serving) sustains multiple viable categories.

---

## 📊 SaaS/Hosted Platforms

| Platform | Pricing (Specific) | Free Tier Limits | Company Size (Revenue/Valuation) | Type |
|----------|-------------------|------------------|----------------------------------|------|
| **[Confluent Cloud for Apache Flink](https://docs.confluent.io/cloud/current/flink/concepts/flink-billing.html)** | $0.0035/CFU-minute (~$0.21/CFU-hour); 1 CFU-min minimum per statement; elastic compute pool scaling | 30-day free trial with $400 credit; no permanent free tier | **~$960M ARR (2024) / ~$8.5B market cap** (NASDAQ: CFLT) | ☁️ Managed Flink |
| **[Redpanda Serverless](https://www.redpanda.com/blog/new-redpanda-serverless)** | $0.10/cluster-hour + $0.045/GB ingress + $0.04/GB egress; 100 MB/s write, 300 MB/s read, 5K partitions | Community Edition: free ≤50 CPU cores/corporate entity; Serverless: 30-day trial only | **~$1.3B valuation** (Series D 2024) / ~$50-100M ARR | ☁️ Kafka-compatible |
| **[Materialize Cloud](https://materialize.com/materialize-pricing/)** | $1.50/Compute Credit/hr (M.1-small = 6 credits = $9/hr); Storage $0.00004110/GB/hr; Network $0.12/GB | Self-managed Community (BSL 1.1): 24 GiB RAM / 48 GiB disk cap; Cloud: 30-day trial | **~$400M valuation** / ~$20-30M ARR | ☁️ Streaming Database |
| **[Tinybird](https://www.tinybird.co/pricing)** | Developer: $49/mo (0.5 vCPU, 25 GB); SaaS: Custom (up to 32 vCPU); Enterprise: Custom (dedicated) | Free: 0.25 vCPU, 10 GB storage, 1K req/day, shared infra | **~$300M valuation** / ~$10-20M ARR | ☁️ Real-time Analytics API |
| **[Estuary Flow](https://estuary.dev/pricing/)** | $0.50/GB data moved + $100/mo per connector instance ($50 after 6th) | **Free Forever**: 10 GB/mo + 2 connector instances indefinitely; Cloud trial: 30 days full access | **~$200-300M valuation** / ~$10-20M ARR | ☁️ Streaming ETL/CDC |
| **[Quix](https://quix.io/)** | Custom/Enterprise only (book demo); no public pricing | No permanent free tier; **quixSTREAMS** (open-source Python library) available | **~$100-200M valuation** / ~$5-10M ARR | ☁️ Python Stream Processing |

> **Sorting**: By company valuation/revenue (descending). Confluent dominates as the only public company; Redpanda leads the private unicorns.

---

## 🌟 Open-Source GitHub Projects

| Project | ⭐ GitHub_Stars | License | Description |
|---------|---------|---------|-------------|
| **[Apache Flink](https://github.com/apache/flink)** | [![GitHub Repo stars](https://img.shields.io/github/stars/apache/flink?style=social)](https://github.com/apache/flink/stargazers) | Apache-2.0 | Benchmark stream processor with stateful computations, exactly-once semantics, event-time processing. Fastest/most stable fault recovery in independent benchmarks. |
| **[RisingWave](https://github.com/risingwavelabs/risingwave)** | [![GitHub Repo stars](https://img.shields.io/github/stars/risingwavelabs/risingwave?style=social)](https://github.com/risingwavelabs/risingwave/stargazers) | Apache-2.0 | Distributed streaming database (Rust) with PostgreSQL wire compatibility. State in S3, stateless compute nodes, native CDC, Iceberg integration. |
| **[Apache Beam](https://github.com/apache/beam)** | [![GitHub Repo stars](https://img.shields.io/github/stars/apache/beam?style=social)](https://github.com/apache/beam/stargazers) | Apache-2.0 | Unified batch/streaming programming model portable across runners (Flink, Spark, Dataflow). Portability layer, not an engine itself. |
| **[Arroyo](https://github.com/ArroyoSystems/arroyo)** | [![GitHub Repo stars](https://img.shields.io/github/stars/ArroyoSystems/arroyo?style=social)](https://github.com/ArroyoSystems/arroyo/stargazers) | Apache-2.0 / MIT | Rust-native engine on Apache Arrow/DataFusion with SQL pipelines, single-binary deployment. Cloudflare-acquired (2025), powers Cloudflare Pipelines. |
| **[Timeplus Proton](https://github.com/timeplus-io/proton)** | [![GitHub Repo stars](https://img.shields.io/github/stars/timeplus-io/proton?style=social)](https://github.com/timeplus-io/proton/stargazers) | Apache-2.0 | Single-binary streaming SQL engine with columnar analytics. Scale-out requires Timeplus Enterprise. |
| **[ksqlDB](https://github.com/confluentinc/ksql)** | [![GitHub Repo stars](https://img.shields.io/github/stars/confluentinc/ksql?style=social)](https://github.com/confluentinc/ksql/stargazers) | Confluent Community License | Streaming SQL on Kafka. Purpose-built for Kafka stream processing; license not OSI-approved (may matter for commercial redistribution). |

> **Sorting**: By GitHub_Stars (descending). Stars_Badges link to each repo's stargazers page.

### Additional Strong Open-Source Options

- **Apache Spark Structured Streaming** — Micro-batch streaming on Spark SQL engine. Latency floor ~100ms; Real-time Mode (stateless) reached 63ms p50. Best when you already run Spark.
- **Apache Kafka Streams** — Client library (not a cluster) for Kafka-native streaming apps. Runs inside your JVM; `exactly_once_v2` recommended since Kafka 2.5. Scaling tied to partition count.
- **Feldera** — Incremental computation engine (Rust) for streaming SQL with strong consistency. Early-stage, research-backed.
- **DataFusion / Apache Arrow** — Query engine foundations used by Arroyo, RisingWave, InfluxDB IOx. Not a stream processor alone but critical ecosystem piece.

---

## 🧭 Framework Selection Guide

| If you need... | Best Choice |
|----------------|-------------|
| **Sub-second stateful processing with complex event-time logic** | **Apache Flink** — strongest open-source choice, backed by independent fault-recovery benchmarks |
| **SQL-first streaming with materialized views & PostgreSQL compatibility** | **RisingWave** — distributed scale-out with S3-backed state |
| **Kafka-to-Kafka microservices without a processing cluster** | **Kafka Streams** — lowest operational overhead |
| **Lightweight SQL pipelines, single-binary deployment** | **Arroyo** — Rust engine, Cloudflare-backed |
| **Managed operations without cluster ownership** | **Confluent Cloud Flink** or **Redpanda Serverless** — abstract infrastructure at per-minute or per-GB cost |
| **Real-time analytical APIs over event data** | **Tinybird** — managed ClickHouse, SQL → REST endpoints |
| **Streaming ETL/CDC with managed connectors** | **Estuary Flow** — millisecond broker, 200+ connectors |
| **Portable batch+stream pipelines across runners** | **Apache Beam** — write once, run on Flink/Spark/Dataflow |

---

## 🤝 How to Contribute

1. **Fork** the repo
2. **Add/edit entries** in `README.md` (follow existing format)
3. **Include**: name, link, 1–2 sentence description, SaaS or open-source, pricing/free tier specifics
4. **Submit PR** with a short explanation

⭐ **Star the repo** if you find it useful!

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Stream processors vs. streaming databases**: Flink, Kafka Streams, Arroyo, Spark are **processors**—they transform streams and write to sinks; you query results elsewhere. RisingWave, Materialize, Tinybird are **databases**—they maintain materialized views you query directly with SQL. These solve different problems.
- **Fault tolerance is not equal**: Flink showed fastest/most stable recovery in independent benchmarking; Kafka Streams showed instability due to repartitioning; Spark had higher latency but suitable stability. Evaluate against your recovery time and consistency requirements.
- **Licensing varies**: RisingWave, Flink, Arroyo, Spark, Beam, Proton are Apache-2.0. Materialize is BSL 1.1 (converts to Apache-2.0 after 4 years) with resource-capped Community edition. ksqlDB uses Confluent Community License. Verify compatibility before embedding.
- **Managed pricing units differ**: Confluent bills per CFU-minute; Redpanda bills per cluster-hour + GB ingress/egress; Estuary bills per GB moved + per active connector; Materialize bills per Compute Credit/hr; Tinybird bills per vCPU-second + storage. The cheapest option depends on your statement complexity, data volume, and connector count.

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Real-Time-Stream-Processing&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Real-Time-Stream-Processing&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Real-Time-Stream-Processing&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Real-Time-Stream-Processing&type=date&legend=top-left)

---

## ❤️ Support

Thank you for using **Awesome-Real-Time-Stream-Processing**! 🙏

If this list helped you evaluate stream processing infrastructure, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with your team and network
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this list curated, current, and honest. Let's make stream processing choices more open, benchmark-driven, and honestly scoped—together.

---

<div align="center">
  <strong>Made for data engineers, platform teams, and architects evaluating real-time stream processing infrastructure.</strong>
</div>
