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

## Database Scaling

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
    - Sharding separates large databases into smaller, more easily managed parts called shards. Each shard shares the
      same schema, though the actual data on each shard is unique to the shard.
    - ![img_3.png](img_3.png)
    - The most important factor to consider when implementing a sharding strategy is the choice of the sharding key.
    - Sharding key (known as a partition key) consists of one or more columns that determine how data is distributed.
    - Resharding data:
        - a single shard could no longer hold more data due to rapid growth.
        - Certain shards might experience shard exhaustion faster than others due to uneven data distribution. When
          shard exhaustion happens, it requires updating the sharding function and moving data around. Consistent
          hashing is a commonly used technique to solve this problem.
    - Celebrity problem:
        - Excessive access to a specific shard could cause server overload.
        - Imagine data for Katy Perry, Justin Bieber, and Lady Gaga all end up on the same shard. For social
          applications, that shard will be overwhelmed with read operations. To solve this problem, we may need to
          allocate a shard for each celebrity. Each shard might even require further partition.
    - Join and de-normalization:
        - Once a database has been sharded across multiple servers, it is hard to perform join operations across
          database shards. A common workaround is to de-normalize the database so that queries can be performed in a
          single table.
          ![img_4.png](img_4.png)

# Back-of-the-envelope Estimation

_Reference: https://bytebytego.com/courses/system-design-interview/back-of-the-envelope-estimation_

## Power of two

| Power | 	Approximate value | 	Full name | 	Short name |
|-------|--------------------|------------|-------------|
| 10    | 1 Thousand         | 1 Kilobyte | 1 KB        |
| 20    | 1 Million          | 1 Megabyte | 1 MB        |
| 30    | 1 Billion          | 1 Gigabyte | 1 GB        |
| 40    | 1 Trillion         | 1 Terabyte | 1 TB        |
| 50    | 1 Quadrillion      | 1 Petabyte | 1 PB        |

## Latency numbers

| Operation                                     name | 	Time                   |
|----------------------------------------------------|-------------------------|
| L1 cache reference                                 | 0.5 ns                  |       
| Branch mispredict                                  | 5 ns                    |       
| L2 cache reference                                 | 7 ns                    |       
| Mutex lock/unlock                                  | 100 ns                  |       
| Main memory reference                              | 100 ns                  |       
| Compress 1K bytes with Zippy                       | 10,000 ns = 10 µs       |       
| Send 2K bytes over 1 Gbps network                  | 20,000 ns = 20 µs       |       
| Read 1 MB sequentially from memory                 | 250,000 ns = 250 µs     |       
| Round trip within the same datacenter              | 500,000 ns = 500 µs     |       
| Disk seek                                          | 10,000,000 ns = 10 ms   |       
| Read 1 MB sequentially from the network            | 10,000,000 ns = 10 ms   |       
| Read 1 MB sequentially from disk                   | 30,000,000 ns = 30 ms   |       
| Send packet CA (California) ->Netherlands->CA      | 150,000,000 ns = 150 ms |       

## Availability numbers

| Availability % | Downtime per day    | Downtime per week | Downtime per month | Downtime per year |
|----------------|---------------------|-------------------|--------------------|-------------------|
| 99%            | 14.40 minutes       | 1.68 hours        | 7.31 hours         | 3.65 days         |
| 99.99%         | 8.64 seconds        | 1.01 minutes      | 4.38 minutes       | 52.60 minutes     |
| 99.999%        | 864.00 milliseconds | 6.05 seconds      | 26.30 seconds      | 5.26 minutes      |
| 99.9999%       | 86.40 milliseconds  | 604.80            | 2.63 seconds       | 31.56 seconds     |

## Example: Estimate Twitter QPS and storage requirements

- Assumptions:
    - 300 million monthly active users.
    - 50% of users use Twitter daily.
    - Users post 2 tweets per day on average.
    - 10% of tweets contain media.
    - Data is stored for 5 years.
