<img width="99" height="99" alt="image" src="https://github.com/user-attachments/assets/a28151b3-b738-439e-b58b-ea3f4149cfb4" />


# **Amazon DynamoDB – Managed NoSQL Database | Database**

**Simple Explanation + Real-Time Examples + Hands-on Lab + Interview Q&A**

## **1. WHAT IS IT?**

**Amazon DynamoDB** is a fully managed, serverless NoSQL database service provided by AWS. It stores data in key-value and document formats and delivers fast, predictable performance at scale.

In simple words:

Imagine you are running an e-commerce website. Thousands of customers are adding products to their shopping carts at the same time.

You need a database that can:

- Store shopping cart information.
- Retrieve customer data quickly.
- Handle thousands or millions of requests.
- Automatically scale as traffic increases.

If you use a traditional relational database, you generally work with tables, rows, columns, and SQL queries.

DynamoDB works differently. It stores data as items with attributes and retrieves information using keys.

**Real-time example:**

An e-commerce company wants to store shopping cart information.

For example:

| User ID | Product  | Quantity |
| ------- | -------- | -------- |
| U101    | Laptop   | 1        |
| U101    | Mouse    | 2        |
| U102    | Keyboard | 1        |

DynamoDB can store this information and retrieve a particular customer's cart using the user's key.

You don't need to manage database servers, operating systems, or database software. AWS manages the underlying infrastructure.

**Key characteristics:**

- Fully managed database.
- Serverless architecture.
- NoSQL key-value and document database.
- Fast performance, typically in single-digit milliseconds for supported operations.
- Automatically scales with demand.
- Supports flexible data structures.
- Provides high availability across multiple Availability Zones within a Region.



**Interview answer:**

"Amazon DynamoDB is a fully managed, serverless NoSQL database service provided by AWS. It supports key-value and document data models, provides low-latency performance, and automatically scales to handle high-volume application traffic."

## **2. WHY DO WE USE IT?**

We use Amazon DynamoDB for the following reasons:

| Reason               | Simple explanation                                              |
| -------------------- | --------------------------------------------------------------- |
| Serverless           | No need to manage database servers.                             |
| Automatic Scaling    | Handles changing application traffic.                           |
| Fast Performance     | Provides low-latency data access.                               |
| High Availability    | Stores data across multiple Availability Zones within a Region. |
| Flexible Schema      | Different items can have different attributes.                  |
| High Traffic Support | Handles large numbers of read and write requests.               |
| Security             | Supports IAM permissions and encryption at rest.                |
| Managed Service      | AWS handles infrastructure management and maintenance.          |

**Real-time example:**

Imagine a shopping application during a festival sale.

Normally, 1,000 customers use the application, but during the sale, 100,000 customers access it.

The application needs to:

- Save shopping cart information.
- Update product quantities.
- Retrieve customer profiles.
- Store user sessions.

With DynamoDB:

- Applications can read and write data quickly.
- On-demand capacity automatically accommodates changing traffic within service quotas and configured limits.
- You don't need to manage database servers.
- You pay based on the requests and storage used under the selected pricing model.

## **3. WHEN TO USE DYNAMODB?**

Use Amazon DynamoDB when:

1. Your application needs very fast data access.
2. You expect high-volume read and write requests.
3. Your data structure changes frequently.
4. You don't need complex SQL JOIN operations.
5. You want a serverless database.
6. You need to store shopping carts, sessions, or user profiles.
7. Your application requires automatic scaling.

**Simple example:**

A gaming application stores player information:

- Player ID
- Player Name
- Game Level
- Score
- Achievements

Every time a player completes a game, the application updates their score.

DynamoDB can store and retrieve player information using the player's ID.

**Important:** DynamoDB is not a replacement for every relational database. If your application requires complex relationships, joins, and relational transactions, Amazon RDS may be more appropriate.

## **4. KEY COMPONENTS**

Amazon DynamoDB has six important components.

### **1. Tables**

A table is a collection of related data.

In simple words, a table is like a container where you store information.

**Example:**

An e-commerce company creates a DynamoDB table named:

```
ShoppingCart
```

This table stores customers' shopping cart information.

Other examples:

- Customers
- Orders
- Products
- UserSessions

### **2. Items**

