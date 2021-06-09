## S3 Replication
* S3 bucket replication can be in the same or different region. 
* Can be cross account
* Can be bucket level ,prefix ,tag based.
* Versioning should be enabled on both source and destination.
* Only new objects are replicated. 
* very good when there is some regulatory compliance for replication.
* object replication between dev and test is fast. 

## S3 Replication Step by Step
* Create a new bucket with versioning enabled (note versioning should be enabled on both buckets).
![](https://github.com/ashish85ku/aws/blob/main/s3bucket_update/bucketproperties/replication/1.PNG)
* Go to management of the first Bucket
![](https://github.com/ashish85ku/aws/blob/main/s3bucket_update/bucketproperties/replication/2.PNG)
* Click on create Replication Rule.
![](https://github.com/ashish85ku/aws/blob/main/s3bucket_update/bucketproperties/replication/3.PNG)
* Choose different options and click save
![](https://github.com/ashish85ku/aws/blob/main/s3bucket_update/bucketproperties/replication/4.PNG)
![](https://github.com/ashish85ku/aws/blob/main/s3bucket_update/bucketproperties/replication/4.2.PNG)
![](https://github.com/ashish85ku/aws/blob/main/s3bucket_update/bucketproperties/replication/4.3.PNG)

* Select the bucket on which management changes are done and upload the file. 
![](https://github.com/ashish85ku/aws/blob/main/s3bucket_update/bucketproperties/replication/5.1.PNG)
![](https://github.com/ashish85ku/aws/blob/main/s3bucket_update/bucketproperties/replication/5.2.PNG)
![](https://github.com/ashish85ku/aws/blob/main/s3bucket_update/bucketproperties/replication/5.3.PNG)

* Check the replication 
![](https://github.com/ashish85ku/aws/blob/main/s3bucket_update/bucketproperties/replication/6.1.PNG)
![](https://github.com/ashish85ku/aws/blob/main/s3bucket_update/bucketproperties/replication/6.PNG)
