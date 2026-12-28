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
| `dsa-java-scala` | 100-question Java/Scala interview DSA catalog | Learning 03 foundation: P001-P020 implemented |
| [`scala-mastery`](https://github.com/rishabhtesla/scala-mastery) | Scala 3 language, OOP, FP, advanced types, collections and JVM concurrency | Learning 04 detailed course expanded; Scala 2.12 interop remains planned |
| `python-mastery` | Python 3.12 through FastAPI, SQLite, asyncio and testing | Learning 05 foundation published |
| `spring-backend-mastery` | Spring Core, Boot, MVC, JPA, security, REST, SOAP and Camel | Learning 06 foundation published |
| `spring-microservices-mastery` | Boundaries, idempotency, outbox, Saga and failure tests | Learning 07 foundation published |
| `event-driven-systems` | Kafka foundation, delivery semantics, idempotency, retry and DLT | Learning 08 foundation published |
| [`akka-distributed-systems`](https://github.com/rishabhtesla/akka-distributed-systems) | Akka Typed basics, protocols, TestKit, lifecycle, runtime patterns, Streams, persistence and sharding | Learning 09 course expanded; durable journal and multi-node cluster labs remain planned |
| [`spark-flink-data-engineering`](https://github.com/rishabhtesla/spark-flink-data-engineering) | Spark RDD/SQL, MLlib, GraphX, streaming/performance plus Flink | Learning 10 course expanded; EMR, durable streaming and production cluster labs remain planned |
| `react-typescript-geospatial` | React, TypeScript, Tailwind, testing, MapLibre and GeoJSON | Learning 11 foundation published |
| `databases-and-caching` | SQL, indexing, cache-aside, stampede, DynamoDB, pgvector and Trino concepts | Learning 12 foundation published |
| `aws-devops` | Docker, Kubernetes, GitLab CI, CDK and CloudFormation foundation | Learning 13 foundation published |
| [`genai-rag-mcp`](https://github.com/rishabhtesla/genai-rag-mcp) | Embeddings, RAG, Bedrock, LangChain, evaluation and MCP | Learning 14 foundation published |

## Detailed course maps

- [Java 7-year coverage](https://github.com/rishabhtesla/java-mastery/blob/main/COURSE_COVERAGE_7_YEARS.md): language, collections, Java versions, JDBC, concurrency, JVM, GC, security, build quality, and senior scenarios.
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

The canonical learning projects are published as public repositories in the `rishabhtesla` account. Each repository README begins with its chronological learning number, so they remain distinguishable from unrelated personal projects.
