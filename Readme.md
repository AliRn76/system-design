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

# The Importance of Microservices 

_Reference: https://www.splunk.com/en_us/blog/learn/microservices.html?301=appdynamics_

## Problems with the traditional monolithic approach
- As a monolithic application grows, making changes becomes harder — any change can affect unrelated parts of the system. 
- Testing, deployment, and maintenance become more difficult, and a failure in one component can bring down the entire application. 

## Why microservices help — main benefits
- **Flexibility & independent evolution:** Individual services can be updated, tested, deployed, and scaled separately, letting different teams work independently. 
- **Scalability & modularity:** You only scale the parts that need it, instead of scaling the entire application — efficient and resource-friendly. 
- **Better support for complexity:** When you need many user interaction models, business functions, or different services (web, APIs, background tasks), microservices let you evolve each part without affecting others. 

## Relation to previous approaches (SOA/Service-Oriented Architecture)
- The idea of dividing applications into smaller services isn’t new — earlier approaches like Service-Oriented Architecture (SOA) tried something similar. 
- Microservices build on and refine those ideas: they’re often better suited for web-based, cloud-native systems, giving developers more control and agility.

## What you should consider before using microservices
- It’s not about “monolith vs. microservices” in absolute — the decision should depend on the needs and complexity of your application. 
- Adopting microservices means you commit to continuous evolution: instead of distinct “phases,” development becomes an ongoing process. That requires teams ready for constant change. 
- Microservices add complexity: you must carefully manage data, dependencies, deployments and coordination among services. **Monitoring and architecture discipline are vital.**

# Pattern: Monolithic Architecture

_Reference: https://microservices.io/patterns/monolithic.html_

## What is “monolithic architecture” (in this context)
- A monolithic architecture means building an application as a single deployable/executable component, with one unified codebase and one database. All the “subdomains” (i.e. business capabilities or functional parts) live inside this one component. 
- That means that all operations — user requests, business logic, data access — happen locally, inside a single running process (or instance). 

## When monolithic architecture works well — its strengths
Because everything is in a single unit, monoliths offer several advantages (the “dark-matter forces” in their terminology get minimized):
- **Simple interactions & efficient communication:** Since everything runs in one process, calls between parts of the application are simple method or function calls, not remote calls over the network — easier to understand, faster, and efficient. 
- **Transactions are straightforward (ACID):** Operations that span multiple subdomains can easily be handled as normal database transactions (ACID), avoiding the complexity of distributed transactions. 
- **Less runtime & deployment coupling complexity:** Because there's just one component, there's no need to coordinate between separate deployable services, or deal with cross-service dependencies at runtime. 

In other words: especially for smaller applications, small teams, and early-stage projects, a monolithic architecture can make development, testing, and deployment more direct, predictable and efficient.

## What gets harder with monoliths — the drawbacks
As an application grows in size and complexity (more business domains, more functionality, more developers/teams), monolithic architecture shows its limitations:
- **Complexity & maintainability suffer:** A large monolith becomes harder to understand and maintain — subdomains intermingle, codebase becomes very large, and it's difficult for someone to reason about the whole system. 
- **Team autonomy decreases:** Because all teams work on the same codebase, coordination becomes heavier; it's harder for independent teams to develop, test, and deploy without affecting others. 
- **Slow build / deployment pipeline:** Building, testing, and deploying the entire application becomes slower as it grows, which reduces agility and undermines frequent deployments or continuous delivery. 
- **Inflexibility in technology choices:** A monolith typically sticks to a single technology stack. That means if one part of the application could benefit from a different language or framework, it's costly to adopt — because it impacts the whole application. 
- **Scaling & resource segregation limitations:** You cannot easily scale only parts of the application according to load or isolate resource-heavy/critical subdomains for performance, availability or security — scaling or changes always affect the entire app. 

Thus, the drawbacks become more severe as complexity or team size increases. 

## What to do if a monolith becomes a burden — mitigation & evolution
The article suggests some strategies to keep a monolith manageable, even as it grows:
- **Modularize the monolith:** Instead of having a tangled “everything together” codebase, structure the application into vertical “slices” (subdomains) where each slice includes its UI, business logic and persistence. That makes the codebase more organized and maintainable. 
- **Improve build and deployment pipeline:** Use incremental build tools, automated and parallelized test pipelines, merge-queues, etc., to reduce build time coupling — making it feasible to maintain a larger monolith without degrading deployment speed. 

