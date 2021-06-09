# Introduction
* Store large Object with key value pair.
* Inexpensive storage medium
* Rest web service to access the data
* Also known as object storage.
* Store all Type of Files text binary backup archive. 
* S3 Service is a global service and can be at any region buckets should be region specific. 
* Static Website hosting
* Objects in S3 provide eventual consistency
* Support 3,500 TPS add data and 5500 to retrieve data
* object prefix is imp to use to increase performance and support in various configuration.

# S3 Bucket 
* Bucket is fundamental container in S3 
* Name of the bucket should be unique across all AWS Accounts.
* bucket name should be valid according to URL convention.
* If Object lock is enable the versioning of the object should be there. 
* You can have unlimited objects in bucket
* Each object is identified by key value pair. key is based on location of file in bucket and value is file itself.
* Max object size is 5 TB. 
* Note there is no sub bucket or folder concept in s3 everything is key. 

# Pricing At high level
* Cost storage per gb, reterival per gb, monthly tearing fee for intelligent tiering,data transfer fee.
* Data transfer to S3, S3 to cloudfront, S3 to service in same region. 

---

[S3 Bucket Creation and Upload file](https://github.com/ashish85ku/aws/wiki/S3--Create-Bucket-and-Upload-Document)