An item is an individual record stored inside a DynamoDB table.

In a relational database, we generally call it a row.

**Example:**

Inside the `ShoppingCart` table:

```
{
  "UserID": "U101",
  "Product": "Laptop",
  "Quantity": 1
}
```

This complete record is called an item.

A table can contain millions of items.

### **3. Attributes**

Attributes are individual pieces of information stored inside an item.

In a relational database, they are similar to columns.

**Example:**

```
{
  "UserID": "U101",
  "Product": "Laptop",
  "Quantity": 1,
  "Price": 55000
}
```

Here:

- UserID is an attribute.
- Product is an attribute.
- Quantity is an attribute.
- Price is an attribute.

**Important:** DynamoDB is schema-flexible. Items in the same table can have different non-key attributes, but they must follow the table's primary-key requirements.

### **4. Partition Key**

A partition key is the primary key attribute used by DynamoDB to determine how data is distributed and located.

In simple words, it helps DynamoDB identify where a particular item belongs.

**Example:**

Suppose you create a table named `Customers`.

Partition Key:

```
CustomerID
```

Example records:

| CustomerID | Name  | City   |
| ---------- | ----- | ------ |
| C101       | Rahul | Pune   |
| C102       | Amit  | Mumbai |
| C103       | Priya | Delhi  |

Here, `CustomerID` is the partition key.

When you search using `CustomerID = C101`, DynamoDB can retrieve Rahul's record.

### **5. Sort Key**

A sort key is an optional second part of a composite primary key.

It allows multiple related items to share the same partition key and be organized by another attribute.

**Example:**

An e-commerce company wants to store multiple orders for each customer.

Partition Key:

```
CustomerID
```

Sort Key:

```
OrderID
```

Example:

| CustomerID | OrderID | Amount |
| ---------- | ------- | ------ |
| C101       | O101    | 2000   |
| C101       | O102    | 3500   |
| C102       | O103    | 1500   |

Here:

- CustomerID identifies the customer.
- OrderID distinguishes each order.

You can retrieve all orders belonging to customer C101 using a Query operation.

**Interview point:** A DynamoDB table can have a simple primary key (partition key only) or a composite primary key (partition key + sort key).

### **6. On-Demand Capacity**

On-demand capacity is a billing and capacity mode where DynamoDB automatically manages read and write capacity based on application traffic.

In simple words:

Imagine your application normally receives 100 requests per minute, but suddenly receives 10,000 requests per minute.

With on-demand capacity, DynamoDB automatically adjusts to changing traffic within its service limits, without requiring you to manually provision read and write capacity units.

**Example:**

An online shopping application receives:

- Normal days: 1,000 requests.
- Festival sale: 100,000 requests.
- After the sale: 2,000 requests.

On-demand capacity is useful when traffic is unpredictable.

**Important:** On-demand does not mean unlimited traffic. DynamoDB has service quotas and throughput limits.



## **5. DYNAMODB – 3 USE CASES**

### **Use Case 1: Shopping Cart Storage**

**Scenario:**

An e-commerce company allows customers to add multiple products to their shopping carts.

**Problem:**

Thousands of customers add, update, and remove products simultaneously. The application needs fast access to shopping cart information.

**Solution:**

Use Amazon DynamoDB to store shopping cart details.

How it works:

1. A customer logs into the shopping application.
2. The application identifies the customer using UserID.
3. The customer adds products to the shopping cart.
4. DynamoDB stores the cart information.
5. When the customer opens the cart again, the application retrieves the saved products.
6. The customer can update or remove products.

**Simple example:**

| UserID | Product  | Quantity |
| ------ | -------- | -------- |
| U101   | Laptop   | 1        |
| U101   | Mouse    | 2        |
| U102   | Keyboard | 1        |

DynamoDB can retrieve the shopping cart information using the customer's key.



**Interview example:** An e-commerce company uses DynamoDB to store shopping cart information because it needs fast read and write operations with scalable capacity.

### **Use Case 2: Session and Profile Data**

**Scenario:**

A company runs a website where thousands of users log in simultaneously.

**Problem:**

The application needs to store:

- User login sessions.
- User profile information.
- Login timestamps.
- User preferences.

The application needs to retrieve this information quickly whenever users access the website.

