# AWS SAA-C03 — Exam Reflex Playbook (Living Cheat Sheet)

> **How to use this file (0 extra hours added to your 4 hr/day cap):**
> 1. **Pre-Mock (5 min):** Cover the **Immediate Choice** column and rapid-fire through the signals in `< 5 sec` each before starting Udemy Mocks #1–12.
> 2. **Post-Mock (25 min Micro-Patch):** Add 1 row for every missed/flagged question using the exact constraint phrase from the stem. **Bold** any row you miss twice.
> 3. **Day 17 Sweep (90 min):** Drill every bolded row until automatic.

---

## Layer 1: Identity, Governance & Data Security (Domain 1)

| Exam Signal (Exact Phrase) | Immediate Choice | Trap That Usually Fools You |
|---|---|---|
| *"Cannot be overridden by admins or root"* / *"Org-wide guardrail"* | **AWS Organizations SCP (`Deny`)** | IAM policies don't restrict root; SCPs apply to member accounts (not management account) |
| *"Let devs create IAM roles without privilege escalation"* | **IAM Permission Boundaries** | Permission boundaries cap max permissions; they don't grant permissions alone |
| *"Centralized human SSO across multiple AWS accounts"* | **IAM Identity Center** | Creating IAM users per account fails ops-overhead & centralization constraints |
| ***"Third-party SaaS cross-account access securely"*** | **IAM Role Trust Policy + `sts:ExternalId`** | Prevents confused-deputy (`Wrong Failure Scope` if using IAM Identity Center, which is human SSO; never share access keys) |
| *"Mobile/web users need temporary AWS credentials"* | **Amazon Cognito (User Pool + Identity Pool)** | IAM users don't scale to thousands/millions of external end-users |
| *"Auto-rotate RDS/Redshift credentials, no hardcoded secrets"* | **AWS Secrets Manager** | SSM Parameter Store `SecureString` is cheaper but lacks built-in RDS auto-rotation |
| *"Cross-account encrypted S3/EBS or custom key rotation/audit"* | **Customer-Managed KMS Key (CMK) + Key Policy** | AWS-managed keys (`aws/s3`) cannot be shared cross-account or have custom policies |
| ***"Reduce KMS API costs on high-throughput S3 bucket"*** | **S3 Bucket Keys** | Cuts `GenerateDataKey`/`Decrypt` calls (`Feasible but Suboptimal`/wrong feature if picking S3 Transfer Acceleration, which speeds uploads) |
| *"WORM compliance; even root cannot delete for X years"* | **S3 Object Lock (Compliance Mode)** | Governance Mode can be bypassed with `s3:BypassGovernanceRetention` |

---

## Layer 2: Networking, Edge & Encryption in Transit (Domains 1, 3, 4)

| Exam Signal (Exact Phrase) | Immediate Choice | Trap That Usually Fools You |
|---|---|---|
| *"HTTPS with minimal operational overhead"* | **ACM + CloudFront / ALB** (TLS termination) | Public ACM certs **cannot** be exported onto EC2 instances |
| *"CloudFront custom domain SSL cert missing in console"* | **Issue ACM cert in `us-east-1`** | CloudFront requires `us-east-1`; ALB/NLB require the same region as the LB |
| *"End-to-end encryption + AWS WAF / L7 path routing"* | **ALB (ACM) → HTTPS Target Group → EC2** | ALB skips backend cert chain verification; CloudFront custom origin requires valid public CA cert |
| *"Load balancer must NOT decrypt TLS / L4 passthrough"* | **NLB (`TCP 443`) → EC2 terminates TLS** | ALB and NLB `TLS 443` both decrypt; you lose AWS WAF & L7 routing on NLB |
| *"Enforce HTTPS for all S3 API requests"* | **S3 Bucket Policy `Deny` on `aws:SecureTransport: false`** | Bucket encryption at rest (`SSE-S3`/`SSE-KMS`) does not enforce TLS in transit |
| *"Encrypt AWS Direct Connect traffic in transit"* | **Direct Connect + Site-to-Site VPN (or MACsec)** | Direct Connect is private dedicated fiber, **unencrypted by default** |
| *"Private S3 / DynamoDB access with ZERO NAT GW cost"* | **Gateway VPC Endpoint** | Interface Endpoint for S3 costs hourly + per-GB; Gateway Endpoint is free |
| *"Private access to ECR, Secrets Manager, or partner SaaS"* | **Interface VPC Endpoint / AWS PrivateLink** | ECR image pulls need `ecr.api` + `ecr.dkr` Interface Endpoints **plus** S3 Gateway Endpoint |
| *"Connect VPCs with overlapping CIDRs securely"* | **AWS PrivateLink** | VPC Peering and Transit Gateway fail on overlapping CIDR blocks |
| *"Hub-and-spoke routing across 10+ VPCs + on-prem"* | **AWS Transit Gateway** | VPC Peering is non-transitive and becomes an unmanageable $N(N-1)/2$ mesh |
| *"Outbound HTTPS from private subnet fails after NACL edit"* | **Allow inbound ephemeral `TCP 1024–65535` on NACL** | NACLs are stateless (Security Group statefulness does not bypass NACL return rules) |
| ***"Global non-HTTP TCP/UDP low latency + static Anycast IPs"*** | **AWS Global Accelerator** | CloudFront uses dynamic edge IPs (not 2 static IPs); Route 53 failover is active-passive + DNS-cached, not lowest latency or fast failover (`Hard Constraint Violation`) |

