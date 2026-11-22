# Security: Cognito

[Back](../index.md)

- [Security: Cognito](#security-cognito)
  - [Cognito](#cognito)
    - [User Pools (CUP) – User Features](#user-pools-cup--user-features)
    - [Identity Pools (Federated Identities)](#identity-pools-federated-identities)

---

## Cognito

- `Amazon Cognito`
  - a managed AWS **identity and access management service** that adds user sign-up, sign-in, and access control to web, mobile, and API applications.
  - handles **authentication and authorization** without requiring you to build or maintain identity infrastructure.

- **Core Components**
  - `User Pools`:
    - Acts as a **user directory and authentication server** that issues `OAuth 2.0` and `OpenID Connect (OIDC)` `JSON Web Tokens (JWTs)`.
  - `Identity Pools`:
    - **Exchanges** trusted tokens (from User Pools or external identity providers) or **grants** guest access for temporary, limited-privilege AWS credentials via AWS STS to access services like Amazon S3 or DynamoDB.

- Give users an **identity to interact** with our web or mobile application
- `Cognito User Pools`:
  - **Sign in functionality** for app users
  - **Integrate** with `API Gateway` & `Application Load Balancer`
- `Cognito Identity Pools (Federated Identity)`:
  - Provide AWS **credentials** to users so they can access AWS resources directly
  - Integrate with `Cognito User Pools` as an **identity provider**

- **Cognito vs IAM**:
  - “hundreds of users”, ”mobile users”, “authenticate with SAML”

---

### User Pools (CUP) – User Features

- Create a **serverless database** of user for your web & mobile apps
- Simple **login**:
  - Username (or email) / password combination
- Password **reset**
- Email & Phone Number **Verification**
- `Multi-factor authentication (MFA)`
- **Federated Identities**:
  - users from Facebook, Google, SAML…

- CUP integrates with `API Gateway` and `Application Load Balancer`

- Integration with API Gateway + lambda

  ![use_apigtw](./img/use_apigtw.png)

- Integration with ALB

  ![use_alb](./img/use_alb.png)

---

### Identity Pools (Federated Identities)

- Get identities for “users” so they obtain **temporary AWS credentials**
- Users **source** can be `Cognito User Pools`, **3rd party logins**, etc…
- Users can then **access** AWS services directly or through API Gateway
- The `IAM policies` applied to the credentials are **defined in Cognito**
- They can be customized based on the `user_id` for fine grained control
- **Default** `IAM roles` for authenticated and guest users

![use_idpool](./img/use_idpool.png)

- Use case:
  - enable Row Level Security in DynamoDBs with `IAM role`
    - user only can access the row in DynamoDBs of this user; cannot access all rows
