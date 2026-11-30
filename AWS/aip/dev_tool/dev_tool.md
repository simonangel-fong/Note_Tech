# AWS: Cloud Development Kit

[Back](../index.md)

- [AWS: Cloud Development Kit](#aws-cloud-development-kit)
  - [Cloud Development Kit](#cloud-development-kit)
    - [Construct](#construct)
    - [CDK vs SAM](#cdk-vs-sam)
    - [CDK + SAM](#cdk--sam)
    - [Lab: CDK](#lab-cdk)
  - [AWS Access](#aws-access)
  - [AWS CLI](#aws-cli)
  - [AWS SDK](#aws-sdk)
  - [CloudFormation](#cloudformation)
    - [Benefits](#benefits)
    - [CloudFormation + Infrastructure Composer(now `Template studio`)](#cloudformation--infrastructure-composernow-template-studio)
  - [CodeArtifact](#codeartifact)
    - [Resource Policy](#resource-policy)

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

### Lab: CDK

![](./img/cdk_lab.png)

---

## AWS Access

- To **access** AWS, you have **three options**:
  - `AWS Management Console` (protected by **password** + **MFA**)
  - `AWS Command Line Interface (CLI)`: protected by **access keys**
  - `AWS Software Developer Kit (SDK)` - **for code**: protected by **access keys**
- `Access Keys` are **generated** through the `AWS Console`
- **Users manage** their own access keys
- Access Keys are **secret**, just like a password. Don’t share them
- `Access Key ID` ~= **username**
- `Secret Access Key` ~= **password**

---

## AWS CLI

- A tool that enables you to **interact with AWS services** using commands in your **command-line shell**
- Direct **access** to the **public APIs** of AWS services
- You can develop scripts to manage your resources
- It’s open-source https://github.com/aws/aws-cli
- **Alternative** to using AWS Management **Console**

---

## AWS SDK

- `AWS Software Development Kit (AWS SDK)`
  - **Language-specific** APIs (set of libraries)
  - Enables you to **access and manage** AWS services **programmatically**
  - **Embedded** within your application
- Supports
  - SDKs (JavaScript, Python, PHP, .NET, Ruby, Java, Go, Node.js, C++)
  - Mobile SDKs (Android, iOS, …)
  - IoT Device SDKs (Embedded C, Arduino, …)
- Example: `AWS CLI` is built on `AWS SDK` for Python

---

## CloudFormation

- `CloudFormation` is a **declarative way** of outlining your AWS Infrastructure, for any resources (most of them are supported).
- For example, within a CloudFormation template, you say:
  - I want a security group
  - I want two EC2 instances using this security group
  - I want an S3 bucket
  - I want a load balancer (ELB) in front of these machines
- Then `CloudFormation` creates those for you, in the right **order**, with the exact **configuration** that you specify

---

### Benefits

- `Infrastructure as code`
  - No resources are manually created, which is excellent for **control**
  - Changes to the infrastructure are **reviewed through code**
- Cost
  - Each **resources** within the `stack` is tagged with an `identifier` so you can easily see **how much a stack costs you**
  - You can **estimate the costs** of your resources using the `CloudFormation` template
  - Savings strategy: In Dev, you could **automation deletion** of templates at 5 PM and recreated at 8 AM, safely

- **Productivity**
  - Ability to **destroy and re-create** an infrastructure on the cloud on the fly
  - Automated generation of **Diagram** for your templates!
  - **Declarative programming** (no need to **figure out ordering** and **orchestration**)
- **Don’t re-invent the wheel**
  - Leverage **existing templates** on the web!
  - Leverage the documentation
- **Supports (almost) all AWS resources:**
  - Everything we’ll see in this course is supported
  - You can use “custom resources” for resources that are not supported

---

### CloudFormation + Infrastructure Composer(now `Template studio`)

- Example: WordPress CloudFormation Stack
- We can see all the resources
- We can see the relations between the components

---

## CodeArtifact

- Software packages depend on each other to be built (also called **code dependencies**), and new ones are created
- **Storing and retrieving these dependencies** is called `artifact management`
- Traditionally you need to setup your own artifact management system
- `CodeArtifact` is a secure, scalable, and cost-effective **artifact management** for software development
- Works with common dependency management tools such as Maven, Gradle, npm, yarn, twine, pip, and NuGet
- **Developers** and `CodeBuild` can then **retrieve dependencies** straight from `CodeArtifact`

![codeartifact](./img/codeartifact.png)

- `EventBridge` Integration

![codeartifact_eventbridge](./img/codeartifact_eventbridge.png)

---

### Resource Policy

- Can be used to **authorize another account** to access `CodeArtifact`
- A given `principal` can **either read all** the packages in a repository **or none** of them

![codeartifact_policy](./img/codeartifact_policy.png)

---
