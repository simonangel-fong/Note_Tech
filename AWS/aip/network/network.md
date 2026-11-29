# AWS Network

[Back](../index.md)

- [AWS Network](#aws-network)
  - [Amazon CloudFront](#amazon-cloudfront)
    - [Origins](#origins)
    - [CloudFront vs S3 Cross Region Replication](#cloudfront-vs-s3-cross-region-replication)
  - [Elastic Load Balancer](#elastic-load-balancer)
    - [Comparison](#comparison)
  - [Global Accelerator](#global-accelerator)
    - [vs CloudFront](#vs-cloudfront)
  - [Route 53](#route-53)
    - [Records](#records)
    - [Record Types](#record-types)
    - [Hosted Zones](#hosted-zones)

---

## Amazon CloudFront

- `Content Delivery Network (CDN)`
- Improves **read performance**, content is **cached at the edge**
- Improves **users experience**
- Hundreds of `Points of Presence` **globally** (edge locations, caches)
- `DDoS` protection (because worldwide), integration with `Shield`, `AWS Web Application Firewall`

![cloudfront](./img/cloudfront.png)

---

### Origins

- **`S3` bucket**
  - For **distributing** files and **caching** them at the edge
  - For uploading files to S3 through `CloudFront`
  - Secured using `Origin Access Control (OAC)`

- **`VPC` Origin**
  - For applications **hosted in VPC private subnets**
  - `Application Load Balancer` / `Network Load Balancer` / `EC2 Instances`

- **Custom Origin (HTTP)**
  - S3 website (must first enable the bucket as a **static S3 website**)
  - **Any public HTTP** backend you want

---

- **S3 as an Origin**

![cloudfront_s3](./img/cloudfront_s3.png)

---

### CloudFront vs S3 Cross Region Replication

- `CloudFront`:
  - Global **Edge network**
  - Files are **cached for a TTL** (maybe a day)
  - Great for **static content** that must be available everywhere

- `S3 Cross Region Replication`:
  - Must be **setup for each region** you want replication to happen
  - Files are **updated in near real-time**
  - Read only
  - Great for **dynamic content** that needs to be available **at lowlatency** in few regions

---

## Elastic Load Balancer

- **load balancing**
  - `Load balancers`: servers that **forward internet traffic** to **multiple servers** (EC2 Instances) **downstream**.

- benefits:
  - **Spread load** across multiple downstream instances
  - Expose a **single point of access** (DNS) to your application
  - Seamlessly **handle failures** of downstream instances
  - Do regular **health checks** to your instances
  - Provide **SSL termination (HTTPS)** for your websites
  - High availability across zones

---

- `ELB (Elastic Load Balancer)`
  - a managed **load balancer**

  - AWS **guarantees** that it will be working
  - AWS **takes care of** upgrades, maintenance, high availability
  - AWS provides only a few configuration knobs

- It **costs less** to setup your own load balancer but it will be a lot more effort on your end (maintenance, integrations)
- 4 kinds of load balancers offered by AWS:
  - `Application Load Balancer` (HTTP / HTTPS only) – **Layer 7**
  - `Network Load Balancer` (ultra-high performance, allows for TCP) – **Layer 4(IP addresses, ports, and protocol)**
  - `Gateway Load Balancer` – **Layer 3**
  - `Classic Load Balancer` (retired in 2023) – **Layer 4 & 7**

---

### Comparison

| Application Load Balancer               | Network Load Balancer                                 | Gateway Load Balancer                                       |
| --------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------------- |
| HTTP / HTTPS / gRPC protocols (Layer 7) | TCP / UDP protocols (Layer 4)                         | `GENEVE` Protocol on IP Packets (Layer 3)                   |
| **HTTP Routing** features               | High **Performance**: millions of request per seconds | Route Traffic to Firewalls that you manage on EC2 Instances |
| **Static DNS** (URL)                    | **Static IP** through Elastic IP                      | Intrusion detection                                         |

![alb](./img/alb.png)

![nlb](./img/nlb.png)

![gwlb](./img/gwlb.png)

---

## Global Accelerator

- Leverage the **AWS internal network to route** to your application
- **2 `Anycast IP`** are created for your application
- The `Anycast IP` **send traffic** directly to `Edge Locations`
- The `Edge locations` **send the traffic** to your application

![accelerator](./img/accelerator.png)

---

- Works with `Elastic IP`, `EC2` instances, `ALB`, `NLB`, **public** or **private**
- **Consistent Performance**
  - **Intelligent routing** to lowest latency and **fast** regional failover
  - No issue with client cache (because the **IP doesn’t change**)
  - **Internal AWS network**

- **Health Checks**
  - Global Accelerator performs a `health check` of your applications
  - Helps make your application global (**failover** less than 1 minute for unhealthy)
  - Great for **disaster recovery** (thanks to the health checks)

- **Security**
  - **only 2 external IP** need to be whitelisted
  - **DDoS protection** thanks to AWS `Shield`

---

### vs CloudFront

- They **both** use the AWS **global network** and its `edge locations` around the world
- **Both** services integrate with AWS `Shield` for **DDoS protection**.

- `CloudFront`
  - Improves **performance** for both
    - **cacheable content** (such as images and videos)
    - **Dynamic content** (such as **API acceleration** and **dynamic site delivery**)
  - Content is **served at the edge**

- `Global Accelerator`
  - Improves **performance** for a wide range of **applications** over TCP or UDP
  - **Proxying packets at the edge** to applications running in one or more AWS Regions.
  - Good fit for **non-HTTP** use cases, such as gaming (UDP), IoT (MQTT), or Voice over IP
  - Good for HTTP use cases that require **static IP addresses**
  - Good for HTTP use cases that required **deterministic**, fast reg**ional failover**

---

## Route 53

- A highly available, scalable, fully managed and `Authoritative DNS`
  - Authoritative = the customer (you) can **update the DNS records**
- Route 53 is also a **Domain Registrar**
- Ability to **check the health** of your resources
- The only AWS service which provides **100% availability SLA**
- Why Route 53? 53 is a reference to the traditional **DNS port**

![route53](./img/route53.png)

---

### Records

- How you want to **route traffic for a domain**
- Each record contains:
  - `Domain/subdomain Name` – e.g., example.com
  - `Record Type` – e.g., A or AAAA
  - `Value` – e.g., 12.34.56.78
  - `Routing Policy` – how Route 53 responds to queries
  - `TTL` – amount of time the record **cached at DNS Resolvers**
- Route 53 supports the following DNS **record types**:
  - (must know) A / AAAA / CNAME / NS
  - (advanced) CAA / DS / MX / NAPTR / PTR / SOA / TXT / SPF / SRV

---

### Record Types

- `A`: maps a hostname to `IPv4`
- `AAAA`: maps a hostname to `IPv6`
- `CNAME`: maps a hostname to **another hostname(alias)**
  - The target is a domain name which **must have an A or AAAA record**
  - Can’t create a CNAME record for the top node of a DNS namespace (Zone Apex)
  - Example: you can’t create for example.com, but you can create for `www.example.com`
- `NS`: **Name Servers** for the Hosted Zone
  - Control how traffic is routed for a domain

---

### Hosted Zones

- A **container for records** that define how to route traffic to a domain and its subdomains
- `Public Hosted Zones`:
  - contains records that specify how to **route traffic on the Internet** (public domain names)
  - e.g., application1.mypublicdomain.com
    ![route53_public](./img/route53_public.png)

- `Private Hosted Zones`
  - contain records that specify how you **route traffic within one or more VPCs** (private domain names)
  - e.g., application1.company.internal
    ![route53_private](./img/route53_private.png)

- You pay **$0.50 per month** per hosted zone
