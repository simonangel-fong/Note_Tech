# AWS: MSK

[Back](../index.md)

- [AWS: MSK](#aws-msk)
  - [MSK](#msk)
  - [vs. Kinesis Data Streams](#vs-kinesis-data-streams)
  - [MSK Consumers](#msk-consumers)

---

## MSK

- `Amazon Managed Streaming for Apache Kafka (Amazon MSK)`
  - a fully managed AWS service that runs and scales open-source `Apache Kafka` for **real-time streaming** data applications.

- Alternative to `Amazon Kinesis`
- Fully managed `Apache Kafka` on AWS
  - Allow you to create, update, delete **clusters**
  - MSK creates & **manages** Kafka `brokers nodes` & `Zookeeper nodes` for you
  - Deploy the MSK cluster in your `VPC`, `multi-AZ` (up to 3 for HA)
  - **Automatic recovery** from common Apache Kafka failures
  - Data is stored on **EBS volumes** for as long as you want
- `MSK Serverless`
  - Run Apache Kafka on MSK **without managing the capacity**
  - MSK **automatically provisions resources** and **scales** compute & storage

![msk](./img/msk.png)

---

## vs. Kinesis Data Streams

| Kinesis Data Streams                | MSK                                         |
| ----------------------------------- | ------------------------------------------- |
| 1 MB message size limit             | 1MB default, configure for higher (ex:10MB) |
| Data Streams with `Shards`          | Kafka `Topics` with `Partitions`            |
| `Shard` **Splitting** & **Merging** | Can only **add** `partitions` to a `topic`  |
| `TLS` In-flight encryption          | `PLAINTEXT` or `TLS` In-flight Encryption   |
| KMS at-rest encryption              | KMS at-rest encryption                      |

---

## MSK Consumers

![consumer](./img/consumer.png)
