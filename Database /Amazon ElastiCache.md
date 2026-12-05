<img width="99" height="99" alt="image" src="https://github.com/user-attachments/assets/8fa29516-46b8-475a-a084-c65a4ae989c7" />

# **Amazon ElastiCache – In-Memory Caching | Database**

## **1. WHAT IS IT?**

**Amazon ElastiCache** is a fully managed in-memory caching service provided by AWS. It helps applications retrieve frequently accessed data quickly by storing it in memory (RAM).

It supports popular caching engines such as:

- Valkey
- Redis OSS
- Memcached

<img width="635" height="162" alt="image" src="https://github.com/user-attachments/assets/da1d8112-ed35-4f4b-9b32-4a1f4a566469" />


In simple words:

Imagine you are running an e-commerce website with thousands of customers.

Customers frequently access:

- Product details
- Product prices
- Product categories
- Customer profiles

Every time a customer opens a product page, the application sends a request to the database (Amazon RDS).

If thousands of customers repeatedly request the same product information, the database has to process the same queries again and again.

This can increase database workload and make the website slower.

**Solution: Amazon ElastiCache**

Instead of repeatedly fetching the same information from RDS, we store frequently accessed data in ElastiCache.

When another customer requests the same information, the application retrieves it directly from the cache.

Because cache data is stored in memory (RAM), it can be accessed much faster than retrieving the same data from a database.

**Real-time example:**

An e-commerce website has a popular laptop priced at ₹50,000.

1. The first customer requests the laptop details.
2. The application checks ElastiCache.
3. The data is not available, so it is a Cache Miss.
4. The application retrieves the details from Amazon RDS.
5. The application stores the result in ElastiCache.
6. The next customer requests the same laptop.
7. The application retrieves the details directly from ElastiCache.

This reduces repeated database queries and improves application response time.

