# AIP: GenAI Architectural Decisions

[Back](../index.md)

- [AIP: GenAI Architectural Decisions](#aip-genai-architectural-decisions)
  - [Common Design: GenAI app](#common-design-genai-app)
  - [Choosing a Vector Store](#choosing-a-vector-store)
    - [OpenSearch vs. OpenSearch Serverless](#opensearch-vs-opensearch-serverless)
  - [Step Functions](#step-functions)
  - [Use Case: Internal Legal Q\&A Chatbot](#use-case-internal-legal-qa-chatbot)
  - [Use Case: Customer-facing Chatbot](#use-case-customer-facing-chatbot)

---

## Common Design: GenAI app

- ref: https://docs.aws.amazon.com/solutions/latest/generative-ai-application-builder-on-aws/architecture-overview.html

- Example

![agent-use-case-vpc-arch-diagram](./img/agent-use-case-vpc-arch-diagram.png)

---

## Choosing a Vector Store

- `OpenSearch Service (managed cluster)`
  - **Best fit**:
    - **Custom RAG at scale** where you want control
  - **Choose when**:
    - **Mature** search features + strong control over performance tuning, index settings, networking
  - **Cost**:
    - `$$–$$$` (always-on)
  - **Ops burdens**
    - Medium
  - **Security & compliance**
    - VPC patterns;
    - fine-grained access controls (varies by config)
  - **limitations**
    - You pay for **provisioned capacity**; tuning matters

---

- `OpenSearch Serverless`
  - **Best fit**:
    - Spiky/variable query traffic;
    - low-ops
  - **Choose when**:
    - Don’t manage clusters;
    - good default for **“serverless RAG”**
  - **Cost**:
    - `$–$$` (usagebased)
  - **Ops burdens**
    - Low
  - **Security & compliance**
    - `IAM`-centric patterns;
    - fewer knobs than provisioned
  - **limitations**
    - Less tuning control;
    - performance predictability can vary

---

- `Amazon Kendra`
  - **Best fit**:
    - **Enterprise document search** with permissions
  - **Choose when**:
    - Built for **enterprise content + document-level ACL enforcement** (huge if `SharePoint/Confluence/Box`)
  - **Cost**:
    - `$$$`
  - **Ops burdens**
    - Very low
  - **Security & compliance**
    - Strong enterprise **security posture**
  - **limitations**
    - Less “vector-db tinkering”;
    - **cost** can be high for large corp deployments

---

- `Aurora PostgreSQL + pgvector`
  - **Best fit**:
    - “RAG + **relational data”** in one system
  - **Choose when**:
    - You already have **relational** + metadata filters + transactions;
    - add **vector similarity** in the same DB
  - **Cost**:
    - `$$` (depends on size/HA)
  - **Ops burdens**
    - Medium
  - **Security & compliance**
    - Strong compliance story + **DB governance**;
    - works in `GovCloud` per AWS
  - **limitations**
    - Needs `pgvector` enabled + correct version;
    - scaling and **ANN tuning** are your job

---

- `Neptune Analytics`
  - **Best fit**:
    - “RAG + **graph relationships”** and **hybrid reasoning**
  - **Choose when**:
    - Best when **relationships matter** (fraud rings, supply chain, IAM graphs) + **vector search** inside traversals
  - **Cost**:
    - `$$–$$$`
  - **Ops burdens**
    - Medium
  - **Security & compliance**
    - Good for regulated industries;
    - **graph governance** patterns
  - **limitations**
    - It’s an **analytics engine**;
    - vector loading has constraints (e.g., not from Neptune DB snapshots)

---

- `Amazon S3 Vectors`
  - **Best fit**:
    - Massive-scale, **cost-optimized** vector storage (especially for S3 data)
  - **Choose when**:
    - Purpose-built vector store in S3;
    - claims big **cost reduction** + simple “no infra” operations, but potentially high latency
  - **Cost**:
    - `$` (very costdriven)
  - **Ops burdens**
    - Very low
  - **Security & compliance**
    - Inherits S3 durability/availability model;
    - `IAM`-based **access patterns**
  - **limitations**
    - Metadata / filtering limits (e.g., per-vector metadata limits when used w/ Bedrock KB)
    - Can be **very slow**

---

- If the question mentions…
  - **SharePoint / Confluence / document permissions / “must respect existing ACLs”** → `Kendra`
  - **Graph relationships** (“who knows who”, fraud rings, lineage, dependency graphs) → `Neptune Analytics`
  - **Already** on `Postgres` + need joins/transactions + vector search → `Aurora + pgvector`
  - **Huge vector corpus** + **cost pressure** + vectors mostly tied to S3 objects → `S3 Vectors`
  - Need **full search platform** + lots of **tuning control** → `OpenSearch managed`
  - **Unpredictable** traffic + “minimize ops” → `OpenSearch Serverless`

---

- **Cost-first**: `S3 Vectors` (massive corpora, infrequent queries)
- **Permissions**-first: `Kendra`
- **Relationship**-first: `Neptune Analytics`
- **SQL**-first: `Aurora + pgvector`
- **Search**-first: `OpenSearch` (managed/serverless)

---

### OpenSearch vs. OpenSearch Serverless

| Dimension | OpenSearch                      | OpenSearch Serverless         |
| --------- | ------------------------------- | ----------------------------- |
| Billing   | Always-on **nodes**             | Per-**request** + **storage** |
| Tuning    | **Full control** (, shards)     | **Limited**                   |
| Latency   | Predictable                     | **Variable**                  |
| Scaling   | Manual/Auto                     | **Automatic**                 |
| Exam Bias | “Need fine-grained **control”** | **“Unpredictable** traffic”   |

---

## Step Functions

- need it when:
  - **Auditable state** transitions
  - **Retry & failure** isolation
  - Explicit **approval** steps
  - **Human approval**
  - Serverless is nice, but Step Functions aren’t the only serverless choice

---

## Use Case: Internal Legal Q&A Chatbot

- **Internal use** only
  - Not worrying about `CloudFront`, `WAF`
- `Kendra` is appropriate here for Bedrock retrieval
  - Due to **document-level access control** required for **Legal**
  - And for `Sharepoint` **integration**
- `Cognito` authenticates users, **user context passed** through to `Kendra` for auth
- `Bedrock` used for **retrieval** using `Kendra`, generation of result

![use_internal_chatbot](./img/use_internal_chatbot.png)

---

## Use Case: Customer-facing Chatbot

- **External-facing systems** need `WAF`, `CloudFront`, `API Gateway`
- `Lambda` can call `Bedrock`, referencing data in `OpenSearch`
  - Maybe `Lambda` also does other DB queries here
- If **personal / private info** is involved, `Cognito` may also be a factor
- Requirements may also involve `guardrails`
- Think also about **ingestion**
  - `S3` -> `EventBridge` -> `Lambda` -> `Bedrock` (for embeddings) -> `OpenSearch`?

![use_public_chatbot](./img/use_public_chatbot.png)
