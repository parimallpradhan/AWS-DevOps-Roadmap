# **AWS CloudWatch – Logs, Metrics, Alarms & Dashboards**

## **1. WHAT IS IT?**

**Amazon CloudWatch** is an AWS monitoring and observability service that helps us monitor AWS resources, applications, and infrastructure in real time.

It collects monitoring data, such as CPU utilization, memory usage (when configured), network traffic, application logs, and error messages.

Using CloudWatch, we can monitor the health and performance of our AWS resources and take action whenever something goes wrong.

**Simple Example:**

Imagine an e-commerce company running a website on multiple EC2 instances.

- CloudWatch monitors CPU utilization of EC2 instances.
- CloudWatch Logs collects application and server logs.
- CloudWatch Alarms notify administrators when CPU utilization becomes too high.
- CloudWatch Dashboards display all monitoring information in one place.

<img width="1584" height="993" alt="image" src="https://github.com/user-attachments/assets/6a3bd0a8-407d-4c01-82d7-e54202536b25" />


## **2. WHY DO WE USE IT?**

| Reason                   | Explanation                                                           |
| ------------------------ | --------------------------------------------------------------------- |
| Resource Monitoring      | Monitor EC2, RDS, Lambda, and other AWS resources.                    |
| Performance Monitoring   | Track CPU utilization, network traffic, disk activity, etc.           |
| Log Management           | Collect and analyze application and system logs.                      |
| Alerts & Notifications   | Receive notifications when resources cross defined thresholds.        |
| Troubleshooting          | Identify errors and investigate application issues.                   |
| Auto Scaling Integration | Trigger Auto Scaling policies based on CloudWatch metrics and alarms. |
| Centralized Monitoring   | Monitor multiple AWS resources from a single dashboard.               |

**Real-Time Example:**

Suppose an EC2 instance is running your application.

- Normally, CPU utilization is 30%.
- Suddenly, CPU utilization increases to 90%.
- CloudWatch monitors this metric.
- A CloudWatch Alarm detects that CPU utilization has crossed the configured threshold.
- An SNS notification can alert the administrator.
- An Auto Scaling policy can launch additional EC2 instances if configured.

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/2f5eefd5-e924-4b7d-b85c-c95ed41eef31" />


## **3. KEY COMPONENTS**

### **1. CloudWatch Metrics**

Metrics are numerical data points that help us monitor the performance and health of AWS resources.

**Example:**

For an EC2 instance, CloudWatch can monitor:

- CPU Utilization
- Network In
- Network Out
- Disk Read Operations
- Disk Write Operations
- Status Check Failed

<img width="871" height="557" alt="image" src="https://github.com/user-attachments/assets/d1bb5c51-1a85-4e3c-9873-65b93481e02e" />


**Real-Time Example:**

If CPU utilization is 80%, CloudWatch Metrics records this information so we can monitor the EC2 instance's performance.


### **2. CloudWatch Logs**

CloudWatch Logs helps us collect, store, monitor, and analyze log files from AWS resources and applications.

**Example:**

Suppose an application running on EC2 generates the following logs:

```
Application Started Successfully
User Login Successful
Database Connection Failed
HTTP 500 Internal Server Error
```

CloudWatch Logs collects these log messages so administrators can investigate application issues.

**Key Terms:**

- **Log Group:** A collection of log streams, usually for the same application or resource.
- **Log Stream:** A sequence of log events from a particular source.
- **Log Events:** Individual log messages with timestamps.



### **3. CloudWatch Alarms**

CloudWatch Alarms monitor metrics and perform actions when a metric crosses a configured threshold.

**Example:**

Suppose we configure an alarm for EC2 CPU utilization:

- CPU utilization threshold: 80%.
- If CPU utilization goes above 80% for the configured evaluation period, the alarm changes to ALARM state.
- It can send an email notification through SNS.
- It can also trigger an Auto Scaling action if configured.

**Three Alarm States:**

