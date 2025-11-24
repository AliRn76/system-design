# Scale From Zero To Millions Of Users

_Reference: https://bytebytego.com/courses/system-design-interview/scale-from-zero-to-millions-of-users_

## Databases
- SQL
- No-SQL
  - Key-Value
    - Redis
    - DynamoDB
  - Document 
    - MongoDB
    - Couchbase
  - Column
    - ClickHouse
    - Cassandra
  - Graph
    - Neo4j
## Scaling 
- Vertical [scale-up]
  - Adding more power (CPU, RAM, etc.)
- Horizontal [scale-out]
  - Adding more servers into your pool of resources.
## Load Balancer
```
                                     |---private-ip--> Server 1
Client --public-ip--> LoadBalancer --|
                                     |---private-ip--> Server 2
```

![img.png](img.png)
## CDN
![img_1.png](img_1.png)
## Message Queue
![img_2.png](img_2.png)
## Logging, metrics, automation
- Logging
  - Monitor error logs
  - Monitor logs per service/ server
- Metrics
  - Host level metrics
    - CPU
    - Memory
    - disk I/O
    - etc
  - Aggregated level metrics
    - The performance of the entire database tier 
    - The performance of the entire cache tier
    - etc
  - Key business metrics
    - daily active users
    - retention
    - revenue
    - etc
- Automation
  - Continuous integration is a good practice
    - Build
    - Test
    - Deploy
  - Each code check-in is verified through automation
  - Allowing teams to detect problems early

# Database Scaling
- Replication
  ```
  Client --read--> [Slave, ...]
                     ^
                     |
                replication
                     |
                     v
  Client --write--> Master
  ```
  ![img_5.png](img_5.png)
- Vertical Scaling
  - Add more power (CPU, RAM, Disk, etc)
  - According to Amazon Relational Database Service (RDS), you can get a database server with 24 TB of RAM
  - stackoverflow.com in 2013 had over 10 million monthly unique visitors, but it only had 1 master database
- Horizontal Scaling
  - Sharding separates large databases into smaller, more easily managed parts called shards. Each shard shares the same schema, though the actual data on each shard is unique to the shard.
  - ![img_3.png](img_3.png)
  - The most important factor to consider when implementing a sharding strategy is the choice of the sharding key.
  - Sharding key (known as a partition key) consists of one or more columns that determine how data is distributed.
  - Resharding data:
    - a single shard could no longer hold more data due to rapid growth.
    - Certain shards might experience shard exhaustion faster than others due to uneven data distribution. When shard exhaustion happens, it requires updating the sharding function and moving data around. Consistent hashing is a commonly used technique to solve this problem.
  - Celebrity problem: 
    - Excessive access to a specific shard could cause server overload.
    - Imagine data for Katy Perry, Justin Bieber, and Lady Gaga all end up on the same shard. For social applications, that shard will be overwhelmed with read operations. To solve this problem, we may need to allocate a shard for each celebrity. Each shard might even require further partition.
  - Join and de-normalization:
    - Once a database has been sharded across multiple servers, it is hard to perform join operations across database shards. A common workaround is to de-normalize the database so that queries can be performed in a single table.
![img_4.png](img_4.png)
