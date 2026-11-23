# AIP: Amazon Managed Grafana

[Back](../index.md)

- [AIP: Amazon Managed Grafana](#aip-amazon-managed-grafana)
  - [Amazon Managed Grafana](#amazon-managed-grafana)

---

## Amazon Managed Grafana

- `Grafana` is a popular open-source platform used to monitor, visualize, and alert on metrics and logs.
- **Integrated** with `IAM Identity Center` (formerly AWS SSO) and/or SAML for user management and permissions
- Compatible with **Grafana plugins and alerts**
- Fully managed, scales automatically
- **Encrypted at rest** and **in transit**, can use `KMS`.

- **Integrated** with many AWS **data sources**
  - `CloudWatch`, `OpenSearch`, `Timestream`, `Athena`, `Redshift`, `X-Ray`
  - Amazon Managed Service for Prometheus (`AMP`)
- Also with everything else Grafana **integrates** with
  - GitHub, Google, Azure, MySQL, Redis, JSON, OpenTelemetry, much more
