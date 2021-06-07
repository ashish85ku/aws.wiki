## Type of data stored in S3 
1. Media File and archives. 
2. Application Packages and Logs. 
3. Backup of your databases or storage devices. 
4. long term Archives. 
5. All S3 storage classes help to optimize your cost while meeting access time needs.
6. All storage are designed for durability 99.99999999999(11 9's)

## Type of Storage Classes
1) Standard - frequent . >= 3 AZs
2) Standard IA- Infrequent Access (backup for disaster recovery) and long lived., >=3 AZ
3) One Zone IA- Infrequent Access (Thumbnail and can be recreated) and long lived and non critical data.,1 AZ
4) Intelligent Tiering- long lived data with changing or unknown access pattern. >=3 AZ\
5) Glacier - Archival data will be minutes to hrs. >=3
6) Glacier Deep Archive- Data rarely retrieved .data retrieved in hrs, >=3

## Storage class transition 
![transition model](https://github.com/ashish85ku/aws/blob/main/s3bucket_update/bucketproperties/storageclasses/storageclasstransitionmodel.PNG)

## Comparison of storage classes 
![Storage Classes](https://github.com/ashish85ku/aws/blob/main/s3bucket_update/bucketproperties/storageclasses/comparision.PNG)

[Storage lifecycle management](https://github.com/ashish85ku/aws/wiki/S3-Storage-Life-Cycle-Management)