# Introduction to gRPC

_Reference: https://grpc.io/docs/what-is-grpc/introduction/_

## What is gRPC
- gRPC is an open‑source Remote Procedure Call (RPC) framework that lets a client application call methods on a server application on a different machine — as if the server’s code were a local object in the client. 
- It supports many languages and platforms: you could, for instance, write a gRPC server in Java and have clients in Python, Go, Ruby, etc. 

## How gRPC works — Protocol Buffers & Service Definition
- By default, gRPC uses Protocol Buffers (aka “protobuf”) both as its Interface Definition Language (IDL) and as the binary format for messages. 
- Developers define message structures and service interfaces in .proto files. For example:
```bash
service Greeter {
  rpc SayHello (HelloRequest) returns (HelloReply);
}

message HelloRequest {
  string name = 1;
}

message HelloReply {
  string message = 1;
}
```
Then gRPC (via the protobuf compiler + plugin) generates client- and server‑side code (stubs and message classes) for your chosen language. 
- On the client side you get a “stub” that behaves like a local object; on the server side you implement the service logic — gRPC handles serialization, communication, and method invocation under the hood. 

## Types of RPC Methods / Communication Patterns
gRPC supports multiple communication patterns (not just “one request → one response”): 
- **Unary RPC:** one request, one response (like a typical function call). 
- **Server streaming:** client sends one request, server returns a stream of responses. 
- **Client streaming:** client sends a stream of requests, then gets a single response. 
- **Bidirectional streaming:** both client and server send streams of messages independently (full-duplex), over a single connection. 

This flexibility makes gRPC well‑suited for real‑time data transfer, large messages, streaming APIs, or services that need to push data continuously.

## Why gRPC is popular / What it brings
- **High performance:** thanks to binary serialization (protobuf) and HTTP/2-based transport, gRPC is often far more efficient than text-based protocols like JSON-over-HTTP. 
**Polyglot & cross‑platform support:** you define interfaces once, then generate client/server code for many languages automatically. 
- **Built-in advanced features:** such as streaming, flow control, authentication, load‑balancing, and tracing support. 
- **Strong contract definitions:** using protobuf IDL ensures type safety and clearer API contracts — reducing ambiguity compared to loosely typed JSON APIs. 

## When / Where to Use gRPC
gRPC fits especially well when:
- You build distributed systems, microservices, or systems connecting many different services possibly in different languages.
- You need efficiency, performance, and low latency — for example, real‑time streaming, large data transfer, or high request rates.
- You want clear, strongly typed, language‑agnostic interfaces that you can generate client/server code automatically.

You need advanced features like streaming, flow control, authentication, load balancing — more than a standard REST/HTTP API gives you out-of-the-box.

# TODO:
https://engineering.linkedin.com/architecture/brief-history-scaling-linkedin
https://engineering.linkedin.com/performance/how-linkedin-used-pops-and-rum-make-dynamic-content-download-25-faster
https://engineering.linkedin.com/samza/real-time-insights-linkedins-performance-using-apache-samza
https://engineering.linkedin.com/analytics/real-time-analytics-massive-scale-pinot
https://www.linkedin.com/pulse/invisible-infrastructure-alex-vauthey/
https://engineering.linkedin.com/garbage-collection/garbage-collection-optimization-high-throughput-and-low-latency-java-applications
https://engineering.linkedin.com/performance/optimizing-linux-memory-management-low-latency-high-throughput-databases
https://linkedin.github.io/rest.li/Dynamic_Discovery
https://www.confluent.io/blog/event-streaming-platform-1/
https://engineering.linkedin.com/kafka/kafka-linkedin-current-and-future
https://engineering.linkedin.com/architecture/restli-restful-service-architecture-scale
https://www.linkedin.com/pulse/armen-hamstra-how-he-broke-linkedin-got-promoted-angel-au-yeung/
https://engineering.linkedin.com/performance/how-linkedin-used-pops-and-rum-make-dynamic-content-download-25-faster
https://highscalability.com/
https://highscalability.com/scaling-pinterest-from-0-to-10s-of-billions-of-page-views-a/
https://github.com/Akshat-Jain/database-internals-notes/blob/main/Part%201%3A%20Storage%20Engines/Chapter%201%20-%20Introduction%20and%20Overview.md

