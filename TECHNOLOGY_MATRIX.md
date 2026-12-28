# Technology Coverage Matrix

Status meanings:

- **Written coverage:** detailed offline lessons, exercises, answer guides, and explicit limitations exist.
- **Runnable foundation:** local code/tests demonstrate the core mechanism.
- **Applied:** runnable implementation and failure tests cover a realistic local boundary.
- **Integration lab:** an optional database, broker, container, cloud, or multi-node environment is implemented and verified separately.

| Resume area | Canonical owner | Current status |
|---|---|---|
| Java 8/11/17/21+ | [`java-mastery`](https://github.com/rishabhtesla/java-mastery) | Detailed written coverage through Java 21 guidance; executable baseline is Java 17, with Java 21 runtime labs separate |
| Concurrency, JMM and JVM tuning | `java-mastery` | Applied local examples for executors, locks, volatile, atomics, JDBC boundaries, security, and diagnostics reasoning; production GC/JFR/virtual-thread labs remain planned |
| DSA in Java and Scala | [`dsa-java-scala`](https://github.com/rishabhtesla/dsa-java-scala) | Runnable bilingual P001–P020 foundation; detailed offline P021–P100 cards and senior design drills; remaining packs are explicitly not implemented |
| Scala 2.12 and Scala 3 | [`scala-mastery`](https://github.com/rishabhtesla/scala-mastery) | Scala 3 course through OOP, FP/laziness, advanced types, Futures and JVM concurrency; Scala 2.12/2.13 interop still planned |
| Python and FastAPI | [`python-mastery`](https://github.com/rishabhtesla/python-mastery) | Runnable Python/FastAPI/SQLite foundation plus detailed advanced offline guides; PostgreSQL/cloud production labs remain optional |
| Spring Boot, MVC, JPA and Hibernate | [`spring-backend-mastery`](https://github.com/rishabhtesla/spring-backend-mastery) | Runnable single-service foundation plus senior guides for data, API, security, cache, operations, delivery, and scenarios |
| REST, SOAP and Apache Camel | `spring-backend-mastery` | REST foundation is runnable; SOAP/Camel depth remains a separate written/future integration path |
| Service discovery, Gateway and Config Server | [`spring-microservices-masterclass`](https://github.com/rishabhtesla/spring-microservices-masterclass) | Detailed canonical design curriculum; Spring Cloud platform remains explicitly guide/future-lab work |
| Resilience, Saga, outbox and idempotency | `spring-microservices-masterclass` | Runnable idempotency/outbox/Saga foundation plus detailed durable/reconciliation/failure guidance; relay/inbox persistence remains future integration work |
| Kafka, RabbitMQ, SQS and CDC | [`event-driven-systems`](https://github.com/rishabhtesla/event-driven-systems) | Runnable delivery and embedded Kafka foundation plus senior semantics/operations guides; broker/CDC environments remain optional labs |
| Akka Actors, Streams, persistence and sharding | [`akka-distributed-systems`](https://github.com/rishabhtesla/akka-distributed-systems) | Typed actors, child actors, TestKit/lifecycle, timers/stash and typed state-machine/backoff examples; durable journal and multi-node sharding planned |
| Spark RDD, SQL/DataFrames, MLlib, GraphX and streaming | [`spark-flink-data-engineering`](https://github.com/rishabhtesla/spark-flink-data-engineering) | Local RDD/SQL/GraphX tests and synthetic MLlib examples; durable streaming checkpoints and cluster/EMR deployment planned |
| Flink state, time, SQL and recovery | `spark-flink-data-engineering` | Event-time pipeline foundation and detailed recovery guidance; durable recovery integration planned |
| React, TypeScript, Vite and Tailwind | [`react-typescript-geospatial`](https://github.com/rishabhtesla/react-typescript-geospatial) | Runnable local UI foundation plus advanced guides for runtime boundaries, architecture, accessibility, performance, and offline behavior |
| MapLibre and GeoJSON | `react-typescript-geospatial` | Local GeoJSON/MapLibre lifecycle foundation plus geospatial correctness guides; real tiles/backend/GIS infrastructure optional |
| PostgreSQL, MySQL and query tuning | [`databases-and-caching`](https://github.com/rishabhtesla/databases-and-caching) | Runnable H2/JDBC foundation plus detailed SQL-plan/MVCC/locking guides; production engine labs remain optional |
| Redis, DynamoDB, pgvector and Trino | `databases-and-caching` | Detailed cache/distributed/vector/analytics guides with local models; service-backed integrations remain optional |
| Docker and Kubernetes | [`aws-devops`](https://github.com/rishabhtesla/aws-devops) | Static/container/manifest foundation plus detailed SRE/release guides; cluster runtime lab remains optional |
| AWS and infrastructure as code | `aws-devops` | CDK/CloudFormation synthesis foundation plus identity/network/compute/IaC guides; deployment requires authorized cloud lab |
| GitLab CI, Maven, sbt, Sonar and JaCoCo | `aws-devops` | GitLab/Maven/CDK foundation plus quality/release-governance guides; external scanner/provenance gates remain optional |
| LLM, RAG, Bedrock and LangChain | [`genai-rag-mcp`](https://github.com/rishabhtesla/genai-rag-mcp) | Deterministic local RAG/provider boundary plus detailed evaluation, retrieval, security, and LLMOps guides; hosted provider work optional |
| Semantic search, reranking and evaluation | `genai-rag-mcp` | Local TF-IDF/reranking/offline metrics foundation plus index/evaluation lifecycle guidance; pgvector/embedding runtime lab optional |
| MCP servers and clients | `genai-rag-mcp` | Local MCP foundation plus lifecycle, trust, approval, and agent-operation guidance; remote transport/identity integration optional |

## Canonical microservices rule

`spring-microservices-masterclass` is the only canonical microservices curriculum in this Hub. `spring-microservices-mastery` remains preserved as a historical runnable foundation and redirects learners to the masterclass; it is not expanded in parallel.
