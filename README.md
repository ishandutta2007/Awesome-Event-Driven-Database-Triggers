# Awesome-Event-Driven-Database-Triggers

## Top Event-Driven Database Triggers Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Log-Based Change Data Capture (CDC), Transactional Outbox & Webhook Triggers, Serverless Edge Runtimes, Durable Step Workflows, Postgres `LISTEN/NOTIFY` Routers & Real-Time Reactive Sync*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Event-Driven Database Triggers**. These CDC engines, database webhook routers, serverless function runtimes, and durable workflow platforms turn database row mutations (`INSERT`, `UPDATE`, `DELETE`) into reliable asynchronous side effects—triggering HTTP webhooks, syncing search indexes and caches, invoking AI/ML pipelines, and orchestrating fault-tolerant multi-step sagas without coupling business logic to fragile SQL stored procedures.



**Examples** include MongoDB Atlas Triggers, Supabase Edge Functions & Database Webhooks, Firebase Cloud Functions, AWS Lambda (with DynamoDB Streams & EventBridge Pipes), Cloudflare Workers, Inngest Cloud, Trigger.dev Cloud, Temporal Cloud, Hasura Event Triggers, and Hookdeck (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, log-based CDC & database webhook routers (Debezium, pg_net, Sequin, Hasura GraphQL Engine, PeerDB, pg_ivm), self-hosted serverless & edge runtimes (Supabase, OpenFaaS, Knative Serving, Cloudflare workerd), durable step & event workflow engines (Inngest, Trigger.dev, Temporal, Restate), and real-time reactive sync engines (ElectricSQL, PowerSync, PocketBase, Appwrite) — ideal for backend architects, distributed systems engineers, database specialists, and full-stack developers.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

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



## Open-Source GitHub Projects



- **[Debezium (`debezium/debezium`)](https://github.com)**  

  Flagship open-source distributed Change Data Capture (CDC) platform tailing transaction logs (WAL/binlog/oplog) from PostgreSQL, MySQL, MongoDB, Oracle, and SQL Server to emit low-latency row-change events into Kafka, NATS, or HTTP sinks.



- **[Hasura GraphQL Engine (`hasura/graphql-engine`)](https://github.com)**  

  Leading open-source engine providing built-in **Event Triggers** that capture `INSERT`, `UPDATE`, and `DELETE` mutations in PostgreSQL/SQL Server via transactional outbox tables and deliver signed HTTP webhooks with retries.



- **[Supabase Self-Hosted (`supabase/supabase`) & `pg_net` (`supabase/pg_net`)](https://github.com)**  

  Open-source Firebase alternative combining Deno Edge Functions, PostgreSQL logical replication (`Realtime`), and the `pg_net` async non-blocking HTTP extension for firing webhooks directly from Postgres triggers.



- **[Sequin (`sequinstream/sequin`)](https://github.com)**  

  Modern, high-throughput open-source Change Data Capture (CDC) engine written in Elixir that streams PostgreSQL changes and backfills into Kafka, SQS, NATS, Redis, and HTTP webhooks with exact-once semantics.



- **[Inngest (`inngest/inngest`)](https://github.com)**  

  Open-source event-driven durable execution engine and local dev server allowing engineers to react to database events with multi-step workflows, concurrency limits, debouncing, and automatic retries.



- **[Trigger.dev (`triggerdotdev/trigger.dev`)](https://github.com)**  

  Developer-first open-source background jobs and event-driven task framework for TypeScript featuring zero-timeout durable steps, queues, and real-time run observability.



- **[Temporal (`temporalio/temporal`)](https://github.com)**  

  Industry-standard open-source durable execution platform orchestrating resilient transactional outbox pollers, multi-database compensation sagas, and stateful event workflows.



- **[Restate (`restatedev/restate`)](https://github.com)**  

  Lightweight, single-binary open-source durable execution engine written in Rust turning Kafka events, HTTP webhooks, and database mutations into resilient, stateful distributed workflows.



- **[Cloudflare `workerd` (`cloudflare/workerd`)](https://github.com)**  

  The open-source JavaScript/WebAssembly runtime powering Cloudflare Workers—enabling teams to self-host ultra-fast V8 isolate serverless functions for webhook and event processing.



- **[Knative Serving & Eventing (`knative/eventing`)](https://github.com)**  

  CNCF open-source Kubernetes-native serverless runtime and CloudEvents broker routing database CDC events to autoscaling (`0 -> N`) container functions.



- **[OpenFaaS (`openfaas/faas`) & Fission (`fission/fission`)](https://github.com)**  

  Popular open-source Functions-as-a-Service (FaaS) frameworks for Kubernetes enabling teams to deploy event-triggered Python, Go, Node.js, and Rust functions with built-in queue workers.



- **[PocketBase (`pocketbase/pocketbase`)](https://github.com)**  

  Ultra-popular single-binary open-source backend in Go combining embedded SQLite with real-time SSE subscriptions and Go/JavaScript `OnRecordAfterCreate/Update/Delete` lifecycle hooks.



- **[Appwrite (`appwrite/appwrite`)](https://github.com)**  

  Comprehensive self-hosted open-source Backend-as-a-Service (BaaS) featuring Docker-isolated Serverless Functions triggered automatically by database document events, auth events, and CRON schedules.



- **[ElectricSQL (`electric-sql/electric`)](https://github.com)**  

  High-performance open-source PostgreSQL sync engine consuming Postgres logical replication streams to push real-time partial-table subsets over HTTP to local-first apps and reactive workers.



- **[PowerSync (`powersync-ja/powersync-service`)](https://github.com)**  

  Open-source sync layer bridging PostgreSQL and MongoDB change streams directly into client-side SQLite databases for instant offline-first mobile and web reactivity.



- **[PeerDB (`PeerDB-io/peerdb`)](https://github.com)**  

  Fast, PostgreSQL-native open-source CDC and data-movement engine written in Go streaming high-volume Postgres logical replication slots into ClickHouse, Kafka, S3, and Snowflake.



- **[Watermill (`ThreeDotsLabs/watermill`)](https://github.com)**  

  Idiomatic open-source Go library featuring a dedicated **SQL Outbox Forwarder** that tails transactional database outbox tables and publishes guaranteed events to Kafka, NATS, RabbitMQ, or HTTP.



- **[River (`riverqueue/river`) & Graphile Worker (`graphile/worker`)](https://github.com)**  

  High-performance open-source PostgreSQL-native job queues (`SKIP LOCKED` + `LISTEN/NOTIFY`) allowing triggers or application transactions to enqueue guaranteed background jobs atomically.



- **[Convoy (`frain-dev/convoy`) & Outpost (`hookdeck/outpost`)](https://github.com)**
