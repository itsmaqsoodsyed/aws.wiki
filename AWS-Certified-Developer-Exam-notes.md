* All AWS CLI commands start with ‘aws’ keyword

* RDS can have upto 5 Read Replicas. Read Replicas can be in multi-AZ or multi-region. They can be promoted to primary if needed. No charge for multi-AZ read replica but there is a charge for multi-Region Read Replica

* Aurora can have upto 15 Read Replicas. Aurora can scale in increments of 64GB upto 128TB

* SQS: Standard message size 256 KB. Greater than that can be stored using Amazon S3 or Amazon DynamoDB, with Amazon SQS holding a pointer to the Amazon S3 object, or you can split a large message into smaller messages.
