# Curriculum

## Track dependencies

```text
Java Mastery ──┬──> DSA Java/Scala ──> Scala Mastery ──> Spark/Akka
               └──> Spring Backend ──> Spring Microservices
Python Mastery ──────────────────────> GenAI/RAG/MCP
Event-Driven Systems ──┬──> Spring Microservices
                       ├──> Akka Distributed Systems
                       └──> Spark/Flink Data Engineering
React/TypeScript ────────────────────> Full-stack capstones
Databases/Caching ──┬──> Backend and Microservices
                    └──> GenAI/RAG/MCP
AWS/DevOps supports every deployment track.
```

## Milestones

### Milestone 1: Curriculum foundation and Java

- Create the common textbook format.
- Cover Java language semantics, OOP/SOLID, collections/generics, streams, time APIs, I/O, errors, testing, and build foundations.
- Expand [Java Mastery](https://github.com/rishabhtesla/java-mastery) through design patterns, JDBC transactions, concurrency coordination/executors, Java 21 guidance, class loading, GC/JFR diagnostics, security, Maven/JMH, and senior incident scenarios.
- Establish Maven, JUnit 5 and repeatable scripts.

### Milestone 2: Coding interviews and Scala

- Build a shared test-vector DSA repository and implement interview patterns in Java and Scala. The catalog remains 100 problems: P001–P020 are runnable bilingual packs; P021–P100 are detailed offline cards until individually implemented.
- Expand [Scala Mastery](https://github.com/rishabhtesla/scala-mastery) from values and types through OOP, inheritance/traits, collections, functions, laziness, ADTs, type classes, Scala 3 syntax, variance, path-dependent and higher-kinded types, and JVM concurrency.
- Keep Scala 3 language lessons separate from Scala 2.12 Spark binary dependencies.

### Milestone 3: Application development

- Build Python from package fundamentals to production-style FastAPI, then use its advanced offline modules for object model, async/process policy, PostgreSQL/migrations, secure APIs, testing/types/observability, delivery, and senior scenarios.
- Build a single Spring service before introducing distributed concerns, then use Spring Backend Mastery for data, API, security, cache, operations, CI, and senior design depth.

### Milestone 4: Distributed backend

- Use [Spring Microservices Masterclass](https://github.com/rishabhtesla/spring-microservices-masterclass) as the one canonical microservices curriculum. It owns service boundaries, durable workflow design, outbox/inbox, saga/reconciliation, platform composition, and delivery guidance.
- Use Event-Driven Systems for Kafka/RabbitMQ/SQS/CDC semantics, schemas, DLT/replay, capacity, and broker operations. Do not duplicate broker depth in the masterclass.
- Keep multi-node, cloud, and durable-infrastructure labs explicitly optional until their own runnable implementation and tests exist.
- Expand [Akka Distributed Systems](https://github.com/rishabhtesla/akka-distributed-systems) from actor protocols and behaviors through child actors, supervision, TestKit, lifecycle/watch, timers, ask, stash, routers, dispatchers/mailboxes, Typed state machines, backoff, Streams, persistence and sharding.

### Milestone 5: Data, storage and frontend

- Expand [Spark/Flink Data Engineering](https://github.com/rishabhtesla/spark-flink-data-engineering) from RDDs and pair aggregations through DataFrames/Datasets/SQL, MLlib recommendations/regression/trees, GraphX/Pregel, DStreams versus Structured Streaming, cluster submission, memory, AQE, skew and partition tuning.
- Continue Flink event time, windows, state, checkpoints and recovery.
- Build React/TypeScript/geospatial fundamentals, then use advanced offline guides for runtime validation, accessibility, performance, geospatial correctness, caching, and senior scenarios.
- Add database/cache curriculum from SQL plans and MVCC through Redis/cache correctness, distributed data, vector retrieval, analytics, capacity, and recovery.

### Milestone 6: Delivery and AI

- Build Docker, Kubernetes, AWS identity/network/compute, CDK/CloudFormation, GitLab CI, SRE, release-governance, and incident-design guides with credential-free defaults.
- Build a measured RAG system with local evaluation, retrieval/index lifecycle, security, Bedrock/LangChain boundaries, and MCP lifecycle guidance. Hosted providers remain optional integrations.

## Integrated capstones

### Reliable Event Platform

Spring Boot, PostgreSQL, Kafka, RabbitMQ, Redis, Keycloak, observability, Docker, Kubernetes and CI/CD.

### Streaming Analytics Platform

Kafka, Scala, Akka, Flink, Spark, S3 and Parquet. It demonstrates per-key state, event time, checkpoint recovery, partition tuning and batch reconciliation.

### Interview Knowledge Assistant

FastAPI, React/TypeScript, PostgreSQL/pgvector, Bedrock, LangChain, evaluation, citations, AWS CDK and MCP.

## Scope rule

A **runnable or applied** repository claim requires:

- A local explanation.
- Runnable source code.
- Automated verification.
- At least one exercise.
- Interview revision material.
- A stated limitation.

A **written-guide** claim may teach a production design, trade-off, or external-service scenario without local infrastructure, but it must label that state explicitly and never imply a cloud/container/production integration has been executed.
