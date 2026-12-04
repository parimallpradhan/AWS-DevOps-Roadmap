

# **AWS CloudWatch – Beginner Hands-on Lab**

## **Practical 1: Monitor EC2 CPU Utilization**

**Objective:** Monitor the CPU utilization of an existing EC2 instance using CloudWatch.

### **Step 1: Launch EC2 Instance**

#### 1. Login to AWS Console.
####  2. Search for EC2.

<img width="1506" height="852" alt="image" src="https://github.com/user-attachments/assets/07afd642-5379-43c9-a859-fb92673055e0" />


####  3. Launch an EC2 instance.

<img width="1856" height="782" alt="image" src="https://github.com/user-attachments/assets/1a7d6d23-163f-4e13-a3a8-5d51d6e6ee84" />

####  4. Select Ubuntu or Amazon Linux.

<img width="1870" height="656" alt="image" src="https://github.com/user-attachments/assets/cc9af1b8-aefa-4f63-a7f6-46fd753e47ca" />

####  5. Choose instance type `t3.micro` or another available small instance.

<img width="1865" height="606" alt="image" src="https://github.com/user-attachments/assets/e2879cf7-6edc-462a-bce1-10f65ee85afa" />


####  6. Configure security group.

<img width="1881" height="716" alt="image" src="https://github.com/user-attachments/assets/ec5c9620-9a44-4618-ae09-a83f3d0da0c4" />


####  7. Launch the instance.


<img width="1903" height="371" alt="image" src="https://github.com/user-attachments/assets/67ea74d7-ecdb-4d16-8415-364684b128e8" />


### **Step 2: Open CloudWatch**



####  1. Search for **CloudWatch** in AWS Console.

<img width="1707" height="286" alt="image" src="https://github.com/user-attachments/assets/9f3b8d99-d7fb-4d45-bf4f-8662a0e4b57e" />


####  2. Open CloudWatch.

<img width="1267" height="498" alt="image" src="https://github.com/user-attachments/assets/9d457333-f1d3-4bc2-89b4-d79581ce7577" />


####  3. From the left navigation panel, select **Metrics**.


<img width="1711" height="602" alt="image" src="https://github.com/user-attachments/assets/9f44cd5e-51ec-4372-bd89-ddcef087ae70" />


####  4. Click **Classic metrics**.

<img width="1917" height="267" alt="image" src="https://github.com/user-attachments/assets/43bed611-d301-4ce7-a484-ed8fc6764a7b" />


#### 5. Select **EC2**.

<img width="1887" height="736" alt="image" src="https://github.com/user-attachments/assets/6555af26-f8d8-428f-a8cc-26d68ff5d354" />


#### 6. Select **Per-Instance Metrics**.

<img width="1876" height="752" alt="image" src="https://github.com/user-attachments/assets/42b8cb57-a503-4f17-ab15-c2a160d3b2d1" />


### **Step 3: Select Your EC2 Instance**

#### 1. Find your EC2 instance ID.

<img width="1862" height="185" alt="image" src="https://github.com/user-attachments/assets/a9a5a726-5402-4ec9-9d04-5b2b2a489662" />

#### 2. Select the checkbox for `CPUUtilization`.

<img width="1890" height="482" alt="image" src="https://github.com/user-attachments/assets/fcfd6dad-329a-4552-85ef-967922e988c8" />

#### 3. You will see a CPU utilization graph.

<img width="1860" height="696" alt="image" src="https://github.com/user-attachments/assets/cc53722d-0b3d-4f1f-9ec6-4b03e2c45162" />

- CPU 10% = Server is doing less work.
- CPU 50% = Server is doing moderate work.
- CPU 90% = Server is doing heavy work.



## **Practical 2: Create a CloudWatch Alarm**

**Objective:** Create an alarm when EC2 CPU utilization goes above 80%.

### **Step 1: Open Alarms**

#### 1. Open CloudWatch.

<img width="1636" height="582" alt="image" src="https://github.com/user-attachments/assets/6e302bf9-5a4e-4fc3-943d-41eaba893a84" />


#### 2. Click **Alarms → All Alarms**.

<img width="1892" height="552" alt="image" src="https://github.com/user-attachments/assets/d367e73b-ce95-4686-820d-adeae3471950" />


#### 3. Click **Create Alarm**.
#### 4. Click **Select Metric**.

<img width="1877" height="782" alt="image" src="https://github.com/user-attachments/assets/7cb28d00-106d-4ba6-ac02-e53729669293" />

<img width="1863" height="730" alt="image" src="https://github.com/user-attachments/assets/54eff8e0-0608-4297-867d-73bb009521c7" />


### **Step 2: Select CPU Metric**

#### 1. Select EC2.

<img width="1678" height="357" alt="image" src="https://github.com/user-attachments/assets/0d8469f7-413b-4fba-af0e-b6a502c9b359" />

#### 2. Select Per-Instance Metrics.