---

## Layer 3: Compute, Decoupling & Resilience / DR (Domains 2, 3)

| Exam Signal (Exact Phrase) | Immediate Choice | Trap That Usually Fools You |
|---|---|---|
| *"Decouple spiky traffic with strict FIFO ordering"* | **Amazon SQS FIFO** | Standard SQS is best-effort order and at-least-once delivery |
| *"One event → multiple decoupled consumers / filtered rules"* | **SNS + SQS Fan-Out** or **EventBridge** | EventBridge wins for JSON payload filtering, SaaS events, and 100+ AWS targets |
| *"Multi-step workflow, branching, retries, >15 min"* | **AWS Step Functions** | Chaining Lambdas synchronously creates tight coupling and timeout traps |
| *"Serverless/Lambda bursts exhausting RDS connections"* | **Amazon RDS Proxy** | Adding Read Replicas or larger RDS instances doesn't stop connection-storm exhaustion |
| *"Automatic AZ failover for RDS (minimal downtime)"* | **RDS Multi-AZ** | Read Replicas replicate asynchronously and do **not** provide automatic HA failover |
| *"Multi-AZ Aurora + high reads / write latency"* | **Route reads to existing Aurora Replica (reader endpoint)** | Creating another replica is `Over-Engineered`; unlike standard RDS Multi-AZ passive standby, an Aurora Multi-AZ replica is already active and readable |
| ***"Sub-minute cross-region DB RPO / local cross-Region reads"*** | **Aurora Global Database (+ local reader endpoint)** | Standard RDS cross-Region Read Replica has higher lag, manual promotion, and requires RDS (not MySQL on EC2) (`Hard Constraint Violation`); local reader endpoint ≠ VPC PrivateLink |
| *"Lowest-cost DR; hours of RTO/RPO acceptable"* | **Backup & Restore** (`AWS Backup` cross-region) | Multi-Region Active-Active or Warm Standby violates cost constraints |
| *"Minutes RTO; core DB live in DR region, compute off"* | **Pilot Light** | Warm Standby keeps scaled-down compute running; Backup & Restore is too slow |
| *"Eliminate Lambda cold starts on latency-sensitive API"* | **Lambda Provisioned Concurrency** | Increasing memory speeds execution but doesn't eliminate cold-start init |
| *"Tightly coupled HPC / lowest inter-node latency"* | **Cluster Placement Group** | Spread = isolate critical nodes across hardware; Partition = distributed big data |

---

## Layer 4: Storage, Databases & Analytics (Domains 3, 4)

