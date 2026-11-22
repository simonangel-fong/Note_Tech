# Security: Secret Manager

[Back](../index.md)

- [Security: Secret Manager](#security-secret-manager)
  - [Secret Manager](#secret-manager)
    - [Multi-Region Secrets](#multi-region-secrets)

---

## Secret Manager

- `Secrets Manager`
  - a managed cloud service that stores, retrieves, and rotates **sensitive credentials**
    - e.g., as database passwords, API keys, and OAuth tokens

- **Key Capabilities**
  - **Secure storage & retrieval**:
    - **Encrypts secrets** at rest with AWS Key Management Service (KMS) and sends them over TLS when your app requests them at runtime via API, SDK, or CLI.
  - **Automatic rotation**:
    - **Rotates** credentials on a schedule or on demand (often using AWS Lambda) without requiring code redeployment.
  - **Access control & auditing**:
    - Uses `AWS IAM` policies to **limit** who or what can read or manage secrets, and logs access with AWS `CloudTrail`.
  - **Replication**:
    - Supports **multi-region replication** for **disaster recovery**.

- Capability to force **rotation** of secrets every X days
- **Automate generation** of secrets on rotation (uses Lambda)
- Integration with `Amazon RDS`
  - MySQL, PostgreSQL, Aurora
- Secrets are **encrypted** using KMS
- Mostly meant for RDS integration

---

### Multi-Region Secrets

- **Replicate** Secrets **across multiple** AWS Regions
- Secrets Manager keeps **read replicas in sync** with the primary Secret
- Ability to **promote** a read replica Secret to a **standalone Secret**
- Use cases:
  - multi-region apps,
  - disaster recovery strategies,
  - multiregion DB…

![multi_region](./img/multi_region.png)
