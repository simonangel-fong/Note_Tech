# AIP: Cloud Development Kit

[Back](../index.md)

- [AIP: Databases](#aip-databases)
  - [SQL Databases](#sql-databases)

---

## Cloud Development Kit

- `AWS Cloud Development Kit (AWS CDK)`
  - an **open-source software development framework** for **defining cloud infrastructure** in **familiar programming languages** and provisioning it through AWS `CloudFormation`.

- **How It Works**
  - **Write code**, not just templates:
    - **Define resources** using TypeScript, JavaScript, Python, Java, C#/.NET, or Go instead of writing large JSON or YAML files by hand.
  - **Synthesize** to `CloudFormation`:
    - Running `cdk synth` **compiles** your code into AWS `CloudFormation` **templates**, which cdk deploy then uses to create or update cloud resources.
  - **Organize with constructs and stacks**:
    - You group **constructs** (reusable building blocks like an S3 bucket, Lambda function, or multi-service pattern) into **stacks and apps**.

- Define your cloud infrastructure **using a familiar language**:
  - JavaScript/TypeScript, Python, Java, and .NET
- Contains high **level components** called `constructs`
- The code is **compiled into** a `CloudFormation` template (JSON/YAML)
- You can therefore **deploy infrastructure and application runtime code together**
  - Great for **Lambda functions**
  - Great for **Docker containers** in ECS / EKS

![cdk](./img/cdk.png)

---

### Construct

- `construct`
  - the **basic building block** used to **define cloud infrastructure**.
  - represents one or more AWS `CloudFormation resources` **encapsulated as a reusable class** in your code.

- CDK applications are structured as a hierarchy known as a `construct tree`:
  - `App`: The **root construct** of entire CDK application.
  - `Stack`: A **child construct** of the App that maps directly to an AWS `CloudFormation stack` (your unit of deployment).
- `Resource Constructs`: The **infrastructure components** instantiated inside a `Stack` or nested within other custom constructs.
  - like Lambda functions, VPCs, or databases

To **initialize** any construct in code, you pass **three standard parameters**:

1. `scope`: The **parent construct** that defines where the new construct lives in the tree.
2. `id`: A unique **string identifier** within that scope, used to **generate** `CloudFormation` **logical IDs**.
3. `props`: An optional **configuration object** defining the resource's settings

---

### CDK vs SAM

- `AWS SAM (AWS Serverless Application Model)`
  - an open-source **framework** for building, testing, and deploying **serverless applications** on AWS.
  - extends AWS `CloudFormation` with a concise shorthand syntax for serverless resources like `Lambda` functions, `API Gateway` endpoints, and `DynamoDB` tables.

- `SAM`:
  - **Serverless** focused
  - Write your **template declaratively** in JSON or YAML
  - Great for quickly getting started with `Lambda`
  - Leverages `CloudFormation`
- `CDK`:
  - **All** AWS services
  - Write infra in a programming language JavaScript/TypeScript, Python, Java, and .NET
  - Leverages `CloudFormation`

---

### CDK + SAM

- You can use SAM CLI to **locally test** your CDK apps
- You must first run `cdk synth`

![cdk_sam](./img/cdk_sam.png)

---

## Lab: CDK

![](./img/cdk_lab.png)
