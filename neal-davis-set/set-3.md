# Questions

### Q1

A retail company runs an on-premises application that uses Java Spring Boot on Windows servers. The application is resource-intensive and handles customer-facing operations. The company wants to modernize the application by migrating it to a containerized environment running on AWS. The new solution must automatically scale based on Amazon CloudWatch metrics and minimize operational overhead for managing infrastructure.

Which solution will meet these requirements with the LEAST operational overhead?

#### Options

[] Use AWS App Runner to containerize the application. Deploy the containerized application to Amazon Elastic Kubernetes Service (Amazon EKS) on Amazon EC2 instances.

[] Use AWS App2Container to containerize the application. Deploy the containerized application to Amazon Elastic Container Service (Amazon ECS) on Amazon EC2 instances by using an AWS CloudFormation template.

*Your answer is incorrect*

[x] Use AWS App2Container to containerize the application. Deploy the containerized application to Amazon Elastic Container Service (Amazon ECS) on AWS Fargate by using an AWS CloudFormation template.

*Correct answer*

[] Use AWS App Runner to containerize the application. Use App Runner to automatically deploy and manage the application without using ECS or EC2

---

### Q2

A company needs to implement a new data retention policy for regulatory compliance. As part of this policy, sensitive documents that are stored in an Amazon S3 bucket must be protected from deletion or modification for a fixed period of time.

Which solution will meet these requirements?

#### Options

*Correct answer*

[] Enable S3 Object Lock on the required objects and set compliance mode.

*Your answer is incorrect*

[x] Activate S3 Object Lock in compliance mode on the bucket. Configure a WORM (Write Once, Read Many) policy.

[] Create an Amazon S3 bucket with versioning enabled. Use a lifecycle rule to automatically delete older versions after the retention period.

[] Use AWS Backup to create immutable backups of the S3 objects and enforce a retention policy.

---

### Q3

A financial services company manages its web application on Amazon EC2 instances. The EC2 instances are registered in an IP address-type target group behind an Application Load Balancer (ALB). The company uses AWS Systems Manager for patching and routine maintenance of the instances.

To meet security compliance requirements, the company must ensure that EC2 instances are temporarily removed from service during patching to prevent serving traffic. During a recent patching attempt, the company experienced application errors and traffic disruptions.

Which combination of solutions will resolve these issues? (Select TWO.)

#### Options

[] Configure ALB health checks to automatically remove unhealthy instances during patching. Use Systems Manager Run Command to apply the patches manually.

*Your selection is incorrect*

[x] Change the target type of the target group from IP address type to instance type and re-register the instances.

*Correct selection*

[] Use the Systems Manager Maintenance Windows feature to schedule patching and automatically deregister instances from the ALB during updates.

[] Use Systems Manager State Manager to schedule patching jobs and ensure instances are deregistered and re-registered with the ALB after patching is complete.

*Your selection is correct*

[x]Implement the AWSEC2-PatchLoadBalancerInstance Systems Manager Automation document to manage the patching process for EC2 instances behind the ALB.

---

### Q4

A company recently performed a lift and shift migration of its on-premises Oracle database workload to run on an Amazon EC2 memory-optimized Linux instance. The EC2 Linux instance uses a 1 TB Provisioned IOPS SSD (io1) EBS volume with 64,000 IOPS. The database storage performance after the migration is slower than the performance of the on-premises database.

Which solution will improve storage performance?

#### Options

[] Increase the Provisioned IOPS SSD (io1) EBS volume to more than 64,000 IOPS.

*Correct answer*

[] Add more Provisioned IOPS SSD (io1) EBS volumes. Use OS commands to create a Logical Volume Management (LVM) stripe.

[] Increase the size of the Provisioned IOPS SSD (io1) EBS volume to 2 TB.

*Your answer is incorrect*

[x] Change the EC2 Linux instance to a storage-optimized instance type. Do not change the Provisioned IOPS SSD (io1) EBS volume.

---

### Q5

An online store uses an Amazon Aurora database. The database is deployed as a Multi-AZ deployment. Recently, metrics have shown that database read requests are high and causing performance issues which result in latency for write requests.

What should the solutions architect do to separate the read requests from the write requests?

#### Options

*Your answer is incorrect*
[] Create a read replica and modify the application to use the appropriate endpoint

*Correct answer*
[] Update the application to read from the Aurora Replica

[] Create a second Amazon Aurora database and link it to the primary database as a read replica

[] Enable read through caching on the Amazon Aurora database

---

### Q6

An organization is extending a secure development environment into AWS. They have already secured the VPC including removing the Internet Gateway and setting up a Direct Connect connection. What else needs to be done to add encryption?

#### Options

[] Configure an AWS Direct Connect Gateway

*Your answer is incorrect*

[x] Enable IPSec encryption on the Direct Connect connection

[] Setup the Border Gateway Protocol (BGP) with encryption

*Correct answer*

[] Setup a Virtual Private Gateway (VPG)

---

### Q7

A company has deployed an application that consists of several microservices running on Amazon EC2 instances behind an Amazon API Gateway API. A Solutions Architect is concerned that the microservices are not designed to elastically scale when large increases in demand occur.

Which solution addresses this concern?

#### Options

*Your answer is incorrect*
[x] Use an Elastic Load Balancer to distribute the traffic between the microservices. Configure Amazon CloudWatch metrics to monitor traffic to the microservices.

