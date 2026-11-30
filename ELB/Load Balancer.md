# **AWS Elastic Load Balancing (ELB)**

## **1. WHAT IS IT?**

**Elastic Load Balancing (ELB)** is an AWS service that automatically distributes incoming application traffic across multiple targets, such as EC2 instances, containers, and IP addresses.

In simple words, ELB acts as a traffic manager that distributes incoming user requests across multiple servers instead of sending all requests to a single server.

**Real-Time Example:**

Imagine an e-commerce website where thousands of customers visit during a sale.

If all customers access the website through a single EC2 instance:

- The server may become overloaded.
- Website response time may increase.
- The application may become unavailable if the server fails.

To avoid this, we use an Elastic Load Balancer.

[Creating a web application using AWS Auto Scaling and Elastic Load Balancer (ELB) - DEV Community](https://images.openai.com/static-rsc-4/7UhMym1TqtpBDuWKzL6OvzxrmBQmH87i8Iw_GATgvMvrYFF2cEvQaVk2SLyc9EzwDLHAzXswsGsVPvtGbEzqP9OF5Afh_ck7M6pFrjmz7WpZXpQwpJT6yBySU5QflcPFFWjrbE0OZyXJrnrcMruA_HYGEyL1NlRjPgTN7NPAFfE?purpose=inline)

[dev.to](https://dev.to/dhee-cloud/creating-a-web-application-using-aws-auto-scaling-and-elastic-load-balancer-elb-4j60?utm_source=chatgpt.com)

The ELB receives incoming requests and distributes them across multiple healthy EC2 instances.

## **2. WHY DO WE USE IT?**

We use Elastic Load Balancing for the following reasons:

| Reason              | Explanation                                                         |
| ------------------- | ------------------------------------------------------------------- |
| High Availability   | Distributes traffic across multiple servers and Availability Zones. |
| Fault Tolerance     | Stops sending requests to unhealthy instances.                      |
| Load Distribution   | Distributes incoming traffic across multiple targets.               |
| Scalability         | Works with Auto Scaling to handle increasing traffic.               |
| Health Checks       | Automatically checks whether registered targets are healthy.        |
| Better Performance  | Prevents a single server from handling all incoming requests.       |
| SSL/TLS Termination | Handles HTTPS encryption and decryption at the load balancer.       |

**Real-Time Scenario:**

An e-commerce company has three EC2 instances running the same application.

During a festival sale, 10,000 customers access the website.

Instead of sending all requests to one EC2 instance, ELB distributes the requests across all three instances.

If one EC2 instance fails, ELB stops forwarding traffic to that unhealthy instance.

## **3. KEY COMPONENTS**

### **1. Load Balancer**

The load balancer is the entry point that receives incoming application traffic and distributes it across registered targets.

### **2. Listener**

A listener checks for incoming connection requests using a configured protocol and port.

Examples:

- HTTP – Port 80
- HTTPS – Port 443

### **3. Target Group**

A target group contains the registered destinations where the load balancer forwards incoming requests.

Examples:

- EC2 instances
- IP addresses
- Lambda functions (for Application Load Balancer)

### **4. Health Checks**

Health checks continuously monitor registered targets to identify whether they are healthy or unhealthy.

For example:

If an EC2 instance stops responding to health checks, ELB stops forwarding requests to that instance.

### **5. Availability Zones**

ELB can distribute traffic across multiple Availability Zones to improve application availability.

[Elastic Load Balancer trong AWS | Khóa học content](https://images.openai.com/static-rsc-4/S7WeyMtzwZmhEjai9EQZJ5d6UOIzp8us3hAmOvn_EeZ-wiqDG9MlUKRUqFT2fG5HYV9VXAolxot2xsvrvalydKS3ey0XEwvoR0HTyQXJVhlVo_Bl7b6mjUVLK2bX4aeN8sijGn5sW6OxOK3Ny7K-tmnzIb9SysF_Rlbyc-ZwzHU?purpose=inline)

[kungfutech.edu.vn](https://kungfutech.edu.vn/bai-viet/content/elastic-load-balancer?utm_source=chatgpt.com)

### **Types of Elastic Load Balancers**

AWS provides four types of load balancers.

[AWS Application Load Balancer (ALB) 使用時の注意点 | 大阪のAWSパートナー | ターン・アンド・フロンティア](https://images.openai.com/static-rsc-4/5fbOAgdONQgXRE6Z03PCMu1d7OHXttmaAjCUjdYNd4rw3vtZvvGOtu_VYtbbTJyVMWEWQ4yUBMrYP-H2B7QIrxV3nJfsoziMNAWJ4npbSsEhHGMeENXiLUDeRpU63VwyQZiiE4LfGogFFHbwytR_6ZMWTRPK8oYNRlKtCZB_HhU?purpose=inline)

**1. Application Load Balancer (ALB)**

- Works at Layer 7 (Application Layer).
- Supports HTTP and HTTPS.
- Routes traffic based on URL paths and hostnames.

Example: `/login` goes to the login service and `/payment` goes to the payment service.

[File:AWS Simple Icons Networking Amazon Elastic Load Balancer.svg - Wikimedia Commons](https://images.openai.com/static-rsc-4/hneykRN0zEnE-szHXRuvZLiQk2oxsm2PeP2UbL8W9_II5RiYZ37rVrANYMM6tqePboCZJazBLUWKeVdoW2NT7ZrYpjciCLnuYJSOjDhAEbz63FoghDvgBBwmbmanJDu3XS9PrZ1Tf11hNqW7Z1HAPbQKhF7mXAXv1TIsKkxYNVA?purpose=inline)

**2. Network Load Balancer (NLB)**

- Works at Layer 4 (Transport Layer).
- Supports TCP, UDP and TLS listeners.
- Handles very high volumes of traffic with low latency.

Example: High-performance gaming applications.

[Workload Architecture - ELB Best Practices Guides](https://images.openai.com/static-rsc-4/B3EWhJ8MLlQ3RW71YQWBM-Jr6LkE1Im-iYr__BGr1CTVjFqdhGrRf3HdYlwpqbN5MU2-QTjkB6b19TTAWXFCYTY7wrMeOwanWHcnM48hBun1Jze9rbpMnDdp_9iA74tNk3QYyow3-v8OCj1upVwv24m5lzqd_UOcmtZIRQ2HYEw?purpose=inline)

**3. Gateway Load Balancer (GWLB)**

- Works at Layer 3 (Network Layer).
- Distributes traffic to virtual network appliances.
- Used for security inspection.

Example: Firewall and intrusion detection systems.

[Introduction To AWS ELB - Part Two](https://images.openai.com/static-rsc-4/P-j7GMLLga-vKajMGy-_beqd1qLVjq1jT34AXrDqLPwwOlsqJAXZPYgVHAH0xb2eUnGlVgm1T6MOZ0k1lMOcrWZJrwxE0gASdsrh3-hYHu-o2SpDcjmuSlvuB03zzzAbpo1aPYYK28mjH3mfkOzh6hM9N04Zs-ToW-Gq9PIZg-s?purpose=inline)

**4. Classic Load Balancer (CLB)**

- Supports Layer 4 and Layer 7 traffic.
- Older generation load balancer.
- Used mainly with legacy applications.

## **4. USE CASES**

### **Use Case 1: E-commerce Website**

**Scenario:** An e-commerce company expects thousands of customers during a festival sale.

**Solution:**

- Create multiple EC2 instances.
- Configure an Application Load Balancer.
- Register EC2 instances in a target group.
- Distribute incoming traffic across the instances.

[How To Create & Configure a AWS VPC, Auto-scaling Group, & Application Load Balancer | by Kara Caffee | Medium](https://images.openai.com/static-rsc-4/cOITy1nPiXst3kvdwiIRoo6Un6mV65DTo7PYcGq85McYfrK8Sq030cxLYd5Y4NzEqAObck_g0pqAqZaAOLsqTmUw5vaBATrKC8zpsSAZ7812FJz1OZaAtKfmG8k4K6ggogOnUjDNk-z-_tOF-jhyqXh03W_FDMPg3pUi-jK02Bw?purpose=inline)

[medium.com](https://medium.com/%40karacaffee/how-to-create-configure-a-aws-vpc-auto-scaling-group-application-load-balancer-2dc05712aedd?utm_source=chatgpt.com)

### **Use Case 2: High Availability**

**Scenario:** An application is running on EC2 instances in two Availability Zones.

If one Availability Zone experiences an issue, the load balancer can route requests to healthy targets in the other Availability Zone.

### **Use Case 3: Microservices Application**

**Scenario:** An application contains multiple services:

- Login Service
- Payment Service
- Product Service

Using ALB path-based routing:

| URL Path  | Target          |
| --------- | --------------- |
| /login    | Login Service   |
| /payment  | Payment Service |
| /products | Product Service |

## **5. HANDS-ON LAB**



Beginner Level

**Project: Configure an Application Load Balancer with Two EC2 Instances**



**Objective:** Create an Application Load Balancer and distribute incoming traffic between two EC2 instances.

### **Architecture**

[Building a Highly Available and Load Balanced Web Server on AWS hosted on EC2 Instances, Target Group, and Application Load Balancer | by Miracle Chinedu Anunobi | Medium](https://images.openai.com/static-rsc-4/ti2j84UUstOsTkdUifds7-8QlQiBSgA_M9JhqmLuSrpKKlxhrLO8vkbKKcDFK3XzuMYbrNs0cbRWUrgjNGEUDxzqCaIwG9bPDKmD2EgOFm-HhBRDLqRT_uOHmh-d30Y-cu-uPy0a-7SJkPOSk-JWny5DglWRKfqWysb1SANEmp0?purpose=inline)

[medium.com](https://medium.com/%40anunobimc/building-a-highly-available-and-load-balanced-web-server-on-aws-hosted-on-ec2-instances-target-fb8137b032ea?utm_source=chatgpt.com)

### **Prerequisites**

- AWS Account
- Basic knowledge of EC2
- Basic Linux commands
- VPC with two Availability Zones

### **Step 1: Launch Two EC2 Instances**

Create two Ubuntu EC2 instances.

| Configuration     | EC2-1                   | EC2-2                   |
| ----------------- | ----------------------- | ----------------------- |
| Name              | Web-Server-1            | Web-Server-2            |
| OS                | Ubuntu                  | Ubuntu                  |
| Instance Type     | t2.micro (if available) | t2.micro (if available) |
| Availability Zone | ap-south-1a             | ap-south-1b             |

Configure the security group to allow:

- SSH – Port 22 (only your IP)
- HTTP – Port 80 (from the ALB security group)

### **Step 2: Install Apache on EC2-1**

Connect to the first EC2 instance and execute:

```
sudo apt update

sudo apt install apache2 -y

echo "Welcome to Web Server 1" | sudo tee /var/www/html/index.html

sudo systemctl start apache2

sudo systemctl enable apache2
```

### **Step 3: Install Apache on EC2-2**

Connect to the second EC2 instance and execute:

```
sudo apt update

sudo apt install apache2 -y

echo "Welcome to Web Server 2" | sudo tee /var/www/html/index.html

sudo systemctl start apache2

sudo systemctl enable apache2
```

### **Step 4: Create a Target Group**

1. Open AWS Console.
2. Search for EC2.
3. Navigate to Target Groups.
4. Click Create target group.
5. Select Instances as the target type.
6. Enter the target group name: `web-target-group`.
7. Protocol: HTTP.
8. Port: 80.
9. Select the correct VPC.
10. Configure health check path: `/`.
11. Register both EC2 instances.
12. Click Create target group.

### **Step 5: Create an Application Load Balancer**

1. Navigate to EC2 → Load Balancers.
2. Click Create Load Balancer.
3. Select Application Load Balancer.
4. Enter the name: `my-application-alb`.
5. Scheme: Internet-facing.
6. IP address type: IPv4.
7. Select at least two Availability Zones and their public subnets.
8. Configure the security group to allow HTTP port 80 from the internet.
9. Configure the listener:
   - Protocol: HTTP
   - Port: 80
10. Forward requests to `web-target-group`.
11. Click Create Load Balancer.

### **Step 6: Verify the Load Balancer**

1. Wait until the load balancer becomes Active.
2. Open the load balancer details.
3. Copy its DNS name.
4. Open the DNS name in your browser.

Example:

```
http://my-application-alb-123456.ap-south-1.elb.amazonaws.com
```

You should see either:

Response 1

# **Welcome to Web Server 1**

Response 2

# **Welcome to Web Server 2**

Refresh the browser multiple times to observe traffic distribution. The response is not guaranteed to alternate because ALB uses routing and connection behavior rather than strict round-robin alternation.

### **Step 7: Test Failure Scenario**

1\. Stop Apache on EC2-1:

```
sudo systemctl stop apache2
```

2. Open Target Groups.
3. Select your target group.
4. Check the Targets tab.
5. Wait until EC2-1 becomes unhealthy.
6. Refresh the ALB DNS URL.

The ALB should route requests to the healthy EC2-2 instance.

**Expected Result:** The website continues working even when one web server becomes unhealthy.



Important

&#x20;Delete the load balancer, target group and EC2 instances after completing the lab to avoid unnecessary AWS charges.



## **6. INTERVIEW Q&A**

**Q1. What is Elastic Load Balancing in AWS?**

ELB is an AWS service that automatically distributes incoming application traffic across multiple targets, such as EC2 instances, to improve availability and scalability.

**Q2. What are the different types of load balancers in AWS?**

1. Application Load Balancer (ALB)
2. Network Load Balancer (NLB)
3. Gateway Load Balancer (GWLB)
4. Classic Load Balancer (CLB)

**Q3. What is the difference between ALB and NLB?**

| ALB                        | NLB                                        |
| -------------------------- | ------------------------------------------ |
| Layer 7                    | Layer 4                                    |
| HTTP/HTTPS                 | TCP/UDP/TLS                                |
| Path-based routing         | Network-level routing                      |
| Host-based routing         | No HTTP path-based routing                 |
| Ideal for web applications | Ideal for high-performance network traffic |

**Q4. What is a Target Group?**

A target group is a collection of registered targets, such as EC2 instances, where the load balancer forwards incoming requests.

**Q5. What is a Listener?**

A listener checks incoming connection requests on a configured protocol and port and forwards requests according to its configured rules.

**Q6. What happens if one EC2 instance becomes unhealthy?**

ELB stops routing new requests to the unhealthy instance and forwards traffic to healthy registered targets.

**Q7. What is a Health Check?**

A health check is a mechanism used by the load balancer to monitor the health of registered targets.

**Q8. Can we use ELB across multiple Availability Zones?**

Yes. ELB supports multiple Availability Zones to improve application availability and fault tolerance.

**Q9. What is Cross-Zone Load Balancing?**

Cross-zone load balancing allows a load balancer node in one Availability Zone to distribute traffic across registered targets in other enabled Availability Zones.

**Q10. What is the difference between ELB and Auto Scaling?**

| ELB                                | Auto Scaling                                   |
| ---------------------------------- | ---------------------------------------------- |
| Distributes incoming traffic       | Automatically adds or removes EC2 instances    |
| Improves traffic distribution      | Maintains desired instance capacity            |
| Routes requests to healthy targets | Launches replacement instances when configured |

**Q11. Can we attach an SSL certificate to an ALB?**

Yes. We can configure an HTTPS listener on port 443 and attach an SSL/TLS certificate using AWS Certificate Manager (ACM).

**Q12. Does ELB automatically create EC2 instances?**

No. ELB distributes traffic across registered targets. EC2 instances can be created automatically using Auto Scaling Groups.

## **7. QUICK REVISION**

| Topic        | Remember                     |
| ------------ | ---------------------------- |
| ELB          | Distributes incoming traffic |
| ALB          | Layer 7                      |
| NLB          | Layer 4                      |
| GWLB         | Layer 3                      |
| Listener     | Receives incoming requests   |
| Target Group | Contains registered targets  |
| Health Check | Monitors target health       |
| Auto Scaling | Adds/removes EC2 instances   |

**Real-time DevOps understanding:** In production environments, ELB is commonly integrated with EC2 Auto Scaling Groups, AWS Certificate Manager, Route 53 and CloudWatch to build scalable, highly available applications.
