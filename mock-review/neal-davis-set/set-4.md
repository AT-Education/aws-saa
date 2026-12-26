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

### Q2

An IoT sensor is being rolled out to thousands of a company’s existing customers. The sensors will stream high volumes of data each second to a central location. A solution must be designed to ingest and store the data for analytics. The solution must provide near-real time performance and millisecond responsiveness.

Which solution should a Solutions Architect recommend?

#### Options

*Your answer is incorrect*
[x] Ingest the data into an Amazon Kinesis Data Stream. Process the data with an AWS Lambda function and then store the data in Amazon RedShift.

*Correct answer*
[] Ingest the data into an Amazon Kinesis Data Stream. Process the data with an AWS Lambda function and then store the data in Amazon DynamoDB.

[] Ingest the data into an Amazon SQS queue. Process the data using an AWS Lambda function and then store the data in Amazon DynamoDB.

[] Ingest the data into an Amazon SQS queue. Process the data using an AWS Lambda function and then store the data in Amazon RedShift.

---

### Q3

Over 500 TB of data must be analyzed using standard SQL business intelligence tools. The dataset consists of a combination of structured data and unstructured data. The unstructured data is small and stored on Amazon S3. Which AWS services are most suitable for performing analytics on the data?

#### Options

[] Amazon ElastiCache for Redis with cluster mode enabled

*Your answer is incorrect*
[x] Amazon RDS MariaDB with Amazon Athena

*Correct answer*
[] Amazon Redshift with Amazon Redshift Spectrum

[] Amazon DynamoDB with Amazon DynamoDB Accelerator (DAX)

---