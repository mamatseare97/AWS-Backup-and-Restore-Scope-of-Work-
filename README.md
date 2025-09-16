# AWS-Backup-and-Restore-Scope-of-Work-
The objective of this project is to design, implement, and test a reliable, automated backup and restore solution that securely transfers files and videos from Google Drive and external drives to Amazon S3. The solution focuses on ensuring data integrity, high availability, and disaster recovery readiness for critical files.
Scope of Work (SOW) – Backup and Restore Solution 

1. Project Overview / Background 

The objective of this project is to design, implement, and test a reliable, automated backup and restore process that securely transfers files/videos  from Google Drive and external drive to Amazon S3, ensuring data integrity, availability, and disaster recovery.  

2. Objectives 

POC objectives include: 

Download data from google drive and use power automate to load data to Amazon S3.  

 

 

3. Scope of Work / Deliverables 

Backup Automation Setup:  

Configure an integration (via Microsoft power automate or third-party tool like rclone) to automatically copy files/videos from google drive and external drive to Amazon S3 bucket.  

Ensure encryption in transit (HTTPS/TLS) and encryption at rest (S3 SSE). 

Restore Procedure: 

Develop  the process to restore files from S3 back to Google Drive or a local machine. 

Test restore functionality to confirm file integrity.   

Monitoring & Alerts: 

Enable S3 Event Notifications or CloudWatch to monitor backup success/failure.  

Configure email/SNS alerts for any failures. 

Security & Access Control: 

Apply IAM roles/policies with least privilege access to S3 buckets. 

In Scope: 

Setting up the S3 bucket with required configurations (versioning, encryption, lifecycle policies) 

Connecting Microsoft power automate to download files  

Testing both backup and restore processes. 

 
Out of Scope: 

Training relevant team members. 

document the process to restore files from S3 back to Google Drive or a local machine. 

 

4. Roles & Responsibilities 

Provider Responsibilities: 

Analyze the existing storage (Google Drive / external drive) to assess size, structure, and compatibility with Amazon S3. 

Define an optimal S3 bucket structure and configure storage classes. 

Transfer data from Google Drive/external drives to Amazon S3 using secure methods (e.g., Microsoft Power Automate, rclone). 

Set up automated backup policies (versioning, lifecycle rules). 

Configure AWS Backup or S3 Lifecycle policies for cost optimization and compliance.  

Perform at least one test restore to validate backup reliability. 

 
Client Responsibilities: 

Grant the provider access to Google Drive or external drives, including any necessary admin credentials.  

Confirm the total dataset size and formats to be migrated.  

Ensure that the data being migrated complies with company policies and applicable regulations (e.g., POPIA). 

Provide clear requirements for backup structure (e.g., folder hierarchy, retention policy, file naming conventions). 

5. Timeline / Milestones 

2 days : Requirements gathering 

1 - 2 days: S3 bucket & permissions setup 

2 – 3 days: Integration configuration 

2 days : Testing backup & restore 

1 – 3 days: Documentation & training  

6. Acceptance Criteria 

100% of identified files and folders from the source storage (Google Drive / external drives) are migrated to the designated Amazon S3 bucket. 

No corrupted or incomplete files exist in the S3 storage. 

Lifecycle policies and/or AWS Backup rules are configured as per client requirements (e.g., retention periods, archival to Glacier). 

Access control is configured using AWS IAM policies and bucket policies according to least privilege.  

Compliance requirements (e.g., POPIA) are met as documented in project requirements. 

At least one successful restore from S3 to a target location is completed and verified by the client. 

Client staff receive documentation and/or training on how to perform backups and restores from S3. 

7. Assumptions 

The client will provide full access to the source storage (Google Drive and/or external drives) before the migration starts. 

The total volume of data to be migrated has been clearly identified and approved by both parties before project initiation.  

Reliable internet connectivity will be available for the duration of the migration to ensure smooth transfer to Amazon S3. 

The client will provide necessary credentials and permissions for accessing Google Drive and/or external storage devices. 

The client is responsible for confirming that the migrated data is complete and correct during the acceptance phase. 

8. Pricing & Payment Terms 

 

 
