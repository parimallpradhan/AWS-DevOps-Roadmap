<img width="99" height="99" alt="image" src="https://github.com/user-attachments/assets/e2837a7b-8b45-40ac-889d-4c4f90d0fea9" />

# **Amazon RDS – Relational Database Service | Database**

## **1. WHAT IS IT?**

**Amazon RDS (Relational Database Service)** is an AWS managed database service that allows us to create, operate, and manage relational databases in the cloud without managing the database server infrastructure manually.

In simple words:

Imagine you are running an e-commerce website. You need a database to store:

- Customer details
- Product information
- Order details
- Payment records

Normally, you would install database software such as MySQL on a server, configure it, manage backups, apply updates, and monitor its performance.

With Amazon RDS, AWS handles many database administration tasks, such as infrastructure provisioning, automated backups, and database maintenance.

You can focus on storing data and executing SQL queries instead of managing the database server.

**Database engines supported by Amazon RDS include:**

- MySQL
- PostgreSQL
- MariaDB
- Oracle
- Microsoft SQL Server
- IBM Db2

Amazon Aurora is also available as an AWS-managed relational database engine.

**Real-time example:**

An e-commerce company wants to store customer and order information.

Instead of installing MySQL manually on an EC2 instance:

1. The company creates a MySQL database using Amazon RDS.
2. It configures the database username and password.
3. Its application connects to the RDS database.
4. Customer and order information is stored in the database.
5. AWS manages the underlying database infrastructure and supported maintenance tasks.

