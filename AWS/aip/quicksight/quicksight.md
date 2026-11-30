# AWS: QuickSight

[Back](../index.md)

- [AWS: QuickSight](#aws-quicksight)
  - [QuickSight](#quicksight)
    - [Data Sources](#data-sources)
    - [SPICE engine](#spice-engine)
    - [Use Cases](#use-cases)
  - [Security](#security)
  - [cross-region solution: Quicksight + Redshift](#cross-region-solution-quicksight--redshift)
  - [Cross-account](#cross-account)
  - [User Management](#user-management)

---

## QuickSight

- `QuickSight`
  - a **serverless**, cloud-native **business intelligence (BI) service** used to **visualize** data, build interactive **dashboards**, and embed analytics into applications.

- Fast, easy, cloud-powered **business analytics service**
- Allows all employees in an **organization** to:
  - Build **visualizations**
  - Build paginated **reports**
  - Perform **ad-hoc analysis**
  - Get **alerts** on detected **anomalies**
  - Quickly get **business insights** from data
  - Anytime, on **any device** (browsers, mobile)
- **Serverless**

- **Anti-Patterns**
  - `ETL`
    - Use `Glue` instead, although QuickSight can do some transformations

---

### Data Sources

- Redshift
- Aurora / RDS
- Athena
- OpenSearch
- IoT Analytics
- EC2-hosted databases
- Files (S3 or on-premises)
  - Excel
  - CSV, TSV
  - Common or extended log format
- Data preparation **allows limited ETL**

---

### SPICE engine

- `SPICE Engine`:
  - Uses an **in-memory calculation engine (`SPICE`)** for fast query performance and auto-scaling.

- Data sets are **imported** into `SPICE`
  - `Super-fast, Parallel, In-memory Calculation Engine(SPICE)`
  - Uses **columnar storage**, **in-memory**, machine code generation
  - **Accelerates interactive queries** on large datasets
- Each user gets `10GB` of SPICE
- Highly available / durable
- **Scales** to hundreds of thousands of **users**
- Can **accelerate large queries** that would time out in `direct query mode` (**hitting Athena directly**)
  - But if it takes more than **30 minutes** to import your data into SPICE it will still **time out**

---

### Use Cases

- Interactive **ad-hoc exploration** / **visualization** of data
- **Dashboards** and KPIs
- Analyze / visualize data from:
  - Logs in `S3`
  - **On-premise databases**
  - AWS (RDS, Redshift, Athena, S3)
  - **SaaS** applications, such as `Salesforce`
  - Any `JDBC/ODBC`

---

## Security

- **Multi-factor authentication** on your account
- `VPC` connectivity
  - Add QuickSight’s **IP address range** to your **database security groups**
- **Row-level security**
  - New for 2021: **Column-level security** too (CLS) – `Enterprise edition` only
- **Private VPC** access
  - `Elastic Network Interface`, AWS `Direct Connect`

---

- Resource access
  - Must ensure `QuickSight` is **authorized** to use `Athena` / `S3` / your S3 buckets
  - This can be managed within the **QuickSight console** (Manage Quicksight / Security & Permissions)\
- Data access
  - Can create `IAM policies` to **restrict** what data in S3 given QuickSight **users can access**

---

## cross-region solution: Quicksight + Redshift

- By **default** `Quicksight` can only access data stored **IN THE SAME REGION** as the one Quicksight is running within
- So if `Quicksight` is running in one region, and `Redshift` in another, that’s a problem
- A `VPC` configured to work across AWS regions **won’t work**!
- **Solution**:
  - create a new `security group` with an inbound rule authorizing access from the **IP range** of `QuickSight` servers in that region
  - Those ranges are documented at https://docs.aws.amazon.com/quicksight/latest/user/regions.html

---

- **solution 2**
  - Other ways to do it (if you have `Enterprise Edition`)
  - Create a `private subnet` in a VPC
  - Use `Elastic Network Interface` to **put** `Quicksight` **in the subnet**
  - This is the part that requires Enterprise Edition
  - This can also **enable crossaccount access**

- Now you can create a `peering` connection between your private subnet and another private subnet containing your data
- This also works for **cross-account access**

![cross_region](./img/cross_region01.png)

---

## Cross-account

- Can use an AWS `Transit Gateway` to connect your subnets
- But this must be in the **same org & region**
- Or you can peer `Transit Gateways` in different regions
- OR use AWS `PrivateLink` to connect them
- OR use VPC sharing to connect them

---

## User Management

- Users **defined** via `IAM`, or `email signup`
- `Active Directory` connector with `QuickSight Enterprise Edition`
  - All **keys** are **managed by AWS**; you CANNOT use customer-provided keys
  - `Enterprise edition` **only**!
  - Can tweak security access using `IAM` if needed