| State             | Meaning                                                    |
| ----------------- | ---------------------------------------------------------- |
| OK                | Metric is within the configured threshold.                 |
| ALARM             | Metric has crossed the configured threshold.               |
| INSUFFICIENT_DATA | Not enough data is available to determine the alarm state. |



### **4. CloudWatch Dashboards**

CloudWatch Dashboards provide a centralized visual representation of monitoring information.

We can create dashboards to monitor multiple AWS resources from a single screen.

**Example:**

An administrator wants to monitor three EC2 instances.

A CloudWatch Dashboard can display:

- EC2 Instance 1 – CPU Utilization
- EC2 Instance 2 – CPU Utilization
- EC2 Instance 3 – CPU Utilization
- Network Traffic
- Application Errors
- CloudWatch Alarm Status

Instead of checking each EC2 instance separately, administrators can view everything in one dashboard.



### **Quick Difference Between Components**

| Component  | Purpose                                         | Example                    |
| ---------- | ----------------------------------------------- | -------------------------- |
| Metrics    | Collect numerical monitoring data               | CPU = 80%                  |
| Logs       | Collect application and system messages         | Database connection failed |
| Alarms     | Detect threshold violations and trigger actions | CPU above 80%              |
| Dashboards | Display monitoring information visually         | EC2 monitoring dashboard   |

## **4. USE CASES**

### **Use Case 1: EC2 CPU Monitoring**

- Monitor EC2 CPU utilization.
- Identify instances with high CPU usage.
- Configure alarms when CPU exceeds 80%.
- Notify administrators through SNS.

### **Use Case 2: Application Error Monitoring**

- Collect application logs using CloudWatch Logs.
- Identify errors such as HTTP 500 and database connection failures.
- Create metric filters to identify specific error patterns.
- Generate alarms when errors increase.

### **Use Case 3: Auto Scaling Integration**

- CloudWatch monitors EC2 CPU utilization.
- CPU utilization increases due to heavy traffic.
- CloudWatch Alarm triggers the configured scaling policy.
- Auto Scaling launches additional EC2 instances.
- Load Balancer distributes incoming traffic across healthy instances.

### **Use Case 4: Centralized Monitoring**

- Monitor multiple EC2 instances.
- Monitor RDS database performance.
- Monitor Lambda functions.
- Create a single CloudWatch Dashboard to view all important metrics.



## **5. HANDS-ON LAB**



Practical Lab

**Monitor EC2 using CloudWatch Metrics, Alarms, Logs & Dashboards**



**Lab Objective:**

Create a CloudWatch monitoring setup for an EC2 instance and understand how to monitor CPU utilization, generate alarms, collect logs, and display metrics in a dashboard.

### **Lab 1: Monitor EC2 Metrics**

**Steps:**

1. Login to AWS Management Console.
2. Search for **EC2**.
3. Launch an EC2 instance or select an existing instance.
4. Navigate to **CloudWatch**.
5. Select **Metrics → All Metrics**.
6. Select **EC2 → Per-Instance Metrics**.
7. Select your EC2 instance.
8. Check the CPUUtilization metric.

**Expected Output:** You should see the CPU utilization graph of your EC2 instance.



### **Lab 2: Create CloudWatch Alarm**

**Steps:**

1. Open CloudWatch.
2. Navigate to **Alarms → All Alarms**.
3. Click **Create Alarm**.
4. Select **Select Metric**.
5. Choose EC2 → Per-Instance Metrics.
6. Select CPUUtilization.
7. Configure the threshold:
   - Metric: CPU Utilization
   - Condition: Greater than 80%
   - Evaluation period: 1 minute (for demonstration).
8. Configure an SNS notification if required.
9. Enter the alarm name: `EC2-High-CPU-Alarm`.
10. Click **Create Alarm**.

**Expected Output:** The alarm changes to ALARM when the CPU metric breaches the configured threshold for the required evaluation period.



### **Lab 3: Create CloudWatch Dashboard**

**Steps:**

