# AIP: Databases

[Back](../index.md)

- [AIP: Databases](#aip-databases)
  - [SQL Databases](#sql-databases)
  - [DocumentDB](#documentdb)
  - [ElastiCache Overview](#elasticache-overview)
    - [Solution Architecture - DB Cache](#solution-architecture---db-cache)
    - [ElastiCache Solution Architecture – User Session Store](#elasticache-solution-architecture--user-session-store)
    - [Redis vs Memcached](#redis-vs-memcached)
    - [Valkey](#valkey)
  - [Amazon MemoryDB](#amazon-memorydb)
  - [Amazon Neptune](#amazon-neptune)
    - [with GenAI](#with-genai)

---

## SQL Databases

- `Aurora` is an **AWS-implementation** of `PostgreSQL` / `MySQL` …

## DocumentDB

- `DocumentDB` is the same for `MongoDB` (which is a `NoSQL database`)
- `MongoDB` is used to store, query, and index **JSON data**
- Similar **“deployment concepts”** as Aurora
- Fully Managed, highly available with **replication** across **3 AZ**
- DocumentDB **storage automatically grows** in increments of **10GB**
- **Automatically scales** to workloads with **millions of requests per seconds**

---

## ElastiCache Overview

- The same way RDS is to get managed Relational Databases…
- `ElastiCache` is to get managed `Redis` or `Memcached`
- `Caches` are **in-memory databases** with really **high performance, low latency**
- Helps **reduce** load off of databases for read **intensive workloads**
- Helps make your application **stateless**
- AWS takes **care of OS** maintenance / patching, optimizations, setup, configuration, monitoring, failure recovery and backups
- Using `ElastiCache` involves heavy application **code changes**

---

### Solution Architecture - DB Cache

- Applications **queries** `ElastiCache`
  - if not available, **get** from `RDS` and **store** in ElastiCache.
- Helps **relieve load** in RDS
- `Cache` must have an **invalidation strategy** to make sure only the **most current data** is used in there.

![elastic_db_cacheache](./img/elastic_db_cacheache.png)

---

### ElastiCache Solution Architecture – User Session Store

- User logs into any of the application
- The application **writes the session data** into `ElastiCache`
- The user hits another instance of our application
- The instance **retrieves** the data and the user is already logged in

![elasticache_user_session](./img/elasticache_user_session.png)

---

### Redis vs Memcached

- `REDIS`
  - **Multi AZ** with **Auto-Failover**
  - **Read Replicas** to **scale reads** and have high **availability**
  - Data **Durability** using `Append Only File (AOF) persistence`
  - **Backup and restore** features
  - Supports `Sets` and `Sorted Sets`

- `MEMCACHED`
  - **Multi-node** for **partitioning** of data (`sharding`)
  - **No** high availability (replication)
  - **Non** persistent
  - **Backup and restore** (Serverless)
  - **Multi-threaded** architecture

---

### Valkey

- Full compatibility with `Valkey` (**open source**)
- Basically an **alternative** to `Redis OSS`
- It’s actually a **fork** of Redis
- `ElastiCache for Valkey` supports **vector search**!
  - Obviously important for **GenAI / RAG / semantic caching**
  - Supports billions of **high-dimensional** `embedding vectors`
  - Microsecond **latency**
  - Recall > 99%
  - Appropriate for **high performance** & scalability requirements

---

## Amazon MemoryDB

- Also supports `Valkey` and `Redis OSS` **vector search**
- All **in memory** (super fast **latency** and **throughput**)
- Multi-AZ
- Vector index algorithms
  - `Flat`: **brute force linear** processing
  - `HNSW`: just like `Opensearch`, gives an **approximation** for **faster** execution

---

## Amazon Neptune

- Fully managed **graph database**
- A popular **graph dataset** would be a **social network**
  - Users have friends
  - Posts have comments
  - Comments have likes from users
  - Users share and like posts…
- Highly **available** across **3 AZ,** with up to **15 read replicas**
- Build and run applications working with highly connected datasets – **optimized** for these complex and hard **queries**
- Can store up to **billions of relations** and query the graph with **milliseconds latency**
- Highly **available** with **replications** across **multiple AZs**
- Great for **knowledge graphs** (Wikipedia), **fraud detection**, **recommendation engines**, **social networking**

---

### with GenAI

- `Neptune Analytics`
  - **Analytics engine** built on top of Neptune database
  - `vectors.topKByEmbedding`
    - **Query vector databases** with explicit vector values
    - Can **filter** by vertex attributes
    - Returns **top nodes** and their scores
