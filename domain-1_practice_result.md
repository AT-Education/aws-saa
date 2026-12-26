# AWS SAA-C03 — Domain 1 Study Summary, Weak Points & Q&A Set

## Session Summary
Across **7 Domain 1 scenarios** (including the targeted hybrid drill), you rotated across **Task 1.1 (Identity)**, **Task 1.2 (Network)**, and **Task 1.3 (Data)**. You passed **5/7 on the first try** and recovered the remaining **2/7** (`Q3` and `Q4`) after a single Socratic nudge.

| # | Task | Layer | Core Concept | Format | 1st Try | Final | Status |
|---|---|---|---|---|---|---|---|
| **Q1** | Task 1.1 | Identity | Org-root SCP vs. Permission Boundaries | Single-Select | `B` | `B` | Pass |
| **Q2** | Task 1.2 | Network | AWS PrivateLink vs. Transit Gateway / Peering | Single-Select | `A` | `A` | Pass |
| **Q3** | Task 1.3 | Data | Cross-account `SSE-KMS` CMK + S3 Bucket Keys | Choose TWO | `A, E` | `A, B` | Recovered |
| **Q4** | Task 1.1 | Identity | Cross-account `sts:ExternalId` (Confused Deputy) | Single-Select | `C` | `A` | Recovered |
| **Q5** | Task 1.2 | Network | Stateful SGs, Stateless NACLs & Egress-Only IGW | Single-Select | `A` | `A` | Pass |
| **Q6** | Task 1.3 | Data | ACM TLS 1.3, Block Public Access & `aws:SecureTransport` | Single-Select | `A` | `A` | Pass |
| **Q7** | Task 1.1 & 1.3 | Identity & Data | `sts:ExternalId` + CMK Grants + S3 Bucket Keys | Single-Select | `A` | `A` | Pass |

---

## Weak Points & Error Log

### Consolidated Error Log (First-Try Misses)
```text
Domain 1 | Data | SSE-KMS-Bucket-Keys | Pair CMK key policies/grants with S3 Bucket Keys to cut KMS call costs on heavy lakes.
Domain 1 | Identity | STS-ExternalId | Require a unique sts:ExternalId in cross-account trust policies to mitigate SaaS confused-deputy risks.
```

### Patterns to Watch on Exam Day
1. **Conflating Workforce SSO with Cross-Account Service Delegation:** IAM Identity Center permission sets govern human workforce access—not third-party or automated `AssumeRole` confused-deputy boundaries (`sts:ExternalId`).
2. **Over-Reaching for Edge/Transfer Features on Cost Prompts:** S3 Transfer Acceleration improves upload/routing speed, not KMS API request billing. For high-volume `SSE-KMS` reads/writes, look for **S3 Bucket Keys**.
3. **Key-Policy Scope on Managed vs. Customer Keys:** AWS-managed keys (`aws/s3`) cannot match the custom cross-account key-policy/grant controls and audit flexibility of a customer-managed KMS key (CMK).

---

## Domain 1 Q&A Revision Set

### Q1. Why can't member-account admins bypass an organization-root SCP?
* **Answer:** SCPs set the maximum permission boundary for member accounts in AWS Organizations (excluding the management account). Even if an IAM policy or permission boundary allows an action, the effective permission is the intersection with the SCP—so an explicit `Deny` in an SCP cannot be overridden by member-account admins.

### Q2. When should you pick AWS PrivateLink over VPC Peering or Transit Gateway?
* **Answer:** Pick **AWS PrivateLink** when you need unidirectional, private-IP access to a specific service (fronted by an NLB) without requiring non-overlapping CIDRs, hub-and-spoke route-table management, or bidirectional VPC trust.

### Q3. How do S3 Bucket Keys reduce KMS costs without sacrificing auditability?
* **Answer:** **S3 Bucket Keys** keep a short-lived bucket-level data key inside S3 so requests don't have to hit AWS KMS for every single `GenerateDataKey` operation, lowering KMS request costs during heavy scans while still supporting customer-managed CMK governance and CloudTrail tracking.

### Q4. What problem does `sts:ExternalId` solve in a cross-account IAM trust policy?
* **Answer:** It mitigates the **confused-deputy problem** in multi-tenant/SaaS integrations where a third party could otherwise trick your service into assuming a cross-account role on behalf of another customer.

### Q5. How do Security Groups, Network ACLs, and Egress-Only Internet Gateways differ?
* **Answer:** **Security Groups** are stateful ENI firewalls (no explicit `Deny` rules). **Network ACLs** are stateless subnet-level filters that support explicit `Deny` rules and require explicit ephemeral port ranges (`1024–65535`). An **Egress-Only Internet Gateway (EIGW)** enables outbound-only IPv6 traffic from private subnets without allowing unsolicited inbound IPv6 connections.

### Q6. What is the cleanest way to enforce modern TLS and block accidental public S3 reads?
* **Answer:** Use **ACM** certificates on the ALB (with a modern TLS policy and HTTPS redirect) for automated renewal, paired with account-level **S3 Block Public Access** and a bucket policy requiring `aws:SecureTransport` (`true`) for encryption in transit.

### Q7. How do you distinguish `SSE-S3`, `SSE-KMS` (CMK), and `SSE-C` on the exam?
* **Answer:**
  * **`SSE-S3`:** AWS-managed keys; simplest setup, least custom policy/grant control.
  * **`SSE-KMS` (CMK):** Customer-managed key; supports custom key policies, cross-account grants, rotation, and CloudTrail visibility (pair with S3 Bucket Keys for high-volume scans).
  * **`SSE-C`:** Customer-supplied keys sent per request; high operational/security burden—avoid when SDKs/apps must not handle raw keys.