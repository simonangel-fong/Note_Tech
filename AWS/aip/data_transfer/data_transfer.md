# AIP: Data Transfer

[Back](../index.md)

- [AIP: Data Transfer](#aip-data-transfer)
  - [AWS DataSync](#aws-datasync)
  - [AWS Transfer Family](#aws-transfer-family)
  - [DataSync vs Transfer Family](#datasync-vs-transfer-family)

---

## AWS DataSync

- **Move large amount** of data to and from
  - **On-premises** / other cloud to AWS (NFS, SMB, HDFS, S3 API…) – **needs agent**
  - **AWS to AWS** (different storage services) – **no agent** needed
- Can **synchronize** to:
  - Amazon `S3` (any storage classes – including Glacier)
  - Amazon `EFS`
  - Amazon `FSx` (Windows, Lustre, NetApp, OpenZFS...)
- **Replication tasks** can be **scheduled** hourly, daily, weekly
- **File permissions and metadata are preserved** (NFS POSIX, SMB…) (**Exam**)
- One agent task can use **10 Gbps**, can setup a **bandwidth limit**

![sync](./img/sync.png)

![sync](./img/sync01.png)

---

## AWS Transfer Family

- A fully-managed service for **file transfers** into and out of `Amazon S3` or `Amazon EFS` using the `FTP protocol`
- Supported Protocols
  - AWS Transfer for `FTP` (File Transfer Protocol (FTP))
  - AWS Transfer for `FTPS` (File Transfer Protocol over SSL (FTPS))
  - AWS Transfer for `SFTP` (Secure File Transfer Protocol (SFTP))
- Managed infrastructure, Scalable, Reliable, **Highly Available** (**multi-AZ**)
- **Pay** per provisioned **endpoint per hour** + **data transfers** in GB
- Store and manage **users’ credentials** within the service
- Integrate with existing **authentication systems**
  - `Microsoft Active Directory`, `LDAP`, Okta, `Amazon Cognito`, custom
- Usage: **sharing files**, **public datasets**, **CRM**, **ERP**, …

![transfer_family](./img/transfer_family.png)

---

## DataSync vs Transfer Family

- `AWS DataSync`
  - built for automated, high-speed **data migrations and synchronization** between storage systems
- `AWS Transfer Family`
  - provides managed **file-transfer endpoints** (SFTP, FTPS, FTP, AS2, and web browsers) for users, partners, and legacy applications moving files into or out of Amazon S3 or EFS.