**Solution:**

Use DynamoDB to store session and profile information.

How it works:

1. A user logs into the application.
2. The application generates a unique session ID.
3. The session information is stored in DynamoDB.
4. When the user makes another request, the application checks the session ID.
5. DynamoDB retrieves the session information.
6. The application verifies the session and continues processing the request.

**Simple example:**

| SessionID | UserID | Status  |
| --------- | ------ | ------- |
| S101      | U101   | Active  |
| S102      | U102   | Active  |
| S103      | U103   | Expired |

**Real-time example:** An online banking application can use DynamoDB to store session information so that authenticated users can access their application efficiently.



### **Use Case 3: IoT and Gaming Scores**

**Scenario:**

A gaming company operates an online multiplayer game with millions of players.

Every time a player completes a game, their score is updated.

**Problem:**

The application receives a huge number of read and write requests.

It needs a database that can handle high-volume traffic with low latency.

**Solution:**

Use Amazon DynamoDB to store player scores and gaming information.

How it works:

1. Players participate in the game.
2. The game application generates scores.
3. Scores are sent to DynamoDB.
4. DynamoDB stores the player information.
5. The application retrieves player scores.
6. The gaming application displays the leaderboard.

**Simple example:**

| PlayerID | PlayerName | Score |
| -------- | ---------- | ----- |
| P101     | Rahul      | 5000  |
| P102     | Amit       | 4500  |
| P103     | Priya      | 6000  |

The gaming application can update scores whenever players complete a game.


**Interview example:** DynamoDB is useful for IoT applications and gaming platforms because it can handle large volumes of read and write requests with low latency.

## **6. HANDS-ON LAB – Create a DynamoDB Table and Perform CRUD Operations**

Practical demonstration

**Lab Objective:** Create a DynamoDB table with a partition key, insert records, retrieve records, update records, and delete records.

### **Lab Architecture**

**Application / User**

Sends database requests

**Amazon DynamoDB**

Serverless NoSQL Database

**Employees Table**

Partition Key: EmployeeID

Attributes: Name, Department, Salary

### **Step 1: Open DynamoDB**

1. Open AWS Management Console.
2. Search for **DynamoDB**.
3. Open Amazon DynamoDB.
4. Select Tables from the left navigation menu.
5. Click Create table.

### **Step 2: Create a DynamoDB Table**

Configure the following details:

| Setting            | Value                     |
| ------------------ | ------------------------- |
| Table name         | `Employees`               |
| Partition key      | `EmployeeID`              |
| Partition key type | String                    |
| Sort key           | Not required for this lab |
| Table settings     | Default settings          |
| Capacity mode      | On-demand                 |

Click **Create table**.



### **Step 3: Insert Items into the Table**

1. Open the `Employees` table.
2. Select Explore table items.
3. Click Create item.
4. Add the following attributes.

First record:

```
{
  "EmployeeID": "E101",
  "Name": "Rahul",
  "Department": "IT",
  "Salary": 40000
}
```

Click Create item.

Create another record:

```
{
  "EmployeeID": "E102",
  "Name": "Amit",
  "Department": "HR",
  "Salary": 35000
}
```

Create one more record:

```
{
  "EmployeeID": "E103",
  "Name": "Priya",
  "Department": "Finance",
  "Salary": 45000
}
```



### **Step 4: Read / Retrieve Items**

Now retrieve the records from the table.

1. Open Explore table items.
2. Select Scan.
3. Click Run.

You should see all three employee records.

Example output:

| EmployeeID | Name  | Department | Salary |
| ---------- | ----- | ---------- | ------ |
| E101       | Rahul | IT         | 40000  |
| E102       | Amit  | HR         | 35000  |
| E103       | Priya | Finance    | 45000  |

**Explain:**

Scan reads items across the table. For a specific employee, use Query or Get item with the partition key rather than scanning the entire table.

### **Step 5: Update an Item**

Suppose Rahul's salary increases from 40,000 to 50,000.

1. Select the record with EmployeeID `E101`.
2. Choose Edit item.
3. Change Salary to `50000`.
4. Save the changes.

Updated record:

```
{
  "EmployeeID": "E101",
  "Name": "Rahul",
  "Department": "IT",
  "Salary": 50000
}
```

