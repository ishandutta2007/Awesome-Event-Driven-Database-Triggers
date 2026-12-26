<p align="center">
  <img src="assets/banner.svg" alt="Awesome Event-Driven Database Triggers Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Event-Driven-Database-Triggers/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Event-Driven-Database-Triggers/commits/main"><img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Event-Driven-Database-Triggers?style=flat-square" alt="Last Commit" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# ⚡ Awesome Event-Driven Database Triggers

> **Curated List of SaaS/Commercial Platforms & Open-Source GitHub Projects for Event-Driven Database Triggers, Change Data Capture (CDC), Transactional Outbox, Webhook Routers & Durable Workflows**

*Focused on Log-Based Change Data Capture (CDC), Transactional Outbox & Webhook Triggers, Serverless Edge Runtimes, Durable Step Workflows, Postgres `LISTEN/NOTIFY` Routers & Real-Time Reactive Sync*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Event-Driven Database Triggers**. These CDC engines, database webhook routers, serverless function runtimes, and durable workflow platforms turn database row mutations (`INSERT`, `UPDATE`, `DELETE`) into reliable asynchronous side effects—triggering HTTP webhooks, syncing search indexes and caches, invoking AI/ML pipelines, and orchestrating fault-tolerant multi-step sagas without coupling business logic to fragile SQL stored procedures.

**Examples** include AWS Lambda (with DynamoDB Streams & EventBridge Pipes), Firebase Cloud Functions, Cloudflare Workers, MongoDB Atlas Triggers, Temporal Cloud, Supabase Edge Functions & Database Webhooks, Hasura Event Triggers, Inngest Cloud, Trigger.dev Cloud, and Hookdeck.

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, log-based CDC & database webhook routers (Debezium, Sequin, Hasura GraphQL Engine, PeerDB, Svix, Convoy, Outpost), self-hosted serverless & edge runtimes (Supabase, OpenFaaS, Knative Eventing, Cloudflare `workerd`), durable step & event workflow engines (Kestra, Temporal, Windmill, Trigger.dev, Inngest, Restate), and real-time reactive sync & Postgres queue engines (PocketBase, Appwrite, ElectricSQL, PowerSync, PGMQ, River, pg-boss, Watermill) — ideal for backend architects, distributed systems engineers, database specialists, and full-stack developers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

- **Estimated Market Size:** The broader event-driven architecture, Change Data Capture (CDC), and serverless/workflow orchestration market is estimated at **$12B–$18B+ globally** (2025–2026), growing at ~18%–22% CAGR as enterprises replace batch ETL and polling with real-time database event streams and AI-agent workflows.
- **Market Structure:** The sector is **moderately fragmented** rather than winner-take-all—hyperscalers (AWS, Google Cloud, Cloudflare) dominate raw serverless compute, while specialized platforms (MongoDB, Temporal, Supabase, Hasura, Inngest, Trigger.dev, Hookdeck) capture high-value developer experience, durable execution, and webhook-routing niches.

---

## ☁️ SaaS / Hosted Platforms

