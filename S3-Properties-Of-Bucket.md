## Versioning
* Keep Versioning of object 
* Protect Accidental Deletion 
* Versioning is optional at bucket level. by default it is disabled
* when we enable the versioning of non version bucket all object version will be null . 
* Versioning can't be implemented at individual object level. 

### Enable Versioning and Check Properties
* Click Properties Of the bucket and press edit for Bucket Versioning  
![](https://github.com/ashish85ku/aws/blob/main/s3bucket_update/bucketproperties/versioning/BucketVersion1.PNG)
* Select and Enable versioning in the bucket
![](https://github.com/ashish85ku/aws/blob/main/s3bucket_update/bucketproperties/versioning/BucketVersion2.PNG)
* Check the properties of the object and see the version it is null
![](https://github.com/ashish85ku/aws/blob/main/s3bucket_update/bucketproperties/versioning/BucketVersion3.PNG)
* Upload the updated file again the the bucket with same name .
![](https://github.com/ashish85ku/aws/blob/main/s3bucket_update/bucketproperties/versioning/BucketVersion4.PNG)
* Check the Version of new file uploaded
![](https://github.com/ashish85ku/aws/blob/main/s3bucket_update/bucketproperties/versioning/BucketVersion6.PNG)


## Server Access Logs
* Do not enable this there is heavy implication on cost. 
### Enable Access Logs and Check properties.

### Enable Object Lock

### AWS S3 Tags.
* Tags can be assigned to most aws resources. 
* Can be used for automation ,security(policies),cost tracking etc.
* Key Value pair applied to S3 Objects Environment=Dev,Classification=secure,Project=A.
* Can be used to create lifecycle policies. 
* Can be updated continuously during lifecycle of object.

## Transfer Acceleration
* Sometime the transfer is faster from the edge node . 
* It is a paid service.


## Requester Pay

## S3 Event Notification
* Configure Notification when Certain Event Happens. 
* Event Source -> Object Creation,Object Removal,RRS (REDUCE Redundency Storage) event.
* Replication between buckets. 
* Event Destination will be - SNS Topic ,SQS Queue, Lamda Fuction.
*
