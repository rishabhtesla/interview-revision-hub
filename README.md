# Learning 01: Interview Revision Hub

This repository is the navigation layer for a self-contained, runnable interview curriculum based on the technologies in Rishabh Pathak's resume.

## Goal

Each linked project acts as both a textbook and a laboratory. A topic is not considered learned until you can explain it, run it, modify it, break it, repair it, and pass its automated checks.

## Start here

1. Read [STUDY_METHOD.md](STUDY_METHOD.md).
2. Review [CURRICULUM.md](CURRICULUM.md).
3. Check the coverage status in [TECHNOLOGY_MATRIX.md](TECHNOLOGY_MATRIX.md).
4. Run `./scripts/doctor` to inspect the local toolchain and project folders.
5. Begin with the `java-mastery` repository.
6. Record progress in [PROGRESS.md](PROGRESS.md).

## Repository plan

| Repository | Purpose | Status |
|---|---|---|
| `java-mastery` | Core Java, Java 8, modern Java, concurrency, JVM and testing | Milestone 1 started |
| `dsa-java-scala` | 100-question Java/Scala interview DSA catalog | Learning 03 foundation: P001-P020 implemented |
| `scala-mastery` | Scala 3 language, FP, type classes and concurrency | Learning 04 foundation published |
| `python-mastery` | Python 3.12 through FastAPI, SQLite, asyncio and testing | Learning 05 foundation published |
| `spring-backend-mastery` | Spring Core, Boot, MVC, JPA, security, REST, SOAP and Camel | Learning 06 foundation published |
| `spring-microservices-mastery` | Boundaries, idempotency, outbox, Saga and failure tests | Learning 07 foundation published |
| `event-driven-systems` | Kafka foundation, delivery semantics, idempotency, retry and DLT | Learning 08 foundation published |
| `akka-distributed-systems` | Akka Typed, Streams, persistence and sharding | Learning 09 foundation published |
| `spark-flink-data-engineering` | Spark batch and Flink event-time foundations | Learning 10 foundation published |
| `react-typescript-geospatial` | React, TypeScript, Tailwind, testing, MapLibre and GeoJSON | Learning 11 foundation published |
| `databases-and-caching` | SQL, indexing, cache-aside, stampede, DynamoDB, pgvector and Trino concepts | Learning 12 foundation published |
| `aws-devops` | Docker, Kubernetes, GitLab CI, CDK and CloudFormation foundation | Learning 13 foundation published |
| [`genai-rag-mcp`](https://github.com/rishabhtesla/genai-rag-mcp) | Embeddings, RAG, Bedrock, LangChain, evaluation and MCP | Learning 14 foundation published |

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