[Creazione e connessione di un'istanza database MySQL - Amazon Relational Database Service](https://images.openai.com/static-rsc-4/wPPIUFhppB9ufDDbvP0BQEFxTW2ghXAJB1md88cZCGFWz1zMVR49dxfT-A96Buwi7OCZz8DigxODzHZtbBKLcNfES9oA76dYZEBeep_DT8LrhUs2eSouCWnVZy_y0wZD-Co0uH9F7Gg7L1kJk-NXAbqIsKBscimozPltk7Sur18?purpose=inline)

[docs.aws.amazon.com](https://docs.aws.amazon.com/it_it/AmazonRDS/latest/UserGuide/CHAP_GettingStarted.CreatingConnecting.MySQL.html?utm_source=chatgpt.com)

**Interview answer:**

"Amazon RDS is a managed relational database service provided by AWS. It supports database engines such as MySQL, PostgreSQL, MariaDB, Oracle, and SQL Server. AWS handles many administrative tasks, including infrastructure provisioning, automated backups, and maintenance, allowing us to focus on database operations and application development."

## **2. WHY DO WE USE IT?**

We use Amazon RDS for the following reasons:

| Reason            | Simple explanation                                                         |
| ----------------- | -------------------------------------------------------------------------- |
| Managed Database  | AWS manages the underlying database infrastructure.                        |
| Automated Backups | Automatically takes backups based on configured retention settings.        |
| High Availability | Multi-AZ deployments provide standby database infrastructure for failover. |
| Scalability       | Allows us to increase storage and compute capacity.                        |
| Security          | Supports encryption, network access control, and database authentication.  |
| Monitoring        | Integrates with Amazon CloudWatch for database monitoring.                 |
| Easy Maintenance  | Supports managed database patching and maintenance.                        |
| Read Replicas     | Helps distribute read queries across additional database instances.        |

**Real-time example:**

Imagine an online shopping company handles thousands of orders every day.

The company needs:

- A database that stores all orders.
- Automatic backups to protect important information.
- High availability if the primary database fails.
- Additional read capacity when customers access order history.

Amazon RDS provides features to help achieve these requirements without manually managing database servers.

## **3. WHEN TO USE RDS?**

Use Amazon RDS when:

1. You need a relational database to store structured information.
2. Your application uses SQL queries.
3. You need relationships between tables.
4. You need database transactions.
5. You want automated backups.
6. You need high availability using Multi-AZ deployments.
7. You want to avoid managing database infrastructure manually.

**Simple example:**

A college management system needs to maintain:

- Learner details
- Course information
- Examination marks
- Fee payments
- Attendance records

These details can be stored in a MySQL database using Amazon RDS.

Different tables can be connected using primary keys and foreign keys.

For example:

- `learners` table stores personal details.
- `courses` table stores course information.
- `marks` table stores examination results.
- `fees` table stores payment information.

SQL queries can retrieve information from multiple tables using JOIN operations.

## **4. KEY COMPONENTS**

Amazon RDS has five important components.

### **1. Database Engines**

A database engine is the software used to store, manage, and retrieve information from a database.

Amazon RDS supports multiple database engines.

**Examples:**

| Database Engine | Common usage                                     |
| --------------- | ------------------------------------------------ |
| MySQL           | Websites and e-commerce applications             |
| PostgreSQL      | Applications requiring advanced SQL capabilities |
| MariaDB         | Web applications and business databases          |
| Oracle          | Enterprise applications                          |
| SQL Server      | Microsoft-based business applications            |
| IBM Db2         | Enterprise database applications                 |

**Real-time example:**

An e-commerce company wants to store customer and order details. It chooses MySQL as its database engine and creates a MySQL RDS instance.

Think of a database engine as the software that manages your database.

### **2. Automated Backups**

Automated backups are backups automatically created by Amazon RDS to help recover your database if data is lost or accidentally deleted.

In simple words, it is like regularly taking a backup of your important files so that you can restore them when something goes wrong.

**Example:**

An e-commerce company stores thousands of customer orders in RDS.

One day, an employee accidentally deletes some important records.

Using automated backups and point-in-time recovery, the company can restore the database to an earlier point within its available backup retention period.

**Important points:**

- Automated backups can be enabled during database creation.
- You can configure a backup retention period.
- RDS supports point-in-time recovery.
- Automated backups are retained according to the configured retention period.

### **3. Multi-AZ Deployment**

Multi-AZ means deploying your database with a standby database in another Availability Zone to improve availability.

In simple words:

Imagine your primary database is running in Availability Zone 1.

If that Availability Zone experiences a failure, AWS can automatically fail over to the standby database in Availability Zone 2.

**Example:**

An online banking application uses an RDS database.

```
         Application
              |
              v
       Primary Database
          (AZ-1)
              |
       Synchronous
       Replication
              |
              v
        Standby Database
           (AZ-2)
```

If the primary database becomes unavailable, RDS performs a failover to the standby database.

**Important interview point:**

Multi-AZ is mainly used for high availability and disaster recovery within a Region. A standby instance is not normally used to serve read traffic.

### **4. Read Replicas**

A Read Replica is an additional database instance that receives replicated data from the primary database and helps handle read-only queries.

In simple words:

Imagine your e-commerce website has thousands of customers checking product details and order history.

If every read request goes to the primary database, it can increase the database workload.

You can create a Read Replica and send read queries to it.

**Example:**

```
             Application
                  |
          -----------------
          |               |
          v               v
    Primary DB        Read Replica
     (Write)             (Read)
          |               ^
          |               |
          ---- Replication
```

- Primary DB: Handles INSERT, UPDATE and DELETE operations.
- Read Replica: Handles SELECT queries.

**Important interview point:**

Read Replicas help scale read-heavy workloads. Replication is generally asynchronous, so data on a replica may lag behind the primary database.

### **5. Parameter Groups**

A Parameter Group is used to configure database engine settings.

In simple words, it is like a settings file that controls how your database behaves.

**Example:**

A company wants to configure database settings such as:

- Maximum database connections
- Connection timeout
- Memory-related settings
- Logging configuration

It can use an RDS Parameter Group to manage supported database parameters.

Think of it like the configuration settings of a software application.

[High Availability vs Fault Tolerance vs Disaster Recovery – Explained with an Analogy](https://images.openai.com/static-rsc-4/MYb4WyCNELRiok47BZ5UOq0y7KNJmNWl15BLhuc-xuIi5k4RBI4aRfKnwq7PnZ-RZCLRJDeHdPIE6HsZsBlath1557Ap-fGrveDstty-ngKnr-L1vWyjYOe66VpSyhfHDLP9rFZ1Xe3613xdyzEhtTQyzMlW8QhDMDRFwqwxrhY?purpose=inline)

[freecodecamp.org](https://www.freecodecamp.org/news/high-availability-fault-tolerance-and-disaster-recovery-explained/?utm_source=chatgpt.com)

## **5. AMAZON RDS – 3 USE CASES**

### **Use Case 1: College Management System**

**Scenario:**

A college wants to maintain learner details, examination marks, course information, and fee payments.

**Problem:**

The college needs a structured database where different records are connected and can be retrieved using SQL queries.

**Solution:**

Use Amazon RDS with MySQL.

How it works:

1. Create a MySQL RDS instance.
2. Create a database named `college_management`.
3. Create tables for learners, courses, marks, and fees.
4. Insert records into the tables.
5. Use SQL JOIN queries to retrieve related information.
6. Enable automated backups to protect database information.

**Simple example:**

```
CREATE TABLE learners (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    course VARCHAR(100)
);

INSERT INTO learners
VALUES (1, 'Rahul', 'AWS Cloud');
```

To retrieve information:

```
SELECT * FROM learners;
```

[Er Diagram For University Management System In Dbms How To D](https://images.openai.com/static-rsc-4/CVPyR_s_3RTMf4AjWTzWzx47u1iG7jmALsujqfWZpuDseMX089Xzrwo-PoE4hrm2MqUDhWGz9_bsmmAgAWFnhgQwKMVoOTNgopzRRYxCyzU63LHrkKpXLVaeu3vdOtosNuvtfTz1FEtHy7IaBUeoYOfZojxkdxp-DVwZy0R7zrQ?purpose=inline)

[manualgalaretaa7f.z21.web.core.windows.net](https://manualgalaretaa7f.z21.web.core.windows.net/er-diagram-for-university-management-system-in-dbms.html?utm_source=chatgpt.com)

### **Use Case 2: Orders and Customers**

**Scenario:**

An e-commerce company sells products online and receives thousands of orders.

**Problem:**

The company needs to maintain customer information and order records accurately.

**Solution:**

Use Amazon RDS with MySQL or PostgreSQL.

How it works:

1. Create an RDS database.
2. Create a `customers` table.
3. Create an `orders` table.
4. Connect both tables using a customer ID.
5. Store customer and order information.
6. Enable automated backups.

**Simple example:**

Customers table:

| Customer ID | Name  |
| ----------- | ----- |
| 101         | Rahul |
| 102         | Amit  |

Orders table:

| Order ID | Customer ID | Amount |
| -------- | ----------- | ------ |
| 501      | 101         | ₹2,000 |
| 502      | 102         | ₹3,000 |

Using SQL JOIN:

```
SELECT
    customers.name,
    orders.amount
FROM customers
JOIN orders
ON customers.id = orders.customer_id;
```

This retrieves customer names along with their order amounts.

[SQL vs NoSQL Databases: Architecture, Trade-offs](https://images.openai.com/static-rsc-4/67CJMm7vhajL6gKJftkaPg85rhjb_lKbS_mgXzgehPWjt0gTrmxnsagM4GjfVVDSatcJhc-xb8KsjKrTZWdF5V4JO6bOoe7NMMLz4YK_mvYdX67wudY10aWrqCOQXBcLuDKk5d6vJs9as3KTJXV9IMKBMUORpEaKEZoF2XhVifU?purpose=inline)

[cloudrps.com](https://cloudrps.com/blog/sql-vs-nosql-databases/?utm_source=chatgpt.com)

### **Use Case 3: Reporting Using Read Replicas**

**Scenario:**

An e-commerce company has a large database containing millions of order records.

The management team frequently runs reports to check:

- Total sales
- Monthly revenue
- Popular products
- Customer purchase history

**Problem:**

Heavy reporting queries can increase the workload on the primary database, which also handles application transactions.

**Solution:**

Create an RDS Read Replica.

How it works:

1. Primary RDS database handles application read and write operations.
2. Create a Read Replica.
3. Data is replicated from the primary database.
4. Send reporting and read-only queries to the replica.
5. The primary database can focus on transactional operations.

[AWS RDS Replication Types Introduction - KodeKloud](https://images.openai.com/static-rsc-4/6iEyu7HGht5oaJcblsqq5twKz1aeT5Ytlm1mqXTnp9EfI1cxLTcbs8NpRI861yErhWnlAhXiZJqZUyaSd24a1jtm_gjmXvyn-QGf7BGw-9hbeP825RQCu_y9gZKeBFiVt37_hrCIbkPqEMfsVlRWrzwd1WX9s7DwWg9Z05_VDJ8?purpose=inline)

[notes.kodekloud.com](https://notes.kodekloud.com/docs/AWS-Certified-SysOps-Administrator-Associate/Domain-2-Reliability-and-BCP/AWS-RDS-Replication-Types-Introduction/page?utm_source=chatgpt.com)

**Simple example:**

- Primary DB: Customer registration and order placement.
- Read Replica: Monthly sales reports and order history reports.

**Important:** Read Replicas improve read scalability, but they are not a replacement for automated backups or Multi-AZ high availability.

## **6. HANDS-ON LAB – Create MySQL RDS and Connect from EC2**

Practical demonstration

**Lab Objective:** Create a MySQL database using Amazon RDS and connect to it from an EC2 instance using the MySQL client.

### **Lab Architecture**

**EC2 Instance**

Ubuntu • MySQL Client

Private network connection • TCP 3306

**Amazon RDS**

**MySQL Database**

Managed relational database

Both resources are in the same VPC

### **Step 1: Launch an EC2 instance**

1. Open AWS Management Console.
2. Search for EC2.
3. Click Launch Instance.
4. Enter the instance name:

```
rds-client-server
```

5. Select Ubuntu AMI.
6. Select an appropriate instance type.
7. Select or create a key pair.
8. Configure the VPC and subnet.
9. Create a security group allowing SSH (port 22) from your own IP.
10. Launch the instance.

**Important:** Keep EC2 and RDS in the same VPC for this lab.

### **Step 2: Create an RDS MySQL database**

1. Open AWS Management Console.
2. Search for Amazon RDS.
3. Select Databases.
4. Click Create database.
5. Choose Standard create.
6. Select MySQL as the database engine.
7. Select an appropriate engine version.

Configure the database:

| Setting                | Example value                    |
| ---------------------- | -------------------------------- |
| DB instance identifier | `mysql-training-db`              |
| Master username        | `admin`                          |
| Master password        | Set a strong password            |
| DB instance class      | Smallest suitable eligible class |
| Storage                | 20 GiB                           |
| Availability           | Single-AZ for this temporary lab |
| Initial database name  | `trainingdb`                     |

[Creating a MySQL RDS single-AZ database instance. | by DJ. KONE | Medium](https://images.openai.com/static-rsc-4/oi_G6qLeyabvOnGcOImyiK1SQI1w5Vmp2KhiG9UbAgALL8IldzbwFXy78pLJVCFf8SK-n-0a2YiQxYZppIE-T5E_YEb0wTqOe2idrNVxexAhh0alcKiJ8bM7tfGpAaIHVAhdb26rhnXHNQxTm0DSoYQ4MgzUk3Ucp4Z2XqJ7J_k?purpose=inline)

[medium.com](https://medium.com/%40djakkone/creating-a-mysql-rds-single-az-database-instance-e747b6145d99?utm_source=chatgpt.com)

### **Step 3: Configure Connectivity**

Under Connectivity:

1. Select the same VPC used by EC2.
2. Select an appropriate DB subnet group.
3. Select **Public access: No**.
4. Create or select an RDS security group.
5. Configure the database port:

```
3306
```

6\. Complete database creation.

**Important security configuration:**

Open the RDS security group and add this inbound rule:

| Type         | Port | Source             |
| ------------ | ---- | ------------------ |
| MySQL/Aurora | 3306 | EC2 security group |

Do not use `0.0.0.0/0` as the database inbound source.

[Security best practices for Amazon RDS for MySQL and MariaDB instances | AWS Database Blog](https://images.openai.com/static-rsc-4/V6hr5BaPf3cMOQgW9COTtm3MrTNiUHO5FlL-BoR0N_DOS1IehSqPvFRW0abnubAyjDBw2xTl8a59b26fhii_SiAL-9WfMlKjfIsOfq3LjDJGUvF9hzbo5k6xDiFkd6j4pZv4RZOXkL6ywoNbA6TiRtjfKKmlu7wA3sUY5MVjR2k?purpose=inline)

[aws.amazon.com](https://aws.amazon.com/blogs/database/security-best-practices-for-amazon-rds-for-mysql-and-mariadb-instances/?utm_source=chatgpt.com)

### **Step 4: Copy the RDS Endpoint**

1. Open RDS.
2. Select Databases.
3. Click `mysql-training-db`.
4. Find Connectivity & security.
5. Copy the Endpoint.

Example:

```
mysql-training-db.abc123.ap-south-1.rds.amazonaws.com
```

This endpoint is used by applications to connect to the database.

### **Step 5: Connect to EC2**

Connect to your EC2 instance using SSH.

Update the Ubuntu packages:

```
sudo apt update
```

Install the MySQL client:

```
sudo apt install mysql-client -y
```

Verify installation:

```
mysql --version
```

### **Step 6: Connect to RDS from EC2**

Run:

```
mysql -h <RDS-ENDPOINT> -P 3306 -u admin -p
```

Replace the endpoint with your actual RDS endpoint.

Example:

```
mysql -h mysql-training-db.abc123.ap-south-1.rds.amazonaws.com -P 3306 -u admin -p
```

Enter the database password when prompted.

[Hands-On Guide: Setting Up Amazon RDS MySQL and Querying It with Python | by Rajat Arora | Medium](https://images.openai.com/static-rsc-4/9oYCIzMgbxm4wtMLoN-0qojD-SP01V-dBqy-q2RhieV7E89tH-1JHlvzynEPcgtujHZw2r8-IxP9mpuaWUKUetFRK9r9BovyWhTMC5SERgGWy52I2BjQP6aCeTRKqUqCF0nSpDgtNFuA85nGRJydCBSgX-IKwZh5ngPoQRl5viM?purpose=inline)

[rajat-aroramail.medium.com](https://rajat-aroramail.medium.com/hands-on-guide-setting-up-amazon-rds-mysql-and-querying-it-with-python-ff6b395db7f8?utm_source=chatgpt.com)

### **Step 7: Create a Database and Table**

After connecting successfully, execute:

Create a database:

```
CREATE DATABASE companydb;
```

Select the database:

```
USE companydb;
```

Create a table:

```
CREATE TABLE employees (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    department VARCHAR(100),
    salary INT
);
```

Insert records:

```
INSERT INTO employees
VALUES
(1, 'Rahul', 'IT', 40000),
(2, 'Amit', 'HR', 35000),
(3, 'Priya', 'Finance', 45000);
```

Retrieve records:

```
SELECT * FROM employees;
```

Expected output:

| id | name  | department | salary |
| -- | ----- | ---------- | ------ |
| 1  | Rahul | IT         | 40000  |
| 2  | Amit  | HR         | 35000  |
| 3  | Priya | Finance    | 45000  |

Expected result

**Successfully connected EC2 to Amazon RDS MySQL!**

- EC2 is acting as the database client.
- RDS is hosting the MySQL database.
- Database and table creation is successful.
- SQL queries are executed through the EC2 terminal.

### **Step 8: Understand the connection flow**

```
EC2 Instance
     |
     | MySQL Client
     |
     | TCP Port 3306
     |
     v
RDS Endpoint
     |
     v
MySQL Database
     |
     v
companydb
     |
     v
employees table
```

**What this lab demonstrates:**

- How to create a MySQL RDS instance.
- How to configure database security groups.
- How to install a MySQL client on EC2.
- How to connect EC2 to RDS.
- How to create databases and tables.
- How to execute SQL queries.

**Troubleshooting tip:** If the connection fails, check that RDS is Available, both resources use the same VPC, the RDS security group allows port 3306 from the EC2 security group, and the EC2 subnet has network connectivity to the RDS subnet.

## **7. AMAZON RDS – INTERVIEW Q&A**

### **Q1. What is Amazon RDS?**

**Answer:** Amazon RDS is a managed relational database service provided by AWS. It allows us to create and manage databases without manually managing the underlying database infrastructure.

**Example:** Creating a MySQL database in AWS to store customer and order information.

### **Q2. Which database engines are supported by Amazon RDS?**

**Answer:** Amazon RDS supports:

- MySQL
- PostgreSQL
- MariaDB
- Oracle
- Microsoft SQL Server
- IBM Db2

It also provides Amazon Aurora as a managed relational database engine.

### **Q3. What is the difference between RDS and a database installed on EC2?**

**Answer:**

| RDS                                   | Database on EC2                 |
| ------------------------------------- | ------------------------------- |
| Managed database service              | Self-managed database           |
| AWS handles infrastructure management | You manage the server           |
| Supports automated backups            | You configure backups           |
| Supports managed Multi-AZ deployments | You configure high availability |
| Less administrative work              | More administrative work        |

**Example:** Instead of installing MySQL manually on EC2, we can create a MySQL RDS instance.

### **Q4. What is Multi-AZ in RDS?**

**Answer:** Multi-AZ provides high availability by maintaining a standby database in another Availability Zone.

If the primary database fails, RDS can automatically fail over to the standby database.

**Example:** Primary database runs in AZ-1, and standby database runs in AZ-2.

### **Q5. What is a Read Replica?**

**Answer:** A Read Replica is an additional database instance that receives replicated data from the primary database and handles read-only queries.

**Example:** The primary database handles order placement, while the Read Replica handles sales reports.

### **Q6. What is the difference between Multi-AZ and Read Replica?**

**Answer:**

| Multi-AZ                                                                  | Read Replica                             |
| ------------------------------------------------------------------------- | ---------------------------------------- |
| Mainly used for high availability                                         | Mainly used for read scalability         |
| Maintains standby infrastructure                                          | Provides an additional readable database |
| Supports automatic failover                                               | Can be promoted to a standalone database |
| Standby generally doesn't serve read traffic                              | Handles read queries                     |
| Uses synchronous replication for typical Multi-AZ DB instance deployments | Generally uses asynchronous replication  |

### **Q7. What are Automated Backups in RDS?**

**Answer:** Automated backups are automatically created backups that help restore the database to a previous point in time.

**Example:** If someone accidentally deletes important database records, the company can restore the database using point-in-time recovery.

### **Q8. What is an RDS Endpoint?**

**Answer:** An RDS endpoint is the DNS address used by applications to connect to an RDS database.

**Example:**

```
mysql-training-db.abc123.ap-south-1.rds.amazonaws.com
```

Applications use this endpoint instead of connecting directly to the database server IP address.

### **Q9. Can we connect EC2 to RDS?**

**Answer:** Yes. An EC2 instance can connect to RDS using the database endpoint, username, password, and database port.

**Example:** An EC2-hosted application connects to MySQL RDS using port 3306.

### **Q10. What is a Parameter Group in RDS?**

**Answer:** A Parameter Group is used to manage database engine configuration settings.

**Example:** Configuring maximum database connections and supported timeout settings.

### **Q11. How do you secure an RDS database?**

**Answer:** We can secure RDS using:

- Security Groups
- Private subnet deployment
- Encryption at rest using AWS KMS
- Database authentication
- IAM database authentication where supported
- SSL/TLS connections
- Automated backups

**Example:** Allow only the application EC2 security group to access MySQL on port 3306.

### **Q12. How do you monitor Amazon RDS?**

**Answer:** We use Amazon CloudWatch to monitor database performance and health.

Important metrics include:

| Metric              | Meaning                        |
| ------------------- | ------------------------------ |
| CPUUtilization      | Database CPU usage             |
| DatabaseConnections | Number of database connections |
| FreeStorageSpace    | Available database storage     |
| FreeableMemory      | Available memory               |
| ReadIOPS            | Read operations per second     |
| WriteIOPS           | Write operations per second    |
| ReadLatency         | Read operation latency         |
| WriteLatency        | Write operation latency        |

### **Q13. Can we increase RDS storage?**

**Answer:** Yes. RDS supports storage scaling, including storage autoscaling for supported configurations.

**Example:** If a database initially has 20 GB storage and its data grows, we can increase the allocated storage.

### **Q14. What happens if the RDS primary database fails?**

**Answer:** In a Multi-AZ deployment, Amazon RDS can automatically fail over to the standby database.

**Example:** If the primary database in AZ-1 becomes unavailable, RDS can switch to the standby database in AZ-2.

## **Quick Revision for Interviews**

| Topic             | Remember this                   |
| ----------------- | ------------------------------- |
| What is RDS?      | Managed relational database     |
| Database Engine   | MySQL, PostgreSQL, Oracle, etc. |
| Automated Backups | Automatic database backups      |
| Multi-AZ          | High availability and failover  |
| Read Replica      | Read scalability                |
| Parameter Group   | Database configuration settings |
| Endpoint          | Database connection address     |
| Port 3306         | Default MySQL port              |
| Port 5432         | Default PostgreSQL port         |
| CloudWatch        | Database monitoring             |
| KMS               | Encryption key management       |

## **Official AWS Documentation**

- [Amazon RDS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html?utm_source=chatgpt.com)
- [Creating an RDS Database](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_CreateDBInstance.html?utm_source=chatgpt.com)
- [Connecting to an RDS Database](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ConnectToInstance.html?utm_source=chatgpt.com)
- [Multi-AZ Deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_MultiAZ.html?utm_source=chatgpt.com)
- [Working with Read Replicas](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.html?utm_source=chatgpt.com)

## **Important Lab Cleanup**

After completing the hands-on:

1. Delete the RDS database.
2. If prompted, decide whether a final snapshot is required. For a temporary lab, you can skip it if the data is no longer needed.
3. Terminate the EC2 instance.
4. Delete unused security groups and other lab resources.

Cost awareness

Amazon RDS can incur charges while the database is running, even when no queries are being executed. Delete unused database instances after the lab.

**One important interview tip:** Remember the difference between these three RDS features:

- **Automated Backups:** Recover lost data.
- **Multi-AZ:** Improve database availability.
- **Read Replicas:** Improve read performance and scalability.

If you understand these three concepts clearly, you can answer many commonly asked Amazon RDS interview questions.

