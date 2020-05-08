RDS:
1) Is a managed SQL database
2) To increase read capabilities, we have read replicas and have multi AZ support by having standby RDS replica
2) There can be 5 read replicas, which can be in same AZ, different AZ or even cross region
3) Read replicas are having an Async replication
4) If master and read replica are in same AZ, then async replication won't cost any penny
5) If master and read replica in different AZ, then replication costs
6) With multi AZ support, we are having a standby RDS with sync replication, uses same DNS name - so failover is easy
7) Backups - manual(DB Snapshot), Automatic (Daily backups during maintenance window). Transaction logs are backed every 5 minutes. Backups can be retained from 7 to 35 days
8) Encryption - Can be rest (Only when a DB created for first time), On fly (Using SSL). Can also be encrypted by IAM - ec2 instance will call a RDS api and gets a token and using this the connection is encrypted to RDS. This s valid for 15 minutes
9) If master is not encrypted, then read replica cannot be encrypted
0) An un-encrypted DB can be encrypted by - taking a snapshot, copy the snapshot to an encrypted one, restore this snapshot of DB and make application listen to this DB

ElasticCache:
1) This is an in memory caching solution offered by AWS
2) The cached data is not stored in disk or ssd, rather it is stored in memory. Hence the read is super fast and efficient
3) In the backend, we can use either Redis or Memcached as caching solution
4) Redis - Supports multi AZ, taking cache backup and restore, if an instance fails, we can still retain the cache data, it is more like having two instances replicating data between them, so if one fails, we can relay on another. 
5) Also, Redis has durability on the cached data
6) Memcached - Doesn't have multi AZ support. It stores data in shards, a portion of data in one instance and the next portion in another ec2 instance. If an instance goes down, cached data can't be retained. It has multi threading capabilities, which helps in vertical scaling
7) We can encrypt the connection using Redis Auth
8) IAM doesn't have any encryption for ElasticCache 