- Query per second (QPS) estimate:
    - Daily active users (DAU) = 300 million * 50% = 150 million
    - Tweets QPS = 150 million * 2 tweets / 24 hour / 3600 seconds = ~3500
    - Peek QPS = 2 * QPS = ~7000
- Estimate media storage here.
    - Average tweet size:
    - tweet_id 64 bytes
    - text 140 bytes
    - media 1 MB
    - Media storage: 150 million * 2 * 10% * 1 MB = 30 TB per day
    - 5-year media storage: 30 TB * 365 * 5 = ~55 PB

# A Framework For System Design Interviews

_Reference: https://bytebytego.com/courses/system-design-interview/a-framework-for-system-design-interviews_

## Understand the problem and establish design scope (3-10 min)

- What specific features are we going to build?
- How many users does the product have?
- How fast does the company anticipate to scale up? What are the anticipated scales in 3 months, 6 months, and a year?
- What is the company’s technology stack? What existing services you might leverage to simplify the design?

## Propose high-level design and get buy-in (10-15 min)

In this step, we aim to develop a high-level design and reach an agreement with the interviewer on the design. It is a
great idea to collaborate with the interviewer during the process.

- Come up with an initial blueprint for the design. Ask for feedback. Treat your interviewer as a teammate and work
  together. Many good interviewers love to talk and get involved.
- Draw box diagrams with key components on the whiteboard or paper. This might include clients (mobile/web), APIs, web
  servers, data stores, cache, CDN, message queue, etc.
- Do back-of-the-envelope calculations to evaluate if your blueprint fits the scale constraints. Think out loud.
  Communicate with your interviewer if back-of-the-envelope is necessary before diving into it.

## Design deep dive (10-25 min)

At this step, you and your interviewer should have already achieved the following objectives:

- Agreed on the overall goals and feature scope
- Sketched out a high-level blueprint for the overall design
- Obtained feedback from your interviewer on the high-level design
- Had some initial ideas about areas to focus on in deep dive based on her feedback

## Wrap up (3-5 min)

In this final step, the interviewer might ask you a few follow-up questions or give you the freedom to discuss other
additional points. Here are a few directions to follow:

- The interviewer might want you to identify the system bottlenecks and discuss potential improvements. Never say your
  design is perfect and nothing can be improved. There is always something to improve upon. This is a great opportunity
  to show your critical thinking and leave a good final impression.
- It could be useful to give the interviewer a recap of your design. This is particularly important if you suggested a
  few solutions. Refreshing your interviewer’s memory can be helpful after a long session.
- Error cases (server failure, network loss, etc.) are interesting to talk about.
- Operation issues are worth mentioning. How do you monitor metrics and error logs? How to roll out the system?
- How to handle the next scale curve is also an interesting topic. For example, if your current design supports 1
  million users, what changes do you need to make to support 10 million users?
- Propose other refinements you need if you had more time.

Dos

- Always ask for clarification. Do not assume your assumption is correct.
- Understand the requirements of the problem.
- There is neither the right answer nor the best answer. A solution designed to solve the problems of a young startup is
  different from that of an established company with millions of users. Make sure you understand the requirements.
- Let the interviewer know what you are thinking. Communicate with your interview.
- Suggest multiple approaches if possible.
- Once you agree with your interviewer on the blueprint, go into details on each component. Design the most critical
  components first.
- Bounce ideas off the interviewer. A good interviewer works with you as a teammate.
- Never give up.

Don’ts

- Don't be unprepared for typical interview questions.
- Don’t jump into a solution without clarifying the requirements and assumptions.
- Don’t go into too much detail on a single component in the beginning. Give the high-level design first then drills
  down.
- If you get stuck, don't hesitate to ask for hints.
- Again, communicate. Don't think in silence.
- Don’t think your interview is done once you give the design. You are not done until your interviewer says you are
  done. Ask for feedback early and often.
