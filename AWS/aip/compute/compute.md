# AIP: Compute - EC2, ECS, EKS

[Back](../index.md)

- [AIP: Compute - EC2, ECS, EKS](#aip-compute---ec2-ecs-eks)
  - [Amazon EC2](#amazon-ec2)
    - [EC2 sizing \& configuration options](#ec2-sizing--configuration-options)
    - [User Data](#user-data)
  - [Containers Management on AWS](#containers-management-on-aws)
  - [Amazon ECS](#amazon-ecs)
    - [EC2 Launch Type](#ec2-launch-type)
    - [Fargate Launch Type](#fargate-launch-type)
    - [IAM Roles for ECS](#iam-roles-for-ecs)
    - [Load Balancer Integrations](#load-balancer-integrations)
    - [Data Volumes (EFS)](#data-volumes-efs)
  - [Amazon EKS](#amazon-eks)
    - [Node Types](#node-types)
    - [Data Volumes](#data-volumes)
  - [Lex \& Connect](#lex--connect)

---

## Amazon EC2

- `EC2` = `Elastic Compute Cloud`
  - `Infrastructure as a Service`

- It mainly consists in the capability of:
  - Renting **virtual machines**: EC2
  - Storing data on **virtual drives**: EBS
  - **Distributing load** across machines: ELB
  - **Scaling the services** using an auto-scaling group: ASG

---

### EC2 sizing & configuration options

- **Operating System (OS)**: Linux, Windows or Mac OS
- How much **compute power & cores** (CPU)
- How much **random-access memory** (RAM)
- How much **storage space**:
  - **Network-attached** (EBS & EFS)
  - **hardware** (EC2 Instance Store)
- **Network card**: speed of the card, Public IP address
- **Firewall** rules: security group
- **Bootstrap script** (configure at first launch): EC2 User Data

---

### User Data

- It is possible to **bootstrap** our instances using an **EC2 User data script**.
- bootstrapping means **launching commands** when a machine starts
- That script is **only run once** at the instance **first start**
- `EC2 user data` is used to **automate boot tasks** such as:
  - Installing updates
  - Installing software
  - Downloading common files from the internet
  - Anything you can think of
- The EC2 User Data Script s the `root user`

---

## Containers Management on AWS

- `Amazon Elastic Container Service (Amazon ECS)`
  - Amazon’s own **container platform**
- `Amazon Elastic Kubernetes Service (Amazon EKS)`
  - Amazon’s managed Kubernetes (open source)
- `AWS Fargate`
  - Amazon’s own **Serverless container platform**
  - Works with `ECS` and with `EKS`
- `Amazon ECR`:
  - Store container images

---

## Amazon ECS

- `ECS` = `Elastic Container Service`
- Launch Docker **containers** on AWS = Launch ECS `Tasks` on ECS Clusters

- Core concepts
  - `Task`: ~= `Pod` in k8s, the smallest deployable unit
  - `Task Definition` ~= `Pod Spec` (YAML template), the blueprint
  - `Service`: ~= `Deployment` in k8s, Ensures a desired number of identical Tasks
  - `Standalone Task`: `Job` in k8s, run directly without a Service

---

### EC2 Launch Type

- `EC2 Launch Type`: you **must provision & maintain** the infrastructure (the EC2 instances)
- Each EC2 Instance **must run the `ECS Agent`** to register in the ECS Cluster
- AWS takes care of **starting / stopping** containers

![ecs_ec2_type](./img/ecs_ec2_type.png)

---

### Fargate Launch Type

- You do not provision the infrastructure (no EC2 instances to manage)
- It’s all **Serverless**!
- You just create `task definitions`
- AWS just runs `ECS Tasks` for you based on the **CPU / RAM you need**
- To scale, just **increase the number** of `tasks`.
  - Simple - no more EC2 instances

![ecs_fargate](./img/ecs_fargate.png)

---

### IAM Roles for ECS

- **EC2 Instance Profile** (`EC2 Launch Type` only):
  - Used by the `ECS agent`
  - Makes **API calls** to `ECS service`
  - Send **container logs** to `CloudWatch Logs`
  - Pull Docker **image** from `ECR`
  - Reference **sensitive data** in `Secrets Manager` or `SSM Parameter Store`

- **ECS Task Role**: both ec2 & fargate types
  - Allows each `task` to have a **specific role**
  - Can use **different roles** for the **different ECS Services** you run
  - `Task Role` is defined in the `task definition`

![ecs_iam_role](./img/ecs_iam_role.png)

---

### Load Balancer Integrations

- `Application Load Balancer` supported and works for **most use cases**
- `Network Load Balancer` recommended only for **high throughput / high performance** use cases, or to pair it with `AWS Private Link`
- `Classic Load Balancer` supported but **not recommended** (no advanced features – **no `Fargate`**)

![ecs_alb](./img/ecs_alb.png)

---

### Data Volumes (EFS)

- Mount `EFS` file systems onto `ECS tasks`
- Works for **both** EC2 and Fargate launch types
- `Tasks` running in any AZ will **share the same data** in the `EFS` file system
- `Fargate` + `EFS` = **Serverless**
- Use cases:
  - **persistent** multi-AZ **shared storage** for your containers
- Note:
  - `Amazon S3` cannot be mounted as a file system

![ecs_efs](./img/ecs_efs.png)

---

## Amazon EKS

- `Amazon EKS` = `Amazon Elastic Kubernetes Service`
- It is a way to **launch managed Kubernetes clusters** on AWS
- `Kubernetes` is an open-source system for automatic deployment, scaling and management of containerized (usually Docker) application
- It’s an **alternative** to `ECS`, similar goal but different API
- EKS supports
  - `EC2` if you want to deploy worker nodes
  - `Fargate` to deploy **serverless containers**
- Use case:
  - if your company is already using Kubernetes on-premises or in another cloud, and wants to migrate to AWS using Kubernetes
- `Kubernetes` is **cloud-agnostic** (can be used in any cloud – Azure, GCP…)
- For **multiple regions**, **deploy one EKS cluster per region**
- Collect **logs and metrics** using `CloudWatch Container Insights`

![eks](./img/eks.png)

---

### Node Types

- **Managed Node Groups**
  - Creates and manages Nodes (EC2 instances) for you
  - Nodes are part of an `ASG` **managed by EKS**
  - Supports `On-Demand` or `Spot` Instances
- **Self-Managed Nodes**
  - Nodes **created by you** and **registered** to the EKS cluster and **managed** by an `ASG`
  - You can use prebuilt AMI - `Amazon EKS Optimized AMI`
  - Supports **On-Demand** or **Spot** Instances
- **AWS Fargate**
  - No maintenance required; **no nodes managed**

---

### Data Volumes

- Need to specify `StorageClass` **manifest** on your EKS cluster
- Leverages a `Container Storage Interface (CSI)` compliant driver
- Support for…
  - Amazon **EBS**
  - Amazon **EFS** (works with `Fargate`)
  - Amazon **FSx for Lustre**
  - Amazon **FSx for NetApp ONTAP**

---

## Lex & Connect

- `Amazon Lex`: (same technology that **powers Alexa**)
  - `Automatic Speech Recognition (ASR)` to **convert speech to text**
  - **Natural Language Understanding** to recognize the intent of text, callers
  - Helps build chatbots, **call center bots**

- `Amazon Connect`:
  - **Receive calls**, create contact flows, **cloud-based virtual contact center**
  - Can integrate with other **CRM systems** or AWS
  - No upfront payments, **80% cheaper** than traditional contact center solutions
