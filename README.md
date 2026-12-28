# Learning 01: Interview Revision Hub

This repository is the navigation layer for a self-contained, runnable interview curriculum based on the technologies in Rishabh Pathak's resume.

## Goal

Each linked project acts as both a textbook and a laboratory. A topic is not considered learned until you can explain it, run it, modify it, break it, repair it, and pass its automated checks.

## Start here

1. Read [STUDY_METHOD.md](STUDY_METHOD.md).
2. Review [CURRICULUM.md](CURRICULUM.md).
3. Check the coverage status in [TECHNOLOGY_MATRIX.md](TECHNOLOGY_MATRIX.md).
4. Run `./scripts/doctor` to inspect the local toolchain and project folders.
5. Begin with [java-mastery](https://github.com/rishabhtesla/java-mastery), using its [7-year coverage map](https://github.com/rishabhtesla/java-mastery/blob/main/COURSE_COVERAGE_7_YEARS.md).
6. Record progress in [PROGRESS.md](PROGRESS.md).

## Repository plan

| Repository | Purpose | Status |
|---|---|---|
| [`java-mastery`](https://github.com/rishabhtesla/java-mastery) | Core Java, modern Java, design, JDBC, concurrency, JVM, security, testing, and senior troubleshooting | Learning 02 detailed course expanded through 30 chapters; Java 21 runtime labs remain version-specific |
| [`dsa-java-scala`](https://github.com/rishabhtesla/dsa-java-scala) | 100-question Java/Scala interview DSA catalog | P001–P020 are runnable bilingual packs; P021–P100 have detailed offline pattern cards and implementation roadmap |
| [`scala-mastery`](https://github.com/rishabhtesla/scala-mastery) | Scala 3 language, OOP, FP, advanced types, collections and JVM concurrency | Learning 04 detailed course expanded; Scala 2.12 interop remains planned |
| [`python-mastery`](https://github.com/rishabhtesla/python-mastery) | Python 3.12, FastAPI, persistence, concurrency, and senior backend design | Runnable foundation plus advanced offline guides; production PostgreSQL/cloud labs remain optional |
| [`spring-backend-mastery`](https://github.com/rishabhtesla/spring-backend-mastery) | Spring single-service backend, JPA, security, testing, API and operations | Runnable foundation plus senior production-design guides; external services remain optional labs |
| [`spring-microservices-masterclass`](https://github.com/rishabhtesla/spring-microservices-masterclass) | Canonical microservices curriculum: boundaries, reliability, platform, delivery, and senior design | One canonical path; durable platform infrastructure is clearly marked as future lab work |
| [`event-driven-systems`](https://github.com/rishabhtesla/event-driven-systems) | Delivery semantics, Kafka, retries, schema evolution, broker comparison, and operations | Runnable delivery/Kafka foundation plus senior offline guides; broker infrastructure labs remain optional |
| [`akka-distributed-systems`](https://github.com/rishabhtesla/akka-distributed-systems) | Akka Typed basics, protocols, TestKit, lifecycle, runtime patterns, Streams, persistence and sharding | Learning 09 course expanded; durable journal and multi-node cluster labs remain planned |
| [`spark-flink-data-engineering`](https://github.com/rishabhtesla/spark-flink-data-engineering) | Spark RDD/SQL, MLlib, GraphX, streaming/performance plus Flink | Learning 10 course expanded; EMR, durable streaming and production cluster labs remain planned |
| [`react-typescript-geospatial`](https://github.com/rishabhtesla/react-typescript-geospatial) | React, TypeScript, testing, accessibility, MapLibre, GeoJSON, and frontend design | Runnable local UI foundation plus senior offline guides; backend/tile infrastructure remains optional |
| [`databases-and-caching`](https://github.com/rishabhtesla/databases-and-caching) | SQL, transactions, query plans, caching, distributed data, vector and analytics systems | Runnable H2/cache models plus senior offline guides; service-backed labs remain optional |
| [`aws-devops`](https://github.com/rishabhtesla/aws-devops) | AWS identity/network/compute, Docker, Kubernetes, IaC, CI/CD, SRE, and delivery | Static/synthesis foundation plus credential-free senior guides; deployment labs are optional and authorized |
| [`genai-rag-mcp`](https://github.com/rishabhtesla/genai-rag-mcp) | Local RAG, evaluation, security, Bedrock integration boundary, LangChain, and MCP | Deterministic local foundation plus senior offline guides; hosted models/vector stores remain optional |

## Detailed course maps

- [Java 7-year coverage](https://github.com/rishabhtesla/java-mastery/blob/main/COURSE_COVERAGE_7_YEARS.md): language, collections, Java versions, JDBC, concurrency, JVM, GC, security, build quality, and senior scenarios.
- [DSA coverage](https://github.com/rishabhtesla/dsa-java-scala/blob/main/COVERAGE_MAP.md): runnable Java/Scala P001–P020, detailed P021–P100 pattern cards, and senior design drills.
- [Python coverage](https://github.com/rishabhtesla/python-mastery/blob/main/COVERAGE_MAP.md): Python fundamentals/FastAPI foundation plus advanced offline backend, async, data, and operations guides.
- [Spring Backend senior curriculum](https://github.com/rishabhtesla/spring-backend-mastery/blob/main/SENIOR_CURRICULUM.md): production data, API, security, cache, operations, delivery, and senior scenarios.
- [Canonical Microservices Masterclass](https://github.com/rishabhtesla/spring-microservices-masterclass/blob/main/course/CANONICAL_COURSE_MAP.md): distributed workflow, durability, testing, platform, operations, and design progression.
- [Event-Driven senior curriculum](https://github.com/rishabhtesla/event-driven-systems/blob/main/SENIOR_CURRICULUM.md): Kafka, schema, DLT/replay, broker choice, capacity, and senior failure scenarios.
- [React/TypeScript coverage](https://github.com/rishabhtesla/react-typescript-geospatial/blob/main/COVERAGE_MAP.md): runtime boundaries, accessibility, performance, geospatial correctness, and offline behavior.
- [Data and caching coverage](https://github.com/rishabhtesla/databases-and-caching/blob/main/COVERAGE_MAP.md): SQL plans, MVCC, cache correctness, distributed data, vector, and analytics systems.
- [AWS/DevOps coverage](https://github.com/rishabhtesla/aws-devops/blob/main/COVERAGE_MAP.md): identity, network, compute, SRE, IaC, Kubernetes, serverless, and release governance.
- [GenAI/RAG/MCP coverage](https://github.com/rishabhtesla/genai-rag-mcp/blob/main/COVERAGE_MAP.md): evaluation, retrieval lifecycle, RAG/MCP security, agent lifecycle, and LLMOps.
- [Scala syllabus coverage](https://github.com/rishabhtesla/scala-mastery/blob/main/COURSE_COVERAGE.md): basics, OOP, functional collections/laziness, type abstractions, JVM concurrency.
- [Akka syllabus coverage](https://github.com/rishabhtesla/akka-distributed-systems/blob/main/COURSE_COVERAGE.md): actor fundamentals, TestKit/lifecycle, runtime patterns, state machines/backoff, and distributed-system topics.
- [Spark syllabus coverage](https://github.com/rishabhtesla/spark-flink-data-engineering/blob/main/COURSE_COVERAGE.md): RDDs, SQL/Datasets, MLlib, GraphX, cluster submission, performance, and streaming.

These maps distinguish written lessons and local examples from remaining cloud/multi-node runtime labs.

## Curriculum principles

- **Mechanism before memorization:** explain how the feature works internally.
- **One command to verify:** every project exposes a repeatable test command.
- **Failure is part of the lesson:** each advanced topic includes a break/fix exercise.
- **Comments explain why:** code comments document invariants, trade-offs and failure risks, not obvious syntax.
- **Interview layers:** each topic has a short answer, a two-minute answer and a deep answer.
- **Evidence over claims:** a resume technology maps to runnable code and tests.
- **No hidden prerequisites:** required terms belong in a local glossary.

## Existing repositories

The repositories already present under `Documents/Learning/github` remain reference sources. New canonical projects will not overwrite them. Check source licenses and retain attribution before reusing material.

## Publishing status

The canonical learning projects are published in the `rishabhtesla` account. Access follows the visibility selected for each repository; every README begins with its chronological learning number so it remains distinguishable from unrelated personal projects.
