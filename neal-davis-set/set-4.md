# Questions

### Q1

An Amazon RDS Read Replica is being deployed in a separate region. The master database is not encrypted but all data in the new region must be encrypted. How can this be achieved?

#### Options

[] Enabled encryption on the master DB instance, then create an encrypted cross-region Read Replica

*Your answer is incorrect*

[x] Encrypt a snapshot from the master DB instance, create an encrypted cross-region Read Replica from the snapshot

[] Enable encryption using Key Management Service (KMS) when creating the cross-region Read Replica

*Correct answer*

[] Encrypt a snapshot from the master DB instance, create a new encrypted master DB instance, and then create an encrypted cross-region Read Replica

---