[] Spread the microservices across multiple Availability Zones and configure Amazon Data Lifecycle Manager to take regular snapshots.

[] Use Amazon CloudWatch alarms to notify operations staff when the microservices are suffering high CPU utilization.

*Correct answer*
[] Create an Amazon SQS queue to store incoming requests. Configure the microservices to retrieve the requests from the queue for processing

---

### Q8

A company requires a high-performance file system that can be mounted on Amazon EC2 Windows instances and Amazon EC2 Linux instances. Applications running on the EC2 instances perform separate processing of the same files and the solution must provide a file system that can be mounted by all instances simultaneously.

Which solution meets these requirements?

#### Options

*Your answer is incorrect*

[x] Use Amazon FSx for Windows File Server for the Windows instances. Use Amazon FSx for Lustre for the Linux instances. Link both Amazon FSx file systems to the same Amazon S3 bucket.

[] Use Amazon FSx for Windows File Server for the Windows instances. Use Amazon Elastic File System (Amazon EFS) with Max I/O performance mode for the Linux instances.

[] Use Amazon Elastic File System (Amazon EFS) with General Purpose performance mode for the Windows instances and the Linux instances.

*Correct answer*

[] Use Amazon FSx for Windows File Server for the Windows instances and the Linux instances.

---

### Q9

A company runs a business-critical application in the us-east-1 Region. The application uses an Amazon Aurora MySQL database cluster which is 2 TB in size. A Solutions Architect needs to determine a disaster recovery strategy for failover to the us-west-2 Region. The strategy must provide a recovery time objective (RTO) of 10 minutes and a recovery point objective (RPO) of 5 minutes.

Which strategy will meet these requirements?

#### Options

[] Recreate the database as an Aurora multi master cluster across the us-east-1 and us-west-2 Regions with multiple writers to allow read/write capabilities from all database instances.

*Your answer is incorrect*
[x] Create a cross-Region Aurora MySQL read replica in us-west-2 Region. Configure an Amazon EventBridge rule that invokes an AWS Lambda function that promotes the read replica in us-west-2 when failure is detected.

[] Create a multi-Region Aurora MySQL DB cluster in us-east-1 and us-west-2. Use an Amazon Route 53 health check to monitor us-east-1 and fail over to us-west-2 upon failure.

*Correct answer*
[] Recreate the database as an Aurora global database with the primary DB cluster in us-east-1 and a secondary DB cluster in us-west-2. Use an Amazon EventBridge rule that invokes an AWS Lambda function to promote the DB cluster in us-west-2 when failure is detected.

---

### Q10

An online education company is launching a new e-learning platform on AWS. The platform will run on Amazon EC2 instances deployed across multiple Availability Zones in multiple AWS Regions. Students worldwide will access the platform through the internet to stream educational content. The company wants to ensure that each student is directed to the EC2 instances in the Region that is geographically closest to their location. The solution must provide high availability and efficient traffic routing.

Which solution will meet these requirements?

#### Options

[] Use Amazon Route 53 weighted routing policy to balance traffic across Regions. Use an internet-facing Application Load Balancer to distribute traffic across the EC2 instances within each Availability Zone.

[] Use Amazon Route 53 geolocation routing policy to direct students to the closest Region. Use an internet-facing Application Load Balancer to distribute traffic across the EC2 instances within each Region.

*Correct answer*

[] Use Amazon Route 53 latency routing policy to direct students to the Region with the lowest network latency. Use an internet-facing Application Load Balancer to distribute traffic across the EC2 instances within each Region.

*Your answer is incorrect*

[x] Use Amazon Route 53 geoproximity routing policy to route students to the geographically closest Region. Configure an internet-facing Network Load Balancer to distribute traffic across the EC2 instances within each Availability Zone.

---

### Q11

A company has a Production VPC and a Pre-Production VPC. The Production VPC uses VPNs through a customer gateway to connect to a single device in an on-premises data center. The Pre-Production VPC uses a virtual private gateway attached to two AWS Direct Connect (DX) connections. Both VPCs are connected using a single VPC peering connection.

How can a Solutions Architect improve this architecture to remove any single point of failure?

#### Options

[] Add a set of VPNs between the Production and Pre-Production VPCs.

*Correct answer*

[] Add additional VPNs to the Production VPC from a second customer gateway device.

[] Add an additional VPC peering connection between the two VPCs.

*Your answer is incorrect*

[x] Add a second virtual private gateway and attach it to the Production VPC.

---

### Q12

A company needs to migrate a large quantity of data from an on-premises environment to Amazon S3. The company is connected via an AWS Direct Connect (DX) connection. The company requires a fully managed solution that will keep the data private and automate and accelerate the replication of the data to AWS storage services.

Which solution should a Solutions Architect recommend?

#### Options

*Your answer is incorrect*

[x] Deploy an AWS DataSync agent for the on-premises environment. Configure a task to replicate the data and connect it to a public endpoint.

[] Deploy an AWS Storage Gateway volume gateway in stored volume mode and take point-in-time copies of the volumes using AWS Backup.

[] Deploy an AWS Storage Gateway file gateway with a local cache and store the primary data set in Amazon S3.

*Correct answer*
[] Deploy an AWS DataSync agent for the on-premises environment. Configure a task to replicate the data and connect it to a VPC endpoint.

---