### **Step 6: Delete an Item**

Suppose Amit leaves the company.

1. Select the record with EmployeeID `E102`.
2. Choose Delete item.
3. Confirm deletion.

The record will be removed from the table.

### **Step 7: Verify the Final Records**

Run Scan again.

Expected output:

| EmployeeID | Name  | Department | Salary |
| ---------- | ----- | ---------- | ------ |
| E101       | Rahul | IT         | 50000  |
| E103       | Priya | Finance    | 45000  |

Expected result

**Successfully created and managed a DynamoDB table!**

- Created an Employees table.
- Configured EmployeeID as the partition key.
- Inserted employee records.
- Retrieved records using Scan.
- Updated an employee's salary.
- Deleted an employee record.

### **What is CRUD?**

CRUD represents four basic database operations:

| Operation | Meaning              | DynamoDB example       |
| --------- | -------------------- | ---------------------- |
| Create    | Insert new data      | PutItem                |
| Read      | Retrieve data        | GetItem / Query / Scan |
| Update    | Modify existing data | UpdateItem             |
| Delete    | Remove data          | DeleteItem             |

**What this lab demonstrates:**

- How to create a DynamoDB table.
- How to configure a partition key.
- How to insert items.
- How to retrieve items.
- How to update items.
- How to delete items.
- How to understand basic NoSQL operations.

## **7. AMAZON DYNAMODB – INTERVIEW Q&A**

### **Q1. What is Amazon DynamoDB?**

**Answer:** Amazon DynamoDB is a fully managed, serverless NoSQL database service provided by AWS. It stores data in key-value and document formats and provides low-latency performance.

**Example:** Storing shopping cart information for an e-commerce application.

### **Q2. What is the difference between SQL and NoSQL databases?**

**Answer:**

| SQL Database                     | NoSQL Database                                |
| -------------------------------- | --------------------------------------------- |
| Relational database              | Non-relational database                       |
| Uses tables, rows, and columns   | Uses items and attributes                     |
| Supports complex JOIN operations | Does not support traditional relational JOINs |
| Usually has a predefined schema  | Supports flexible item attributes             |
| Example: Amazon RDS              | Example: Amazon DynamoDB                      |

**Example:** Use RDS for a banking application requiring relational transactions and DynamoDB for a gaming application storing player scores.

### **Q3. What is a Table in DynamoDB?**

**Answer:** A table is a collection of related items.

**Example:** An `Employees` table stores employee information.

### **Q4. What is an Item in DynamoDB?**

**Answer:** An item is an individual record inside a DynamoDB table.

**Example:**

```
{
  "EmployeeID": "E101",
  "Name": "Rahul",
  "Department": "IT"
}
```

This complete record is an item.

### **Q5. What is an Attribute in DynamoDB?**

**Answer:** An attribute is an individual piece of information inside an item.

**Example:** EmployeeID, Name, and Department are attributes.

### **Q6. What is a Partition Key?**

**Answer:** A partition key is the primary key attribute DynamoDB uses to determine how items are distributed and accessed.

**Example:** EmployeeID can be used as a partition key to identify individual employees.

### **Q7. What is a Sort Key?**

**Answer:** A sort key is an optional key used along with a partition key to organize related items and support more specific queries.

**Example:** CustomerID is the partition key, and OrderID is the sort key. This allows multiple orders to be stored for the same customer.

### **Q8. What is On-Demand Capacity?**

**Answer:** On-demand capacity automatically manages read and write capacity based on application traffic. You pay for the read and write requests your application makes.

**Example:** An e-commerce website experiences unpredictable traffic during a festival sale. On-demand capacity helps accommodate changing traffic without manually provisioning capacity.

### **Q9. What is the difference between DynamoDB and RDS?**

**Answer:**

| DynamoDB                               | RDS                                                 |
| -------------------------------------- | --------------------------------------------------- |
| NoSQL database                         | Relational database                                 |
| Key-value and document model           | Tables and relationships                            |
| Serverless                             | Managed database instances                          |
| No traditional SQL JOINs               | Supports SQL JOINs                                  |
| Flexible item attributes               | Relational schema                                   |
| Ideal for high-volume key-based access | Ideal for relational and transactional applications |

**Example:**

