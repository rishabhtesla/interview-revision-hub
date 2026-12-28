# Technology Coverage Matrix

Status meanings:

- **Planned:** repository not started.
- **Foundation:** basic runnable examples exist.
- **Applied:** realistic implementation and tests exist.
- **Interview-ready:** applied implementation, failure labs and revision material exist.

| Resume area | Planned owner | Current status |
|---|---|---|
| Java 8/11/17/21+ | [`java-mastery`](https://github.com/rishabhtesla/java-mastery) | Detailed written coverage through Java 21 guidance; executable baseline is Java 17, with Java 21 runtime labs intentionally separate |
| Concurrency, JMM and JVM tuning | `java-mastery` | Applied local examples for executors, locking, volatile, atomics, JDBC boundaries, and security; GC/JFR/virtual-thread production labs remain planned |
| DSA in Java and Scala | `dsa-java-scala` | Applied foundation: 20 bilingual interview problems; 100-problem catalog in progress |
| Scala 2.12 and Scala 3 | [`scala-mastery`](https://github.com/rishabhtesla/scala-mastery) | Scala 3 course expanded through OOP, FP/laziness, advanced types, Futures and JVM concurrency; Scala 2.12/2.13 interop still planned |
| Python and FastAPI | `python-mastery` | Foundation published: core Python, SQLite, asyncio, testing and FastAPI |
| Spring Boot, MVC, JPA and Hibernate | `spring-backend-mastery` | Foundation published: REST, JPA, transactions, tests, security and observability |
| REST, SOAP and Apache Camel | `spring-backend-mastery` | Planned |
| Eureka, Gateway and Config Server | `spring-microservices-mastery` | Reliability foundation published; Spring Cloud components planned |
| Resilience, Saga, outbox and idempotency | `spring-microservices-mastery` | Idempotency/outbox/Saga foundation published; Resilience4j planned |
| Kafka, RabbitMQ, SQS and CDC | `event-driven-systems` | Kafka/delivery foundation published; RabbitMQ, SQS and CDC runtime labs planned |
| Akka Actors, Streams, persistence and sharding | [`akka-distributed-systems`](https://github.com/rishabhtesla/akka-distributed-systems) | Typed actor basics, child actors, TestKit/lifecycle, timers/stash and typed state-machine/backoff examples added; durable journal and multi-node sharding planned |
| Spark RDD, SQL/DataFrames, MLlib, GraphX and streaming | [`spark-flink-data-engineering`](https://github.com/rishabhtesla/spark-flink-data-engineering) | Local RDD/SQL/GraphX tests and synthetic MLlib examples added; durable streaming checkpoints and cluster/EMR deployment planned |
| Flink state, time, SQL and recovery | `spark-flink-data-engineering` | Event-time pipeline foundation published; durable recovery planned |
| React, TypeScript, Vite and Tailwind | `react-typescript-geospatial` | React/TS/Vite/Tailwind foundation published |
| MapLibre and GeoJSON | `react-typescript-geospatial` | Local GeoJSON and MapLibre lifecycle foundation published |
| PostgreSQL, MySQL and query tuning | `databases-and-caching` | Relational/SQL/index foundation published; PostgreSQL/MySQL runtime labs planned |
| Redis, DynamoDB, pgvector and Trino | `databases-and-caching` | Cache semantics and design foundation published; runtime integrations planned |
| Docker and Kubernetes | `aws-devops` | Container/Kubernetes manifest foundation published; runtime cluster lab planned |
| AWS and infrastructure as code | `aws-devops` | CDK/CloudFormation synth foundation published; deployment lab planned |
| GitLab CI, Maven, sbt, Sonar and JaCoCo | `aws-devops` | GitLab CI/Maven/CDK foundation published; Sonar/JaCoCo runtime gates planned |
| LLM, RAG, Bedrock and LangChain | `genai-rag-mcp` | Local RAG/Bedrock-adapter/LangChain foundation published; no live Bedrock invocation |
| Semantic search, reranking and evaluation | `genai-rag-mcp` | Local TF-IDF retrieval, authorization filtering, reranking and offline metrics foundation published; pgvector runtime lab planned |
| MCP servers and clients | `genai-rag-mcp` | Official MCP 2.x server/client foundation published; production identity and transport deployment planned |
