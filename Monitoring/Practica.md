

# **AWS CloudWatch – Beginner Hands-on Lab**

## **Practical 1: Monitor EC2 CPU Utilization**

**Objective:** Monitor the CPU utilization of an existing EC2 instance using CloudWatch.

### **Step 1: Launch EC2 Instance**

1. Login to AWS Console.
2. Search for EC2.
3. Launch an EC2 instance.
4. Select Ubuntu or Amazon Linux.
5. Choose instance type `t2.micro` or another available small instance.
6. Configure security group.
7. Launch the instance.

### **Step 2: Open CloudWatch**

1. Search for **CloudWatch** in AWS Console.
2. Open CloudWatch.
3. From the left navigation panel, select **Metrics**.
4. Click **All Metrics**.
5. Select **EC2**.
6. Select **Per-Instance Metrics**.


### **Step 3: Select Your EC2 Instance**

1. Find your EC2 instance ID.
2. Select the checkbox for `CPUUtilization`.
3. You will see a CPU utilization graph.




- CPU 10% = Server is doing less work.
- CPU 50% = Server is doing moderate work.
- CPU 90% = Server is doing heavy work.



## **Practical 2: Create a CloudWatch Alarm**

**Objective:** Create an alarm when EC2 CPU utilization goes above 80%.

### **Step 1: Open Alarms**

1. Open CloudWatch.
2. Click **Alarms → All Alarms**.
3. Click **Create Alarm**.
4. Click **Select Metric**.

### **Step 2: Select CPU Metric**

1. Select EC2.
2. Select Per-Instance Metrics.
3. Select your EC2 instance.
4. Select CPUUtilization.
5. Click Select Metric.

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

[Demo CloudWatch - KodeKloud](https://images.openai.com/static-rsc-4/Qz3cmv0d3yC1uMf4ZfcTv0XvWXsTglQF-V_ImKB3R1rrzdlyCtrDNRyJuRlJawDEMMz-M65i9VTXa04zVfGm0w6MNX9og6d0UTgqnQ1nw8tQwoPJctlNN77HTClPzbE7EP_RNziPfTW8FByIeeftl7sDqkin1TDk5ZxkTbP353A?purpose=inline)

[notes.kodekloud.com](https://notes.kodekloud.com/docs/AWS-IAM/Configure-AWS-IAM-at-Scale/Demo-CloudWatch/page?utm_source=chatgpt.com)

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