1. Open CloudWatch.
2. Navigate to **Dashboards**.
3. Click **Create Dashboard**.
4. Enter the name: `EC2-Monitoring-Dashboard`.
5. Add a widget.
6. Select the Line widget.
7. Choose EC2 → Per-Instance Metrics.
8. Select CPUUtilization.
9. Save the dashboard.

**Expected Output:** You can see the EC2 CPU utilization graph on your dashboard.

### **Lab 4: Configure CloudWatch Logs**

**Steps:**

1. Open CloudWatch.
2. Navigate to **Logs → Log Groups**.
3. Create a log group named `EC2-Application-Logs`.
4. Configure the CloudWatch Agent on your EC2 instance.
5. Configure the agent to collect Apache log files.
6. Start the CloudWatch Agent.
7. Open the created log group.
8. Check the log streams and log events.

For an Ubuntu EC2 instance, Apache logs are generally available at:

```
/var/log/apache2/access.log
/var/log/apache2/error.log
```

**Expected Output:** Apache access and error logs should be available in CloudWatch Logs.



**Important Lab Note:**

- Basic EC2 CPU, network, and disk I/O metrics are available through standard EC2 monitoring.
- EC2 memory utilization is not automatically collected by default. Install and configure the CloudWatch Agent to collect memory metrics and operating-system logs.
- CloudWatch Logs also requires an appropriate agent or integration to collect EC2 log files.

## **6. INTERVIEW Q&A**

**Q1. What is Amazon CloudWatch?**

Amazon CloudWatch is an AWS monitoring service used to monitor AWS resources, applications, metrics, logs, and alarms.

**Q2. What are CloudWatch Metrics?**

Metrics are numerical data points used to monitor the performance of AWS resources, such as CPU utilization and network traffic.

**Q3. What are CloudWatch Logs?**

CloudWatch Logs is used to collect, store, and analyze application and system log files.

**Q4. What is a CloudWatch Alarm?**

A CloudWatch Alarm monitors a metric and triggers an action when the metric crosses a configured threshold.

**Q5. What are the three states of CloudWatch Alarms?**

1. OK
2. ALARM
3. INSUFFICIENT_DATA

**Q6. What is a CloudWatch Dashboard?**

A CloudWatch Dashboard provides a visual representation of metrics, logs, and alarms in one centralized location.

**Q7. Does CloudWatch automatically monitor EC2 CPU utilization?**

Yes. Basic EC2 CPU utilization metrics are automatically collected by default at 5-minute intervals under basic monitoring. Detailed monitoring provides 1-minute intervals.

**Q8. Does CloudWatch automatically monitor EC2 memory utilization?**

No. We need to install and configure the CloudWatch Agent to collect memory utilization.

**Q9. What is the difference between CloudWatch and CloudTrail?**

| CloudWatch                               | CloudTrail                                     |
| ---------------------------------------- | ---------------------------------------------- |
| Monitors AWS resources and applications. | Records AWS account activity and API calls.    |
| Collects metrics and logs.               | Tracks who performed an action and when.       |
| Used for performance monitoring.         | Used for auditing and security investigations. |

**Q10. How is CloudWatch integrated with Auto Scaling?**

CloudWatch monitors metrics such as EC2 CPU utilization. When an alarm breaches its threshold, it can trigger an Auto Scaling policy to add or remove EC2 instances.

**Q11. What is the difference between CloudWatch Logs and Metrics?**

Metrics contain numerical monitoring data, whereas Logs contain text-based events and messages generated by applications and systems.

**Q12. Can CloudWatch send email notifications?**

Yes. CloudWatch Alarms can integrate with Amazon SNS to send email notifications when an alarm enters the ALARM state.

## **Quick Revision – CloudWatch Architecture**



**Remember these four concepts:**

- **Metrics:** What is happening?
- **Logs:** What happened?
- **Alarms:** When should we take action?
- **Dashboards:** How can we see everything in one place?

**AWS Documentation:** [Amazon CloudWatch User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html?utm_source=chatgpt.com).