<img width="840" height="172" alt="image" src="https://github.com/user-attachments/assets/8354b939-67f0-403e-bf9b-cded89d6db47" />


#### 3. Select your EC2 instance.

<img width="1447" height="290" alt="image" src="https://github.com/user-attachments/assets/d1199902-4971-4eb7-941a-12bb477c22ef" />

<img width="1712" height="326" alt="image" src="https://github.com/user-attachments/assets/9740eba3-9065-4e7c-bad8-540449d76151" />


#### 4. Select CPUUtilization.

<img width="1710" height="531" alt="image" src="https://github.com/user-attachments/assets/645f8b85-71a4-47f4-8ce6-db4830ed8f29" />



#### 5. Click Select Metric.


<img width="1492" height="560" alt="image" src="https://github.com/user-attachments/assets/92f84deb-cea2-46ca-92bd-266c9315773d" />


### **Step 3: Configure Conditions**

Enter these values:

| Setting            | Value           |
| ------------------ | --------------- |
| Metric             | CPUUtilization  |
| Statistic          | Average         |
| Period             | 5 Minutes       |
| Threshold type     | Static          |
| Condition          | Greater than 80 |
| Evaluation periods | 1               |

Click Next.


### **Step 4: Create Email Notification (SNS)**

1. Under Notification, select In alarm.
2. Click Create new topic.
3. Topic name: `EC2-CPU-Alert`
4. Enter your email address.
5. Create topic.
6. Open your email inbox.
7. Click Confirm subscription.

### **Step 5: Give Alarm Name**

Enter:

`My-First-EC2-Alarm`

Click Next and then Create Alarm.



**What students learn:** CloudWatch can monitor EC2 metrics and send an email notification when a configured threshold is crossed.

## **Practical 3: Test the CloudWatch Alarm**

Now demonstrate how CloudWatch detects high CPU utilization.

### **Step 1: Connect to EC2**

1. Open EC2 Console.
2. Select your EC2 instance.
3. Click Connect.
4. Connect using EC2 Instance Connect or SSH.

### **Step 2: Install Stress Utility**

For Ubuntu:

```
sudo apt update
sudo apt install stress -y
```

For Amazon Linux 2023:

```
sudo dnf install stress -y
```

For Amazon Linux 2:

```
sudo yum install stress -y
```

### **Step 3: Generate CPU Load**

Run:

```
stress --cpu 1 --timeout 600
```

This generates CPU load for 10 minutes.

### **Step 4: Check CloudWatch**

1. Open CloudWatch.
2. Navigate to Metrics.
3. Open EC2 CPUUtilization.
4. Observe the CPU graph.
5. Check whether CPU utilization crosses 80%.
6. Open CloudWatch Alarms and check the alarm state.
7. Check your email for the SNS notification.



If CPU utilization exceeds 80% for the configured evaluation period, the alarm should change to ALARM.

When stress stops and CPU returns to normal, the alarm should eventually return to OK.

## **Practical 4: Create a CloudWatch Dashboard**

**Objective:** View EC2 monitoring information in one place.

### **Steps:**

1. Open CloudWatch.
2. Select **Dashboards**.
3. Click **Create Dashboard**.
4. Enter dashboard name: `My-EC2-Dashboard`.
5. Select a Line widget.
6. Select EC2 → Per-Instance Metrics.
7. Choose CPUUtilization.
8. Add the widget.
9. Save the dashboard.




## **Practical 5: Monitor S3 Bucket Metrics**


**Objective:** Monitor the number of objects and total bucket size.

### **Steps:**

1. Open S3 Console.
2. Create a bucket or select an existing bucket.
3. Upload 2–3 files.
4. Open CloudWatch.
5. Navigate to Metrics → All Metrics.
6. Select S3.
7. Select Storage Metrics.
8. Find your bucket and view metrics such as:
   - BucketSizeBytes
   - NumberOfObjects

**Important:** S3 storage metrics are available daily, not in real time. S3 request metrics are a separate feature and may need to be enabled.

## **Complete Practical Summary**

| Practical             | What students will learn            | Difficulty   |
| --------------------- | ----------------------------------- | ------------ |
| 1. EC2 CPU Monitoring | View CPU utilization                | Easy         |
| 2. CloudWatch Alarm   | Create CPU threshold alarm          | Easy         |
| 3. Test Alarm         | Generate CPU load and receive email | Intermediate |
| 4. Dashboard          | Display EC2 metrics visually        | Easy         |
| 5. S3 Monitoring      | Monitor bucket size and objects     | Easy         |



<img width="920" height="647" alt="image" src="https://github.com/user-attachments/assets/d68283f9-a52b-4793-a051-7561498cbee6" />


## **Questions** 

1. What is CloudWatch?
2. Why do we monitor EC2 CPU utilization?
3. What happens when CPU utilization crosses 80%?
4. What is a CloudWatch Alarm?
5. What is Amazon SNS?
6. What is a CloudWatch Dashboard?
7. Can we monitor S3 bucket size using CloudWatch?

