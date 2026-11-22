# AIP: EMR

[Back](../index.md)

- [AIP: EMR](#aip-emr)
  - [EMR](#emr)
    - [EMR Cluster](#emr-cluster)
    - [Usage](#usage)

---

## EMR

- `Amazon EMR` (formerly `Amazon Elastic MapReduce`)
  - a managed **big data platform** from Amazon Web Services that lets you run **distributed processing frameworks** to **process and analyze** large volumes of data.
    - such as `Apache Spark`, `Apache Hadoop`, `Trino`, `Flink`, and `Hive`

- `Elastic MapReduce`
- Managed Hadoop framework on EC2 instances
- Includes Spark, HBase, Presto, Flink, Hive & more
- EMR Notebooks
- Several integration points with AWS

---

### EMR Cluster

- `Master node`:
  - AKA `leader node`
  - manages the cluster
  - **Tracks** status of `tasks`, **monitors** cluster health
  - Single `EC2` instance (it can be a single node cluster even)
- `Core node`:
  - Hosts **`HDFS` data** and **runs tasks**
  - Can be scaled up & down, but with some risk
  - Multi-node clusters **have at least one**
- `Task node`:
  - **Runs** `tasks`, does not host data
  - Optional
  - No risk of data loss when removing
  - **Good use of `spot instances`(exam)**

![emr_cluster](./img/emr_cluster.png)

---

### Usage

- `Transient` vs `Long-Running Clusters`
  - `Transient clusters` **terminate** once all steps are **complete**
    - Loading data, processing, storing – then **shut down**
    - Saves money
  - `Long-running clusters` must be **manually terminated**
    - Basically a `data warehouse` with **periodic processing** on large datasets
    - Can **spin up task** nodes using `Spot instances` for temporary capacity
    - Can use `reserved instances` on long-running clusters to **save $**
    - **Termination protection** on by default, auto-termination off

- **Frameworks and applications** are **specified** at cluster **launch**
- Connect **directly to master** to run **jobs** directly
- Or, submit **ordered steps** via the **console**
  - **Process** data in S3 or HDFS
  - **Output** data to S3 or somewhere
  - Once defined, steps can be invoked via the console
