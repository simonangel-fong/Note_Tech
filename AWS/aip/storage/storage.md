# AIP: Storage

[Back](../index.md)

- [AIP: Storage](#aip-storage)
  - [EBS](#ebs)
    - [EBS Volume](#ebs-volume)
  - [EFS](#efs)
    - [Performance \& Storage Classes](#performance--storage-classes)
    - [Storage Classes](#storage-classes)
  - [EBS vs EFS](#ebs-vs-efs)
    - [EBS](#ebs-1)
    - [EFS](#efs-1)

---

## EBS

- `EBS (Elastic Block Store)` Volume
  - a **network drive** you can **attach to your instances** while they run
- It allows your instances to **persist data**, even **after their termination**
- They can only be **mounted to one instance at a time** (at the CCP level)
- They are bound to a specific `availability zone`
- Analogy: Think of them as a “network USB stick”

---

### EBS Volume

- It’s a **network drive** (i.e. not a physical drive)
  - It **uses the network** to communicate the instance, which means there might be a bit of **latency**
  - It can be **detached** from an EC2 instance and attached to another one quickly
- It’s **locked** to an `Availability Zone (AZ)`
  - An EBS Volume in us-east-1a cannot be attached to us-east-1b
  - To **move** a volume across, you first need to **snapshot** it
- Have a **provisioned capacity** (size in `GBs`, and `IOPS`)
  - You get **billed** for all the provisioned **capacity**
  - You can increase the capacity of the drive over time

![ebs](./img/ebs.png)

---

- **Delete on Termination** attribute
  - Controls the EBS behaviour **when an EC2 instance terminates**
  - By **default**, the **root** EBS volume is **deleted** (attribute enabled)
  - By **default**, any **other attached** EBS volume is **not deleted** (attribute disabled)
  - This can be controlled by the AWS console / AWS CLI
  - Use case:
    - **preserve root volume** when instance is terminated

---

## EFS

- `EFS`: `Elastic File System`

- Managed `NFS (network file system)` that can be **mounted on many EC2**
- EFS works with EC2 instances in **multi-AZ**
- Highly available, scalable, expensive (3x gp2), **pay per use**

![efs](./img/efs.png)

---

- **Use cases**:
  - content management,
  - web serving,
  - data sharing,
  - Wordpress
- Uses **NFSv4.1 protocol**
- Uses `security group` to **control access** to EFS
- Compatible with **Linux based AMI**
  - **not Windows**
- **Encryption at rest** using `KMS`
- `POSIX` **file system** (~Linux) that has a standard file API
- File system **scales automatically**, pay-per-use, **no capacity** planning!

---

### Performance & Storage Classes

- **EFS Scale**
  - **1000s of concurrent** NFS clients, **10 GB+ /s throughput**
  - Grow to Petabyte-scale network file system, automatically
- **Performance Mode** (set at EFS creation time)
  - **General Purpose** (default) – latency-sensitive use cases (web server, CMS, etc…)
  - **Max I/O** – higher latency, throughput, highly **parallel** (big data, media processing)
- **Throughput Mode**
  - `Bursting` – 1 TB = 50MiB/s + burst of up to 100MiB/s
  - `Provisioned` – **set your throughput** regardless of storage size, ex: 1 GiB/s for 1 TB storage
  - `Elastic` – **automatically scales** throughput up or down based on your workloads
    - Up to 3GiB/s for reads and 1GiB/s for writes
    - Used for **unpredictable workload**

---

### Storage Classes

- **Storage Tiers** (lifecycle management feature – move file after N days)
  - **Standard**: for **frequently accessed** files
  - **Infrequent access** (`EFS-IA`): cost to retrieve files, lower price to store.
  - **Archive**: **rarely accessed** data (few times each year), 50% cheaper
  - Implement `lifecycle policies` to **move files** between storage tiers
- Availability and durability
  - **Standard**: **Multi-AZ**, great for prod
  - **One Zone**: **One AZ**, great for **dev**, backup enabled by default, compatible with IA (`EFS One Zone-IA`)
- Over 90% in cost savings

![efs_tier](./img/efs_tier.png)

---

## EBS vs EFS

### EBS

- `EBS` volumes…
  - **one instance** (except multi-attach io1/io2)
  - are **locked** at the Availability Zone (AZ) level
  - gp2: IO increases if the disk size increases
  - gp3 & io1: can increase IO independently
- To **migrate** an EBS volume **across AZ**
  - Take a **snapshot**
  - **Restore** the snapshot to another AZ
  - EBS backups use IO and you shouldn’t run them while your application is handling a lot of traffic
- **Root** EBS Volumes of instances **get terminated by default** if the EC2 instance gets terminated.
  - you can disable that

![ebs_migrate](./img/ebs_migrate.png)

---

### EFS

- **Mounting** 100s of instances **across AZ**
- EFS **share** website files (WordPress)
- **Only** for `Linux Instances (POSIX)`
- `EFS` has a **higher price** point than `EBS`
- Can leverage **Storage Tiers** for **cost savings**
- Remember: EFS vs EBS vs Instance Store

![efs_az](./img/efs_az.png)
