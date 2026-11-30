# AWS: Athena

[Back](../index.md)

- [AWS: Athena](#aws-athena)
  - [Athena](#athena)

---

## Athena

- `Amazon Athena`
  - a serverless **interactive query service** that lets you **analyze data** directly **in Amazon S3** using standard SQL or Apache Spark.

- **Interactive query service** for `S3` (SQL)
  - **No need to load** data, it **stays in** `S3`
- `Presto` under the hood
- **Serverless**!
- Supports many data formats
  - `CSV`, TSV (human readable)
  - `JSON` (human readable)
  - `ORC` (columnar, splittable)
  - `Parquet` (columnar, splittable)
  - `Avro` (splittable)
  - Snappy, Zlib, LZO, Gzip **compression**
- **Unstructured**, **semi**-structured, or structured

---

- example

- **Ad-hoc queries** of **web logs**
- Querying **staging data** before loading to `Redshift`
- Analyze `CloudTrail` / `CloudFront` / `VPC` / `ELB` etc **logs** in `S3`
- Integration with `Jupyter`, `Zeppelin`, `RStudio` notebooks
- Integration with `QuickSight`
- Integration via `ODBC` / `JDBC` with other **visualization** tools
