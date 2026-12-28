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

- Build a shared test-vector DSA repository and implement interview patterns in Java and Scala.
- Expand [Scala Mastery](https://github.com/rishabhtesla/scala-mastery) from values and types through OOP, inheritance/traits, collections, functions, laziness, ADTs, type classes, Scala 3 syntax, variance, path-dependent and higher-kinded types, and JVM concurrency.
- Keep Scala 3 language lessons separate from Scala 2.12 Spark binary dependencies.

### Milestone 3: Application development

- Build Python from package fundamentals to production-style FastAPI.
- Build a single Spring service before introducing distributed concerns.

### Milestone 4: Distributed backend

- Build Spring microservices progressively.
- Teach Kafka, RabbitMQ, SQS, delivery semantics and CDC.
- Expand [Akka Distributed Systems](https://github.com/rishabhtesla/akka-distributed-systems) from actor protocols and behaviors through child actors, supervision, TestKit, lifecycle/watch, timers, ask, stash, routers, dispatchers/mailboxes, Typed state machines, backoff, Streams, persistence and sharding.
- Keep multi-node cluster and durable journal labs separate from local actor examples.

### Milestone 5: Data, storage and frontend

- Expand [Spark/Flink Data Engineering](https://github.com/rishabhtesla/spark-flink-data-engineering) from RDDs and pair aggregations through DataFrames/Datasets/SQL, MLlib recommendations/regression/trees, GraphX/Pregel, DStreams versus Structured Streaming, cluster submission, memory, AQE, skew and partition tuning.
- Continue Flink event time, windows, state, checkpoints and recovery.
- Build a React/TypeScript geospatial dashboard.
- Add SQL, indexing, Redis, DynamoDB, pgvector and Trino labs.

### Milestone 6: Delivery and AI

- Build Docker, Kubernetes, AWS CDK/CloudFormation and GitLab CI labs.
- Build a measured RAG system with Bedrock, LangChain and an official MCP implementation.

## Integrated capstones

### Reliable Event Platform

Spring Boot, PostgreSQL, Kafka, RabbitMQ, Redis, Keycloak, observability, Docker, Kubernetes and CI/CD.

### Streaming Analytics Platform

Kafka, Scala, Akka, Flink, Spark, S3 and Parquet. It demonstrates per-key state, event time, checkpoint recovery, partition tuning and batch reconciliation.

### Interview Knowledge Assistant

FastAPI, React/TypeScript, PostgreSQL/pgvector, Bedrock, LangChain, evaluation, citations, AWS CDK and MCP.

## Scope rule

A repository owns a concept only when it provides:

- A local explanation.
- Runnable source code.
- Automated verification.
- At least one exercise.
- Interview revision material.
- A stated limitation.