[Learning AWS - DVA - Day 13: ElastiCache Strategies - DEV Community](https://images.openai.com/static-rsc-4/dFzn3vg8epbROUF_iU7RYY2iwWz_xf7V51tctWw9zY7EKUw9Vxp9MF29ZtAJV8l87XJd9MDWakTbAHJqxHhwOKqd4Lx0xjprNdUtB6wQwNvql9bl3wTOFTV7coDX8MG__cKwsm8mGpwlck1oXbc2rQ--m6u50unpEpLXiJhbdfc?purpose=inline)

[dev.to](https://dev.to/holehuy/learning-aws-dva-day-13-elasticache-strategies-5bc6?utm_source=chatgpt.com)

**Interview answer:**

"Amazon ElastiCache is a fully managed in-memory caching service provided by AWS. It stores frequently accessed data in memory using engines such as Valkey, Redis OSS, and Memcached. It reduces database workload, improves application performance, and provides low-latency data access."

## **2. WHY DO WE USE IT?**

We use Amazon ElastiCache for the following reasons:

| Reason                | Simple explanation                                                          |
| --------------------- | --------------------------------------------------------------------------- |
| Faster Data Access    | Retrieves frequently accessed data from memory.                             |
| Reduced Database Load | Reduces repeated queries to RDS and other databases.                        |
| Better Performance    | Improves application response time.                                         |
| Low Latency           | Provides very fast data retrieval.                                          |
| Scalability           | Supports scaling cache capacity as application demand increases.            |
| Session Management    | Stores application session information.                                     |
| High Availability     | Supports replication and failover with supported configurations.            |
| Cost Optimization     | Can reduce database workload and the need for additional database capacity. |

**Real-time example:**

Imagine an e-commerce website receives 50,000 requests for popular products during a festival sale.

Without ElastiCache:

- Every request may go to Amazon RDS.
- Database workload increases.
- Response time may increase.
- The database needs to process repeated queries.

With ElastiCache:

- Frequently requested product information is stored in memory.
- Applications retrieve cached information quickly.
- Fewer repeated queries reach RDS.
- Application performance improves.

**Simple comparison:**

**Without ElastiCache**

**Application**

**Amazon RDS**

Repeated database queries

**With ElastiCache**

**Application**

Check Cache First

**ElastiCache (RAM)**

Cache Hit → Return cached data

**Amazon RDS**

Cache Miss → Fetch original data

## **3. WHEN TO USE ELASTICACHE?**

Use Amazon ElastiCache when:

1. Your application frequently accesses the same data.
2. You want to reduce database queries.
3. Your application response time is slow.
4. Your database experiences heavy read traffic.
5. You need fast session management.
6. You need real-time leaderboards or counters.
7. You want to improve application performance.

**Simple example:**

An online shopping website displays the same product catalog to thousands of customers.

Instead of retrieving product information from RDS every time, the application stores popular product details in ElastiCache.

When customers request those products, the application retrieves the cached data.

**Important:** ElastiCache is generally used as a caching layer, not as a direct replacement for your primary database. Your application should be designed to handle cache misses and cache expiration.

## **4. KEY COMPONENTS**

Amazon ElastiCache has six important components.

### **1. Redis OSS / Valkey**

Redis OSS and Valkey are in-memory data store engines used by ElastiCache.

They support different data structures such as:

- Strings
- Lists
- Sets
- Sorted Sets
- Hashes

**Example:**

An e-commerce company stores popular product information in Redis.

```
Key: product:101
Value: Laptop, Price: 50000
```

When customers request this product, the application can retrieve the information from the cache instead of querying RDS repeatedly.

**Important:** AWS currently supports Valkey, Redis OSS, and Memcached as ElastiCache engines. Valkey is another Redis-compatible open-source option.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

Amazon ElastiCache+1



### **2. Memcached**

Memcached is another in-memory caching engine supported by Amazon ElastiCache.

It is mainly used for simple key-value caching.

**Example:**

A news website displays the same popular news articles to thousands of visitors.

Instead of retrieving the same article information repeatedly from the database, the application stores frequently accessed content in Memcached.

**Redis OSS/Valkey vs Memcached:**

| Redis OSS / Valkey                                                      | Memcached                          |
| ----------------------------------------------------------------------- | ---------------------------------- |
| Supports multiple data structures                                       | Mainly simple key-value caching    |
| Supports replication                                                    | No built-in replication            |
| Supports sorted sets and lists                                          | Does not support these structures  |
| Supports persistence-related features depending on engine/configuration | Primarily an ephemeral cache       |
| Suitable for advanced caching use cases                                 | Suitable for simple object caching |

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

Amazon ElastiCache+1

### **3. Nodes**

A node is an individual cache server that provides memory and processing capacity.

In simple words, think of a node as a server that stores cached information in RAM.

**Example:**

An application creates an ElastiCache cluster with multiple nodes.

- Node 1 stores cached information.
- Node 2 maintains a replica of the data.
- Additional nodes can help increase capacity or read scalability, depending on the configuration.

[How Amazon ElastiCache Boosts Application Performance and Scalability](https://images.openai.com/static-rsc-4/3R1pxnCHW1lFmtphuwFMhXeUHcHK-YNheGg2mNWf5Z06nDK8a_4XzRdROniEsg1GdIxt7435wYFxOiGcW_BS_nMb45Y4oOLQc2Z4htE1NYJNHBtZaGuWG9bKu9kMasIoWikiKZMOD35H7wdVnUXv6w-aEa9S1y2HEklDCttshoI?purpose=inline)

[cloudoptimo.com](https://www.cloudoptimo.com/blog/how-amazon-elasticache-boosts-application-performance-and-scalability/?utm_source=chatgpt.com)

### **4. Clusters**

A cluster is a logical group of cache nodes that work together to provide caching services.

In simple words, instead of depending on one cache server, we can use multiple nodes to provide more capacity and availability.

**Example:**

An e-commerce website has millions of product records that need to be cached.

The company creates an ElastiCache cluster with multiple nodes to support its application workload.

**Important:** Redis OSS and Valkey clusters can use shards to distribute data across multiple nodes. Memcached distributes cached data across its nodes differently.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

Amazon ElastiCache+1



### **5. Replication**

Replication means maintaining copies of cached data across multiple nodes.

In simple words:

Imagine your primary cache node fails.

If you have configured a replica node, ElastiCache can use the replica for recovery and failover.

**Example:**

An online shopping application uses:

- Primary Node: Handles read and write requests.
- Replica Node: Maintains a copy of the primary node's data and can serve read requests.

If the primary node fails, a replica can be promoted to primary when automatic failover is configured.

[AWS Elasticache - Cache Deployment Options](https://images.openai.com/static-rsc-4/5A-1a7uhxA3MmmBJVGPxeLueUqhfxRY6jxWFEPIqkzWFH3UXIJLMrclM7ffxn1bRUgBWvOrHhXZp_OwEOBcsErlhNLVeEmD5fmrbDCIT3sidAzbVpIvhXlWEFjJri6ZxwQlsb2GN1sGsbxqa0aFu7hgtBSR2GUUpW_xTwrTGgiw?purpose=inline)

[viblo.asia](https://viblo.asia/p/aws-elasticache-cache-deployment-options-LzD5dR2OZjY?utm_source=chatgpt.com)

**Important:** Replication is available for Valkey and Redis OSS, not Memcached.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

Amazon ElastiCache+1



### **6. TTL (Time To Live)**

TTL means Time To Live.

It defines how long cached data should remain available before it automatically expires.

In simple words:

Imagine an e-commerce website stores product prices in ElastiCache.

The company wants cached prices to remain available for only five minutes.

After five minutes, the cached entry expires. When the application requests the product again, it can retrieve the latest price from the database and cache it again.

**Example:**

```
SET product:101 "Laptop-50000" EX 300
```

Here:

- `SET` stores the data.
- `product:101` is the key.
- `Laptop-50000` is the value.
- `EX 300` means the data expires after 300 seconds (5 minutes).

**Why is TTL important?**

- Prevents outdated cached information from staying indefinitely.
- Automatically removes expired cache entries.
- Helps manage memory usage.
- Keeps cached information fresh when combined with an appropriate refresh strategy.

[Redis Performance Tuning: How to Optimize Redis for High-Traffic Applications - DEV Community](https://images.openai.com/static-rsc-4/KUw0C5ztbH3PnEgT086PUPLc1ckvjtqAiModF5pdgv-G31BbVp8uAYTnN7AGIybWkQrgPb-xH9pAGxuowqZanbIkxcAmPoLb0vzFzVNGGPeTfBh1NQsxkdidfPkLKwgAGa02NvcX-8eMZGEkpTHFccmG4_1Ta7iXxCWuZIQ5WIk?purpose=inline)

[dev.to](https://dev.to/documatic/redis-performance-tuning-how-to-optimize-redis-for-high-traffic-applications-51km?utm_source=chatgpt.com)

## **5. AMAZON ELASTICACHE – 3 USE CASES**

### **Use Case 1: Product Catalog Caching**

**Scenario:**

An e-commerce company sells thousands of products online.

Customers frequently visit popular product pages to check:

- Product name
- Product price
- Product description
- Product availability

**Problem:**

Every time a customer opens a product page, the application queries Amazon RDS.

Thousands of repeated requests increase database workload and can slow down the website.

**Solution:**

Use Amazon ElastiCache with Redis OSS or Valkey to cache frequently accessed product information.

How it works:

1. Customer opens a product page.
2. Application checks ElastiCache.
3. If the product exists in the cache, the application retrieves it directly.
4. If the product is not available, the application retrieves it from RDS.
5. Application stores the product information in ElastiCache.
6. Subsequent customers can retrieve the cached information.

**Simple example:**

Product information:

| Product ID | Product    | Price   |
| ---------- | ---------- | ------- |
| P101       | Laptop     | ₹50,000 |
| P102       | Mobile     | ₹25,000 |
| P103       | Headphones | ₹2,000  |

The application caches popular product details so that repeated requests don't always reach RDS.

[Learning AWS Day by Day — Day 42 — Amazon ElastiCache - DEV Community](https://images.openai.com/static-rsc-4/JsMFud7L-znLMBHf2Y0hrDojnliRBdZkw99kvNctroMBacI1CgUfSP8H6hHXOY01B_iuNbvYEzAcqf6FnzGxNmmcHtHZv8Ocx8v6dm-EebBwCefbam4mcrNaLWpem54SZrUxPUdnyrMSGj0HYfBLdftVpEN8PxW3aIbU8jHdEuk?purpose=inline)

[dev.to](https://dev.to/rksalo88/learning-aws-day-by-day-day-42-amazon-elasticache-2a70?utm_source=chatgpt.com)

**Interview example:** An e-commerce company uses ElastiCache to cache frequently accessed product information and reduce repeated database queries.

### **Use Case 2: Session Store**

**Scenario:**

An online shopping application has multiple EC2 instances behind an Application Load Balancer.

Customers log in and continue shopping.

**Problem:**

Imagine a customer logs in through EC2 Instance 1.

The next request is forwarded by the Load Balancer to EC2 Instance 2.

If the session information is stored only locally on Instance 1, Instance 2 may not recognize the customer's login session.

**Solution:**

Use Redis as a centralized session store.

How it works:

1. Customer logs into the application.
2. Application creates a session ID.
3. Session information is stored in ElastiCache.
4. Customer sends another request.
5. Load Balancer forwards the request to another EC2 instance.
6. That EC2 instance retrieves the session information from ElastiCache.
7. The customer continues using the application without logging in again.

**Simple example:**

```
        Customer
            |
            v
    Application Load Balancer
            |
       -------------
       |           |
       v           v
    EC2-1        EC2-2
       |           |
       ------+------
              |
              v
       Amazon ElastiCache
          (Redis)
       Shared Session Data
```

**Real-time example:** An online banking website stores login session information centrally so that multiple application servers can access the same session.

[AWS session management - DEV Community](https://images.openai.com/static-rsc-4/_AGI7HHRjo9l9gJHK6HldMlZk0h_BhqKvSS-yDqIwgUGD4nhFtPk1CwyxjUOIzDqGYhcPifx2o2kRL7qXrLjyyoj6aEfONKQJJIr7yN2fibhhgh6YfdL1nq8pOKrE2wLjpAIEy7neMM2p91t2_HNO8vSLjaD1IfaCU5pnZUpeEI?purpose=inline)

[dev.to](https://dev.to/aws-builders/aws-session-management-im2?utm_source=chatgpt.com)

**Interview example:** Redis can be used as a centralized session store so multiple application servers can access shared session information.

### **Use Case 3: Leaderboards and Rate Limits**

**Scenario:**

A gaming company runs an online multiplayer game with thousands of active players.

The application needs to:

- Track player scores.
- Display top players.
- Update rankings immediately.
- Control how many requests users can make.

**Problem:**

The application receives continuous score updates and requests from players.

Fetching and calculating rankings repeatedly from a traditional database can increase workload and response time.

**Solution:**

Use Amazon ElastiCache with Redis OSS or Valkey.

How it works:

1. Players participate in the game.
2. Their scores are updated in Redis.
3. Redis sorted sets maintain player rankings.
4. The application retrieves the top players.
5. The leaderboard is displayed in real time.

**Simple example:**

| Player | Score | Rank |
| ------ | ----- | ---- |
| Rahul  | 5000  | 2    |
| Amit   | 4500  | 3    |
| Priya  | 6000  | 1    |

Redis sorted sets can organize players based on their scores.

Example Redis command:

```
ZADD leaderboard 5000 Rahul
ZADD leaderboard 4500 Amit
ZADD leaderboard 6000 Priya
```

To retrieve the top players:

```
ZREVRANGE leaderboard 0 2 WITHSCORES
```

**Rate Limiting Example:**

Suppose an application allows each user to make only 100 requests per minute.

Redis counters can track the number of requests made by each user and help the application enforce this limit.

[Build a real-time gaming leaderboard with Amazon ElastiCache for Redis | AWS Database Blog](https://images.openai.com/static-rsc-4/r6aPpFZNYv4ynIjNBf856PzaHgEydoVm5iMVK-_K7r-5WOLp_gNOng3rXjV-cVFrLW_q0rXgV_1DFYFuwRIOneGXIusRbDcaOWtpePgSpb7RkZ6i7yJ2ryyjod4pqx0EY6MaSZPc63D9RnTZAbmZnOBWnrEF5Dm130HoidzCf4s?purpose=inline)

[aws.amazon.com](https://aws.amazon.com/blogs/database/building-a-real-time-gaming-leaderboard-with-amazon-elasticache-for-redis/?utm_source=chatgpt.com)

**Interview example:** ElastiCache can be used for real-time gaming leaderboards, counters, and rate limiting because Redis supports fast in-memory data operations.

## **6. HANDS-ON LAB – Demonstrate Cache Miss, Cache Hit and TTL Using Redis**

Practical demonstration

**Lab Objective:** Create an ElastiCache Redis-compatible cache, connect to it from EC2, and demonstrate how caching works using SET, GET, and TTL commands.

### **Lab Architecture**

**EC2 Instance**

Redis CLI Client

Private network connection • TCP 6379

**Amazon ElastiCache**

**Redis OSS / Valkey**

In-memory cache

### **Step 1: Launch an EC2 Instance**

1. Open AWS Management Console.
2. Search for EC2.
3. Click Launch Instance.
4. Enter the instance name:

```
elasticache-client
```

5. Select Ubuntu AMI.
6. Select an appropriate instance type.
7. Configure your VPC and subnet.
8. Create a security group allowing SSH (port 22) from your own IP.
9. Launch the instance.

**Important:** Use the same VPC for EC2 and ElastiCache.

### **Step 2: Create an ElastiCache Cache**

1. Open AWS Management Console.
2. Search for Amazon ElastiCache.
3. Open ElastiCache.
4. Select Caches.
5. Click Create cache.
6. Choose a Redis-compatible engine (Redis OSS or Valkey).
7. For this demonstration, choose a node-based cache if you want to practice with a traditional Redis endpoint.

Configure the cache:

| Setting            | Example value                   |
| ------------------ | ------------------------------- |
| Cache name         | `redis-training-cache`          |
| Engine             | Redis OSS or Valkey             |
| Deployment         | Node-based                      |
| Cluster mode       | Disabled                        |
| Node type          | Smallest suitable eligible type |
| Number of replicas | 0 for temporary basic lab       |
| VPC                | Same VPC as EC2                 |
| Port               | 6379                            |

Enable encryption in transit and configure authentication if required by the selected engine and configuration.

[Amazon EC2 and Amazon ElastiCache Integration Guide | by Subham Joshi | Jan, 2026 | Medium](https://images.openai.com/static-rsc-4/Vwsd7IYGe8Qa9KyBylItywSvLxaFWicOjxR64oYjYz34OcPORiaiwF_jax1LGNvN9dUBDn0SIcGmKaPtvL2etksesrN2nI7t_8hspjLVAvNiqzd0irnfJJ3Ft4NSSn-j4EEHyGvZz8XV74LLLgRIQ2kmt8GUbvFP--nBWa4XKuU?purpose=inline)

[medium.com](https://medium.com/%40shubhamrajjoshi69/amazon-ec2-and-amazon-elasticache-integration-guide-acb3f14195fa?utm_source=chatgpt.com)

### **Step 3: Configure Security Groups**

Open the ElastiCache security group.

Add this inbound rule:

| Type       | Port | Source             |
| ---------- | ---- | ------------------ |
| Custom TCP | 6379 | EC2 security group |

**Important:**

- Allow access only from the EC2 security group.
- Do not expose the cache publicly.
- Ensure the EC2 instance can communicate with the cache through the VPC network.

### **Step 4: Copy the ElastiCache Endpoint**

1. Open ElastiCache.
2. Select your cache.
3. Find the cache endpoint.
4. Copy the Primary Endpoint or appropriate node endpoint.

Example:

```
redis-training-cache.xxxxxx.aps1.cache.amazonaws.com
```

The actual endpoint will be provided by AWS.

### **Step 5: Connect to EC2 and Install Redis CLI**

Connect to your EC2 instance using SSH.

Update Ubuntu:

```
sudo apt update
```

Install Redis tools:

```
sudo apt install redis-tools -y
```

Verify installation:

```
redis-cli --version
```

### **Step 6: Connect to ElastiCache**

If encryption in transit is enabled, connect using TLS:

```
redis-cli -h <ELASTICACHE-ENDPOINT> -p 6379 --tls
```

If authentication is enabled, authenticate using the configured credentials or token.

For example, from the Redis CLI:

```
AUTH <username> <password>
```

For configurations using a token without a username, the authentication command differs according to the configured authentication method.

You should now be connected to the Redis-compatible cache.

[\[AWS Certificate\]-ElastiCache](https://images.openai.com/static-rsc-4/yDevfAWy5Lz-itDF9txvswCVGHP4nbIXOmVFDtYdeNCWZpS7cg69wvtgwOqGk5q9VkbsjdRct-w8PWaSswI7kVpWrzYpR8Ol8JEYO57x5nayLOB14pOAkRstVATSkAq6outU2o3DvF-zff1qOWL2NeW_op-Sy1SaszOEau9_oWs?purpose=inline)

[clarkshim.tistory.com](https://clarkshim.tistory.com/385?utm_source=chatgpt.com)

### **Step 7: Demonstrate Cache Miss**

First, check whether a product exists in the cache.

Execute:

```
GET product:101
```

Expected output:

```
(nil)
```

**Explanation:**

The requested product is not available in the cache.

This is called a **Cache Miss**.

In a real application, the application would now fetch the product information from its original database, such as Amazon RDS.

### **Step 8: Store Data in Redis**

Now store product information in the cache.

Execute:

```
SET product:101 "Laptop Price: 50000"
```

Expected output:

```
OK
```

The product information is now stored in Redis memory.

### **Step 9: Demonstrate Cache Hit**

Execute:

```
GET product:101
```

Expected output:

```
"Laptop Price: 50000"
```

**Explanation:**

The product information is available in the cache.

This is called a **Cache Hit**.

The application can retrieve this information directly from ElastiCache instead of querying the original database again.

### **Step 10: Demonstrate TTL (Time To Live)**

Now store product information with an expiration time of 60 seconds.

Execute:

```
SET product:102 "Mobile Price: 25000" EX 60
```

Expected output:

```
OK
```

Check the remaining expiration time:

```
TTL product:102
```

Example output:

```
58
```

The number represents the remaining seconds before expiration.

Now wait for approximately 60 seconds and execute:

```
GET product:102
```

Expected output:

```
(nil)
```

**Explanation:**

The cached product information automatically expired after 60 seconds.

This demonstrates how TTL helps remove old cached information automatically.

### **Step 11: Understand the Complete Cache Flow**

**Application requests product details**

**Check ElastiCache**

Cache Hit

**Data found**

Return data directly from cache

Cache Miss

**Data not found**

Fetch data from RDS

**Store data in cache with TTL**

**Return data to application**

Expected result

**Successfully connected EC2 to Amazon ElastiCache!**

- Created a Redis-compatible cache.
- Configured network access.
- Connected using Redis CLI.
- Demonstrated Cache Miss.
- Stored information using SET.
- Retrieved information using GET.
- Demonstrated Cache Hit.
- Configured TTL and automatic expiration.

**What this lab demonstrates:**

- How to create an ElastiCache cache.
- How to configure security groups.
- How to connect EC2 to ElastiCache.
- How to install Redis CLI.
- How Cache Miss and Cache Hit work.
- How SET and GET commands work.
- How TTL automatically expires cached data.

**Troubleshooting tip:** If the connection fails, check that the cache is available, the endpoint is correct, the EC2 and cache are in the same VPC, the security group allows TCP 6379 from EC2, and TLS/authentication settings match your connection command.

## **7. AMAZON ELASTICACHE – INTERVIEW Q&A**

### **Q1. What is Amazon ElastiCache?**

**Answer:** Amazon ElastiCache is a fully managed in-memory caching service provided by AWS. It stores frequently accessed data in memory to improve application performance and reduce database workload.

**Example:** An e-commerce website caches popular product details using Redis instead of repeatedly querying RDS.

### **Q2. Why do we use ElastiCache?**

**Answer:** We use ElastiCache to improve application response time, reduce database queries, and provide faster access to frequently requested information.

**Example:** Caching product prices so customers can retrieve them quickly.

### **Q3. Which engines are supported by Amazon ElastiCache?**

**Answer:** Amazon ElastiCache supports:

- Valkey
- Redis OSS
- Memcached

### **Q4. What is the difference between Redis and Memcached?**

**Answer:**

| Redis OSS / Valkey                   | Memcached                              |
| ------------------------------------ | -------------------------------------- |
| Supports multiple data structures    | Primarily simple key-value caching     |
| Supports replication                 | No built-in replication                |
| Supports sorted sets and lists       | Does not support sorted sets and lists |
| Supports advanced caching operations | Suitable for simple caching            |
| Supports replication-based failover  | No built-in automatic failover         |

**Example:** Use Redis for gaming leaderboards and Memcached for simple product information caching.

### **Q5. What is Cache Hit?**

**Answer:** Cache Hit occurs when the requested information is already available in the cache.

**Example:** A customer requests a laptop price, and the application retrieves it directly from Redis.

### **Q6. What is Cache Miss?**

**Answer:** Cache Miss occurs when the requested information is not available in the cache.

**Example:** A customer requests a product for the first time. The application retrieves it from RDS and stores it in Redis for future requests.

### **Q7. What is TTL in Redis?**

**Answer:** TTL stands for Time To Live. It defines how long a cached item should remain available before automatically expiring.

**Example:**

```
SET product:101 "Laptop" EX 300
```

The cached product information expires after 300 seconds.

### **Q8. What is a Node in ElastiCache?**

**Answer:** A node is an individual cache server that provides memory and processing capacity.

**Example:** An ElastiCache cluster contains a primary node and replica nodes.

### **Q9. What is a Cluster in ElastiCache?**

**Answer:** A cluster is a logical group of cache nodes that work together to provide caching services.

**Example:** An e-commerce company uses multiple cache nodes to handle high-volume product requests.

### **Q10. What is Replication in ElastiCache?**

**Answer:** Replication means maintaining copies of cached data across multiple nodes.

**Example:** A primary Redis node maintains a copy of its data on a replica node. If the primary fails, a replica can be promoted when automatic failover is configured.

### **Q11. What is the difference between Amazon RDS and ElastiCache?**

**Answer:**

| Amazon RDS                        | Amazon ElastiCache                     |
| --------------------------------- | -------------------------------------- |
| Relational database service       | In-memory caching service              |
| Stores permanent application data | Stores cached data                     |
| Supports SQL                      | Uses cache engine commands and APIs    |
| Used for primary database storage | Used to accelerate data access         |
| Examples: MySQL, PostgreSQL       | Examples: Redis OSS, Valkey, Memcached |

**Example:**

RDS stores original product information, while ElastiCache stores frequently accessed product information for faster retrieval.

### **Q12. Can ElastiCache reduce database load?**

**Answer:** Yes. ElastiCache stores frequently accessed information in memory, reducing repeated queries to the primary database.

**Example:** Instead of sending 1,000 repeated product requests to RDS, the application can serve many of those requests from Redis.

### **Q13. What happens if an ElastiCache node fails?**

**Answer:** If replication and automatic failover are configured for a supported Redis OSS or Valkey deployment, a replica can be promoted to primary.

Without appropriate replication, cached data may be lost.

**Example:** If the primary node fails, ElastiCache can promote an available replica.

### **Q14. What is the difference between ElastiCache and DynamoDB?**

**Answer:**

| ElastiCache                                   | DynamoDB                               |
| --------------------------------------------- | -------------------------------------- |
| In-memory caching service                     | NoSQL database                         |
| Mainly used to cache frequently accessed data | Used to store application data         |
| Extremely low-latency cache access            | Low-latency persistent database access |
| Cache entries may expire using TTL            | Items can expire using TTL             |
| Commonly works alongside another database     | Can serve as the primary database      |

**Example:**

- ElastiCache: Store frequently accessed product information temporarily.
- DynamoDB: Store shopping cart and user profile records.

### **Q15. How do you monitor Amazon ElastiCache?**

**Answer:** We use Amazon CloudWatch to monitor ElastiCache performance and health.

Important metrics include:

| Metric                        | Meaning                                |
| ----------------------------- | -------------------------------------- |
| CPUUtilization                | CPU usage of cache nodes               |
| DatabaseMemoryUsagePercentage | Memory usage percentage                |
| CacheHits                     | Number of successful cache lookups     |
| CacheMisses                   | Number of unsuccessful cache lookups   |
| CurrConnections               | Current client connections             |
| NetworkBytesIn                | Incoming network traffic               |
| NetworkBytesOut               | Outgoing network traffic               |
| Evictions                     | Number of items removed to free memory |

**Example:** If CacheMisses are increasing significantly, the application may not be finding enough requested data in the cache.

### **Q16. What is Cache Eviction?**

**Answer:** Cache eviction means removing cached items to free memory when the cache reaches its memory limits, according to the configured eviction policy.

**Example:** If Redis memory becomes full, an eviction policy such as LRU can remove less recently used keys.

### **Q17. Can we use ElastiCache with EC2 and Load Balancer?**

**Answer:** Yes. ElastiCache can work with EC2 instances behind an Application Load Balancer.

**Example:** Multiple EC2 instances use a shared Redis cache to retrieve product information and session data.

## **Quick Revision for Interviews**

| Topic                | Remember this                        |
| -------------------- | ------------------------------------ |
| What is ElastiCache? | Managed in-memory caching            |
| Redis OSS            | Advanced caching engine              |
| Valkey               | Redis-compatible open-source engine  |
| Memcached            | Simple key-value caching             |
| Node                 | Individual cache server              |
| Cluster              | Group of cache nodes                 |
| Replication          | Maintaining data copies              |
| TTL                  | Time To Live                         |
| Cache Hit            | Data found in cache                  |
| Cache Miss           | Data not found in cache              |
| SET                  | Store data                           |
| GET                  | Retrieve data                        |
| CloudWatch           | Monitor cache performance            |
| Port 6379            | Common Redis-compatible default port |
| Port 11211           | Common Memcached default port        |

## **Official AWS Documentation**

- [Amazon ElastiCache Documentation](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/?utm_source=chatgpt.com)
- [What is Amazon ElastiCache?](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.html?utm_source=chatgpt.com)
- [Redis OSS, Valkey and Memcached Comparison](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/SelectEngine.html?utm_source=chatgpt.com)
- [ElastiCache Components](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.Components.html?utm_source=chatgpt.com)
- [ElastiCache Replication](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/Replication.html?utm_source=chatgpt.com)

## **Important Lab Cleanup**

After completing the hands-on:

1. Open Amazon ElastiCache.
2. Select your `redis-training-cache`.
3. Delete the cache.
4. Wait for the deletion to complete.
5. Terminate the EC2 instance if it was created only for this lab.
6. Remove unused security groups if they are no longer required.

Cost awareness

Amazon ElastiCache can incur charges while cache resources are running, even when no application is using them. Delete unused caches after completing the lab.

## **One Important Interview Tip**

Remember these four concepts clearly:

- **Cache Hit:** Requested data is available in memory.
- **Cache Miss:** Requested data is not available in memory.
- **TTL:** Automatically expires cached information after a specified time.
- **Replication:** Maintains copies of cached data for availability and recovery.

**Understand this simple AWS database comparison:**

**Amazon RDS**

Relational database – SQL

Stores structured application data.

**Amazon DynamoDB**

NoSQL database

Stores key-value and document data.

**Amazon ElastiCache**

In-memory caching

Accelerates frequently accessed data.

**Interview-ready one-liner:** RDS stores relational data, DynamoDB stores NoSQL data, and ElastiCache makes frequently accessed data available faster through memory.