- DynamoDB: Shopping cart and gaming scores.
- RDS: Banking transactions and college management systems.

### **Q10. Does DynamoDB automatically scale?**

**Answer:** DynamoDB supports automatic scaling of capacity. In on-demand mode, it automatically accommodates changing traffic within service quotas and throughput limits.

**Example:** A shopping application experiences a sudden increase in customer requests during a festival sale.

### **Q11. What is the difference between Query and Scan?**

**Answer:**

| Query                                           | Scan                                       |
| ----------------------------------------------- | ------------------------------------------ |
| Retrieves items based on key conditions         | Reads items across the table or index      |
| Uses partition key                              | Does not require a partition key condition |
| Generally more efficient for targeted retrieval | Can consume more read capacity             |
| Useful for retrieving a customer's orders       | Useful for examining all employee records  |

**Example:**

Query: Retrieve orders for customer C101.

Scan: Read all records in the Employees table.

### **Q12. Is DynamoDB serverless?**

**Answer:** Yes. DynamoDB is a serverless database service. AWS manages the underlying infrastructure, so we don't need to provision or maintain database servers.

**Example:** Creating a DynamoDB table without launching EC2 instances.

### **Q13. How do you secure DynamoDB?**

**Answer:** We can secure DynamoDB using:

- IAM policies to control access.
- Encryption at rest.
- Encryption in transit using HTTPS.
- VPC endpoints for private network access.
- Fine-grained access control where appropriate.
- AWS CloudTrail for auditing API activity.

**Example:** Allow an application IAM role to read and write items while preventing unauthorized IAM users from accessing the table.

### **Q14. Can DynamoDB handle millions of requests?**

**Answer:** Yes. DynamoDB is designed to handle large-scale read and write workloads. Its capacity can scale with demand, subject to service quotas, table configuration, and partition-key design.

**Example:** A gaming application stores scores and player activity for millions of users.

### **Q15. What is the maximum item size in DynamoDB?**

**Answer:** The maximum size of an individual DynamoDB item is 400 KB, including attribute names and values.

**Example:** If you need to store a large image, store the image in Amazon S3 and keep its S3 object reference in DynamoDB.

## **Quick Revision for Interviews**

| Topic             | Remember this                                  |
| ----------------- | ---------------------------------------------- |
| What is DynamoDB? | Managed NoSQL database                         |
| Database Model    | Key-value and document                         |
| Table             | Collection of items                            |
| Item              | Individual record                              |
| Attribute         | Individual data field                          |
| Partition Key     | Main key used to distribute and identify items |
| Sort Key          | Optional key to organize related items         |
| On-Demand         | Automatically accommodates changing traffic    |
| Query             | Retrieves items using key conditions           |
| Scan              | Reads items across a table or index            |
| CRUD              | Create, Read, Update, Delete                   |
| Serverless        | No database server management                  |
| Maximum Item Size | 400 KB                                         |
| Security          | IAM and encryption                             |

## **Official AWS Documentation**

- [Amazon DynamoDB Introduction](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html?utm_source=chatgpt.com)
- [Getting Started with DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GettingStartedDynamoDB.html?utm_source=chatgpt.com)
- [DynamoDB Core Components](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html?utm_source=chatgpt.com)
- [Read/Write Capacity Modes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadWriteCapacityMode.html?utm_source=chatgpt.com)
- [DynamoDB Scan and Query](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Scan.html?utm_source=chatgpt.com)

## **Important Lab Cleanup**

After completing the hands-on:

1. Open Amazon DynamoDB.
2. Select the `Employees` table.
3. Click Delete table.
4. Confirm deletion.
5. Check that no unnecessary DynamoDB tables or backups remain.

Cost awareness

DynamoDB has a free tier with eligibility and usage limits. Charges may apply for table storage, read/write requests, backups, and additional features depending on configuration.

**One important interview tip:** Remember these three concepts clearly:

- **Partition Key:** Helps DynamoDB distribute and identify data.
- **Sort Key:** Helps organize and retrieve related items.
- **On-Demand Capacity:** Automatically accommodates changing read and write traffic.


**Amazon RDS = Relational Database (SQL)**

**Amazon DynamoDB = NoSQL Database (Key-Value and Document)**

This distinction is especially important in AWS interviews.