| Product | Description | Pricing (Starting Paid Tier) | Free Tier Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[AWS Lambda (with DynamoDB Streams, RDS & EventBridge Pipes)](https://amazon.com)** | Industry-benchmark serverless compute service consuming ordered database change streams, Aurora triggers, and EventBridge Pipes with automatic scaling and dead-letter queues. | $0.20 per 1M requests + $0.0000166667 per GB-second (x86) | 1M requests/mo, 400,000 GB-seconds compute/mo, 100 GB HTTP response streaming/mo (permanent) | ~$2.3T+ market cap (Amazon) / $100B+ AWS annual revenue |
| **[Firebase Cloud Functions (Firestore & Realtime DB Triggers)](https://google.com)** | Serverless event-driven compute framework executing Node.js/Python handlers automatically on Cloud Firestore document writes, Realtime Database events, and Auth user lifecycle triggers. | Blaze pay-as-you-go: $0.40 per 1M invocations (after free quota) | Requires Blaze plan; 2M invocations/mo, 400,000 GB-seconds, 200,000 GHz-seconds, 5 GB egress/mo | ~$2.2T+ market cap (Alphabet/Google) / $350B+ annual revenue |
| **[Cloudflare Workers (with D1, Queues & Workflows)](https://cloudflare.com)** | Ultra-low-latency V8 isolate edge runtime integrating Cloudflare D1 SQLite databases, durable multi-step Cloudflare Workflows, and guaranteed-delivery Queues. | $5/mo (Workers Paid plan: 10M requests/mo included) | 100,000 requests/day, 10 ms CPU time/invocation, 128 MB RAM, 100 Workers | ~$40B+ market cap / $1.7B+ annual revenue |
| **[MongoDB Atlas Triggers](https://mongodb.com)** | Serverless event-driven execution engine built into MongoDB Atlas reacting in real time to document `insert`, `update`, `delete`, and `replace` change streams as well as scheduled CRON events. | $2.00 per 1M requests (first 25M) + $10 per 500 runtime hours | 50,000 requests/day, 25 compute hours/day, 0.5 GB data transfer/day (shared per project) | ~$25B+ market cap / $2B+ annual revenue |
| **[Temporal Cloud](https://temporal.io)** | Mission-critical durable execution service guaranteeing fault-tolerant, stateful multi-service sagas and transactional outbox workflows across distributed databases. | $50 per 1M Actions + active/retained storage per GB-hour | $150 free trial credits for 90 days + $5/mo recurring usage credit & $5/mo support credit (Developer plan) | $12.55B valuation / $250M+ ARR |
| **[Supabase Edge Functions & Database Webhooks](https://supabase.com)** | Globally distributed Deno/TypeScript serverless runtime paired with asynchronous PostgreSQL triggers (`pg_net`) to fire HTTP webhooks and background jobs on table changes. | $25/mo (Pro plan: 2M invocations/mo included, then $2 per 1M) | 500,000 invocations/mo, 100 functions, 256 MB RAM, 150s wall-clock limit | $10.5B valuation / $250M+ ARR |
| **[Hasura Cloud (Hasura Event Triggers & DDN)](https://hasura.io)** | Instant GraphQL and data-delivery engine featuring atomic, guaranteed-delivery HTTP Event Triggers on PostgreSQL, SQL Server, and MySQL row mutations. | Pay-as-you-go (Professional): hourly project runtime + $0.13/GB data passthrough | 3M API requests/mo, 100 MB data passthrough/mo, 3 projects, 2 data sources/project | $1B+ valuation / $40M+ ARR |
| **[Inngest Cloud](https://inngest.com)** | Event-driven durable workflow platform enabling developers to fan out database change events into multi-step, rate-limited, automatically retried TypeScript and Python functions. | $99/mo (Pro plan) | 50,000 executions/mo, 500,000 events/mo, 5 concurrent steps, 5 seats, 24h log retention | $100M–$250M est. valuation / ~$34M funding |
| **[Trigger.dev Cloud](https://trigger.dev)** | Managed background-jobs and event-driven workflow platform executing long-running TypeScript tasks triggered by database webhooks, Supabase/Prisma hooks, and scheduled intervals. | $10/mo (Hobby plan) | $5/mo free compute credits, 20 concurrent runs, unlimited tasks, 5 team members, 1-day log retention | $41M–$170M est. valuation / ~$2.7M ARR |
| **[Hookdeck](https://hookdeck.com)** | Event gateway and asynchronous message queue buffering, filtering, transforming, and reliably delivering database webhooks to downstream serverless consumers with dead-letter recovery. | $39/mo (Team plan for Event Gateway) | 10,000 events/mo, 3-day event retention, 1 user seat, 5 events/sec throughput | <$5M est. valuation / ~$880K ARR ($5.5M funding) |

---

## 🛠️ Open-Source GitHub Projects

*(Sorted descending by GitHub_Stars_Count)*

- **[Supabase Self-Hosted (`supabase/supabase`) & `pg_net` (`supabase/pg_net`)](https://github.com/supabase/supabase)** [![GitHub_Stars](https://img.shields.io/github/stars/supabase/supabase?style=social&color=white)](https://github.com/supabase/supabase/stargazers)  
  Open-source Firebase alternative combining Deno Edge Functions, PostgreSQL logical replication (`Realtime`), and the `pg_net` async non-blocking HTTP extension for firing webhooks directly from Postgres triggers.

- **[PocketBase (`pocketbase/pocketbase`)](https://github.com/pocketbase/pocketbase)** [![GitHub_Stars](https://img.shields.io/github/stars/pocketbase/pocketbase?style=social&color=white)](https://github.com/pocketbase/pocketbase/stargazers)  
  Ultra-popular single-binary open-source backend in Go combining embedded SQLite with real-time SSE subscriptions and Go/JavaScript `OnRecordAfterCreate/Update/Delete` lifecycle hooks.

- **[Appwrite (`appwrite/appwrite`)](https://github.com/appwrite/appwrite)** [![GitHub_Stars](https://img.shields.io/github/stars/appwrite/appwrite?style=social&color=white)](https://github.com/appwrite/appwrite/stargazers)  
  Comprehensive self-hosted open-source Backend-as-a-Service (BaaS) featuring Docker-isolated Serverless Functions triggered automatically by database document events, auth events, and CRON schedules.

- **[Hasura GraphQL Engine (`hasura/graphql-engine`)](https://github.com/hasura/graphql-engine)** [![GitHub_Stars](https://img.shields.io/github/stars/hasura/graphql-engine?style=social&color=white)](https://github.com/hasura/graphql-engine/stargazers)  
  Leading open-source engine providing built-in **Event Triggers** that capture `INSERT`, `UPDATE`, and `DELETE` mutations in PostgreSQL/SQL Server via transactional outbox tables and deliver signed HTTP webhooks with retries.

- **[Kestra (`kestra-io/kestra`)](https://github.com/kestra-io/kestra)** [![GitHub_Stars](https://img.shields.io/github/stars/kestra-io/kestra?style=social&color=white)](https://github.com/kestra-io/kestra/stargazers)  
  Open-source, event-driven orchestration and scheduling platform supporting real-time database triggers, CDC stream listeners, and declarative YAML workflows at scale.

- **[OpenFaaS (`openfaas/faas`)](https://github.com/openfaas/faas)** [![GitHub_Stars](https://img.shields.io/github/stars/openfaas/faas?style=social&color=white)](https://github.com/openfaas/faas/stargazers)  
  Popular open-source Functions-as-a-Service (FaaS) framework for Kubernetes enabling teams to deploy event-triggered Python, Go, Node.js, and Rust functions with built-in queue workers.

- **[Temporal (`temporalio/temporal`)](https://github.com/temporalio/temporal)** [![GitHub_Stars](https://img.shields.io/github/stars/temporalio/temporal?style=social&color=white)](https://github.com/temporalio/temporal/stargazers)  
  Industry-standard open-source durable execution platform orchestrating resilient transactional outbox pollers, multi-database compensation sagas, and stateful event workflows.

- **[Windmill (`windmill-labs/windmill`)](https://github.com/windmill-labs/windmill)** [![GitHub_Stars](https://img.shields.io/github/stars/windmill-labs/windmill?style=social&color=white)](https://github.com/windmill-labs/windmill/stargazers)  
  Open-source developer platform and workflow engine that turns scripts (TypeScript, Python, Go, Bash, SQL) into durable event-triggered endpoints, webhook handlers, and background jobs.

- **[Trigger.dev (`triggerdotdev/trigger.dev`)](https://github.com/triggerdotdev/trigger.dev)** [![GitHub_Stars](https://img.shields.io/github/stars/triggerdotdev/trigger.dev?style=social&color=white)](https://github.com/triggerdotdev/trigger.dev/stargazers)  
  Developer-first open-source background jobs and event-driven task framework for TypeScript featuring zero-timeout durable steps, queues, and real-time run observability.

- **[Debezium (`debezium/debezium`)](https://github.com/debezium/debezium)** [![GitHub_Stars](https://img.shields.io/github/stars/debezium/debezium?style=social&color=white)](https://github.com/debezium/debezium/stargazers)  
  Flagship open-source distributed Change Data Capture (CDC) platform tailing transaction logs (WAL/binlog/oplog) from PostgreSQL, MySQL, MongoDB, Oracle, and SQL Server to emit low-latency row-change events into Kafka, NATS, or HTTP sinks.

- **[ElectricSQL (`electric-sql/electric`)](https://github.com/electric-sql/electric)** [![GitHub_Stars](https://img.shields.io/github/stars/electric-sql/electric?style=social&color=white)](https://github.com/electric-sql/electric/stargazers)  
  High-performance open-source PostgreSQL sync engine consuming Postgres logical replication streams to push real-time partial-table subsets over HTTP to local-first apps and reactive workers.

- **[Watermill (`ThreeDotsLabs/watermill`)](https://github.com/ThreeDotsLabs/watermill)** [![GitHub_Stars](https://img.shields.io/github/stars/ThreeDotsLabs/watermill?style=social&color=white)](https://github.com/ThreeDotsLabs/watermill/stargazers)  
  Idiomatic open-source Go library featuring a dedicated **SQL Outbox Forwarder** that tails transactional database outbox tables and publishes guaranteed events to Kafka, NATS, RabbitMQ, or HTTP.

- **[Cloudflare `workerd` (`cloudflare/workerd`)](https://github.com/cloudflare/workerd)** [![GitHub_Stars](https://img.shields.io/github/stars/cloudflare/workerd?style=social&color=white)](https://github.com/cloudflare/workerd/stargazers)  
  The open-source JavaScript/WebAssembly runtime powering Cloudflare Workers—enabling teams to self-host ultra-fast V8 isolate serverless functions for webhook and event processing.

- **[Inngest (`inngest/inngest`)](https://github.com/inngest/inngest)** [![GitHub_Stars](https://img.shields.io/github/stars/inngest/inngest?style=social&color=white)](https://github.com/inngest/inngest/stargazers)  
  Open-source event-driven durable execution engine and local dev server allowing engineers to react to database events with multi-step workflows, concurrency limits, debouncing, and automatic retries.

- **[River (`riverqueue/river`)](https://github.com/riverqueue/river)** [![GitHub_Stars](https://img.shields.io/github/stars/riverqueue/river?style=social&color=white)](https://github.com/riverqueue/river/stargazers)  
  High-performance open-source PostgreSQL-native job queue (`SKIP LOCKED` + `LISTEN/NOTIFY`) in Go allowing triggers or application transactions to enqueue guaranteed background jobs atomically.

- **[PGMQ (`pgmq/pgmq`)](https://github.com/pgmq/pgmq)** [![GitHub_Stars](https://img.shields.io/github/stars/pgmq/pgmq?style=social&color=white)](https://github.com/pgmq/pgmq/stargazers)  
  Lightweight open-source PostgreSQL message queue extension (AWS SQS/RSMQ-inspired) enabling SQL triggers and transactions to push durable messages with visibility timeouts directly inside Postgres.

- **[Restate (`restatedev/restate`)](https://github.com/restatedev/restate)** [![GitHub_Stars](https://img.shields.io/github/stars/restatedev/restate?style=social&color=white)](https://github.com/restatedev/restate/stargazers)  
  Lightweight, single-binary open-source durable execution engine written in Rust turning Kafka events, HTTP webhooks, and database mutations into resilient, stateful distributed workflows.

- **[pg-boss (`timgit/pg-boss`)](https://github.com/timgit/pg-boss)** [![GitHub_Stars](https://img.shields.io/github/stars/timgit/pg-boss?style=social&color=white)](https://github.com/timgit/pg-boss/stargazers)  
  Battle-tested open-source Node.js job queue backed by PostgreSQL `SKIP LOCKED`, ideal for transactional outbox and trigger-enqueued background jobs without external brokers.

- **[Svix (`svix/svix-webhooks`)](https://github.com/svix/svix-webhooks)** [![GitHub_Stars](https://img.shields.io/github/stars/svix/svix-webhooks?style=social&color=white)](https://github.com/svix/svix-webhooks/stargazers)  
  Open-source enterprise-grade webhook sending service in Rust providing reliable delivery, exponential-backoff retries, cryptographic signing, and rate limiting for outbound database events.

- **[PeerDB (`PeerDB-io/peerdb`)](https://github.com/PeerDB-io/peerdb)** [![GitHub_Stars](https://img.shields.io/github/stars/PeerDB-io/peerdb?style=social&color=white)](https://github.com/PeerDB-io/peerdb/stargazers)  
  Fast, PostgreSQL-native open-source CDC and data-movement engine written in Go streaming high-volume Postgres logical replication slots into ClickHouse, Kafka, S3, and Snowflake.

- **[Convoy (`frain-dev/convoy`)](https://github.com/frain-dev/convoy)** [![GitHub_Stars](https://img.shields.io/github/stars/frain-dev/convoy?style=social&color=white)](https://github.com/frain-dev/convoy/stargazers)  
  High-performance open-source webhooks gateway for ingesting, filtering, rate-limiting, and reliably delivering millions of database-driven webhook events.

- **[Sequin (`sequinstream/sequin`)](https://github.com/sequinstream/sequin)** [![GitHub_Stars](https://img.shields.io/github/stars/sequinstream/sequin?style=social&color=white)](https://github.com/sequinstream/sequin/stargazers)  
  Modern, high-throughput open-source Change Data Capture (CDC) engine written in Elixir that streams PostgreSQL changes and backfills into Kafka, SQS, NATS, Redis, and HTTP webhooks with exact-once semantics.

- **[Knative Eventing (`knative/eventing`)](https://github.com/knative/eventing)** [![GitHub_Stars](https://img.shields.io/github/stars/knative/eventing?style=social&color=white)](https://github.com/knative/eventing/stargazers)  
  CNCF open-source Kubernetes-native serverless runtime and CloudEvents broker routing database CDC events to autoscaling (`0 -> N`) container functions.

- **[Outpost (`hookdeck/outpost`)](https://github.com/hookdeck/outpost)** [![GitHub_Stars](https://img.shields.io/github/stars/hookdeck/outpost?style=social&color=white)](https://github.com/hookdeck/outpost/stargazers)  
  Open-source outbound event & webhook delivery infrastructure built for routing database and application events to customer-configured destinations.

- **[PowerSync (`powersync-ja/powersync-service`)](https://github.com/powersync-ja/powersync-service)** [![GitHub_Stars](https://img.shields.io/github/stars/powersync-ja/powersync-service?style=social&color=white)](https://github.com/powersync-ja/powersync-service/stargazers)  
  Open-source sync layer bridging PostgreSQL and MongoDB change streams directly into client-side SQLite databases for instant offline-first mobile and web reactivity.

---

## 🤝 How to Contribute

Contributions are welcome! Please open a Pull Request to add or update SaaS platforms, open-source CDC/trigger projects, or pricing/star-count details. Keep descriptions factual, concise, and link to official documentation or repositories.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Event-Driven-Database-Triggers&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Event-Driven-Database-Triggers&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Event-Driven Database Triggers**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your engineering team or community
- ☕ **[Buying me a coffee / Sponsoring on GitHub](https://github.com/sponsors/ishandutta2007)**

---

## ⚠️ Disclaimer

This list is curated for educational and architectural reference purposes. Pricing, free tier limits, company valuations, and GitHub_Stars_Counts are point-in-time snapshots and may change over time. Always verify current terms and quotas on each provider's official website.