| Exam Signal (Exact Phrase) | Immediate Choice | Trap That Usually Fools You |
|---|---|---|
| *"Shared POSIX file system across multiple EC2/ECS/Lambda"* | **Amazon EFS** | EBS attaches to 1 EC2 per AZ (except niche Multi-Attach `io2` needing cluster FS) |
| *"Shared Windows SMB file system + Active Directory"* | **Amazon FSx for Windows File Server** | EFS is NFS (Linux only), not SMB |
| *"Sub-ms HPC/ML scratch file system backed by S3"* | **Amazon FSx for Lustre** | S3 alone lacks POSIX; EFS has higher per-op latency for HPC |
| *"Consistent >16,000 IOPS or sub-ms block storage"* | **EBS `io2` Block Express** | `gp3` caps at 16,000 IOPS / 1,000 MB/s |
| *"Ultra-fast temporary scratch (loss on stop acceptable)"* | **EC2 Instance Store** | Survives reboot, wiped on stop/terminate/hardware failure |
| *"Unpredictable S3 access patterns, zero retrieval fees"* | **S3 Intelligent-Tiering** | Standard-IA / Glacier Instant Retrieval charge per-GB retrieval fees |
| *"Rarely accessed (quarterly/yearly) + ms retrieval"* | **S3 Glacier Instant Retrieval** | Glacier Flexible/Deep Archive take minutes to hours, failing ms-retrieval constraint |
| *"Multi-year archive, 12-hr retrieval OK, lowest cost"* | **S3 Glacier Deep Archive** | Standard-IA or Glacier Instant Retrieval costs far more for multi-year retention |
| *"Ad-hoc SQL on S3 data lake (cut scan cost & latency)"* | **Athena + Parquet/ORC + Partitioning** | Uncompressed CSV/JSON scans entire dataset and balloons Athena cost |
| *"Zero-ops real-time streaming delivery to S3/Redshift"* | **Amazon Data Firehose** | Kinesis Data Streams requires managing shards (or On-Demand) + consumers |
| *"Microsecond reads on DynamoDB without managing Redis"* | **DynamoDB Accelerator (DAX)** | ElastiCache Redis is for RDS or custom structures, not drop-in DynamoDB API caching |

---

## Layer 5: Cost Optimization Traps (Domain 4)

| Exam Signal (Exact Phrase) | Immediate Choice | Trap That Usually Fools You |
|---|---|---|
| *"Steady 24/7 compute, flexibility across EC2 families/Fargate/Lambda"* | **Compute Savings Plans** | Standard RIs / EC2 Instance SPs lock you to instance family & region |
| *"Fault-tolerant / stateless batch at max discount"* | **EC2 Spot Instances / AWS Batch + Spot** | Never put stateful or non-interruptible single-node workloads on Spot |
| *"Spiky DB traffic with long idle periods"* | **DynamoDB On-Demand** or **Aurora Serverless v2** | Provisioned RDS/DynamoDB wastes money during idle troughs |
| *"Cut commercial DB (Oracle/SQL Server) licensing cost"* | **DMS + SCT → Aurora / RDS PostgreSQL or MySQL** | Reserved Instances cut compute, not commercial engine license costs |
| *"Minimize NAT Gateway cost (non-prod / dev)"* | **Single shared NAT Gateway** | Prod HA still needs per-AZ NAT GW; Gateway Endpoints avoid NAT for S3/DDB |

---

## Mock Error Additions (Append During Days 5–16)

| Mock # | Exam Signal (From Question) | Immediate Choice | Trap You Fell For |
|---|---|---|---|
| `M#` | | | |
| `ND #1 Q3` | *"Only 2 IP addresses to whitelist + lowest latency + fast regional failover"* | **AWS Global Accelerator (multi-Region NLB)** | Route 53 failover lacks 2 static IPs, isn't latency-based, and has DNS-caching delay (`Hard Constraint Violation`); CloudFront lacks 2 static IPs |
| `ND #1 Q1` | *"MySQL on EC2 + poor read latency in Europe"* | **Aurora Global Database (MySQL-compatible) + local reader endpoint** | RDS Read Replica assumes DB is already on RDS (`Hard Constraint Violation`); confused local reader endpoint with VPC private endpoint |
| `ND #3 Q5` | *"Multi-AZ Aurora + high reads causing write latency"* | **Update app to read from existing Aurora Replica** | Treated Aurora Multi-AZ like passive RDS Multi-AZ standby and created an unnecessary extra read replica (`Over-Engineered`) |
