# **EC2 CPU Alert via AWS CloudWatch**

Step-by-Step Hands-on Lab

**Lab Objective:**

Configure a CloudWatch Alarm for an EC2 instance. When CPU utilization goes above 80%, AWS should automatically send an email notification to the administrator through Amazon SNS.

We will also generate high CPU usage manually to test the alarm.

## **1. Understand the lab architecture**

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/6267e8c0-5b50-450f-b715-14a3d792fd0f" />


**How it works:**

1. EC2 instance runs an application.
2. CloudWatch monitors EC2 CPU utilization.
3. CPU utilization increases above 80%.
4. CloudWatch Alarm changes to ALARM state.
5. Amazon SNS sends an email notification.
6. When CPU usage returns to normal, the alarm changes back to OK.

## **2. Prerequisites**

Before starting, make sure you have:

- An AWS account.
- A running EC2 instance.
- SSH access to your EC2 instance.
- An active email address.
- Internet connectivity from your EC2 instance.

For this lab, we will use an Ubuntu EC2 instance.

## **3. Create a CloudWatch Alarm**

**Step 1: Open CloudWatch**

1. Login to AWS Management Console.
2. Search for **CloudWatch**.
3. Open Amazon CloudWatch.
4. From the left navigation panel, select **Alarms → All Alarms**.
5. Click **Create alarm**.


**Step 2: Select Metric**

1. Click **Select metric**.
2. Select **EC2**.
3. Select **Per-Instance Metrics**.
4. Find your EC2 instance using its Instance ID.
5. Select the `CPUUtilization` metric.
6. Click **Select metric**.



**Step 3: Configure Alarm Conditions**

Configure the following values:

| Setting                 | Value                               |
| ----------------------- | ----------------------------------- |
| Metric                  | CPUUtilization                      |
| Statistic               | Average                             |
| Period                  | 1 minute (with detailed monitoring) |
| Threshold type          | Static                              |
| Whenever CPUUtilization | Greater than 80                     |
| Evaluation period       | 1 datapoint                         |


Click **Next**.

**Important:** Basic EC2 monitoring publishes CPU metrics every 5 minutes. For a 1-minute period, enable Detailed Monitoring. Alternatively, keep Basic Monitoring and select a 5-minute period.

## **4. Configure SNS Email Notification**

**Step 4: Create SNS Topic**

Now we will configure email notifications.

1. Under **Notification**, select the alarm state: `In alarm`.
2. Select **Create new topic**.
3. Enter the following details:

| Setting        | Value              |
| -------------- | ------------------ |
| Topic name     | `ec2-cpu-alerts`   |
| Email endpoint | Your email address |

4\. Click **Create topic**.



**Step 5: Confirm Email Subscription**

This is a very important step!

1. Open your email inbox.
2. Find the email from AWS Notifications.
3. Open the email.
4. Click **Confirm subscription**.





Important

&#x20;If you don't confirm the email subscription, you will not receive SNS email notifications.



## **5. Configure Alarm Name**

**Step 6: Add Alarm Name**

Enter the following details:

| Setting     | Value                                      |
| ----------- | ------------------------------------------ |
| Alarm name  | `High-CPU-Alert-Day10`                     |
| Description | Alert when EC2 CPU utilization exceeds 80% |

Click **Next**, review your configuration, and click **Create alarm**.


Your alarm should now appear under CloudWatch → Alarms.

Initially, it may show `OK` or `INSUFFICIENT_DATA`, depending on the available metric data.

## **6. Test the Alarm – Generate High CPU Usage**

Now comes the interesting part!

We will intentionally increase CPU utilization on the EC2 instance and check whether CloudWatch detects it.

**Step 7: Connect to EC2**

1. Open the AWS EC2 Console.
2. Select your EC2 instance.
3. Click **Connect**.
4. Select **EC2 Instance Connect** or connect through SSH.
5. Open the terminal.


**Step 8: Install Stress Utility**

Because your lab uses Ubuntu, execute:

```
sudo apt update

sudo apt install stress -y
```

This installs the `stress` utility, which helps us generate artificial CPU load.

**Step 9: Generate High CPU Usage**

Execute:

```
stress --cpu 2 --timeout 300
```

What does this command mean?

| Command         | Meaning                         |
| --------------- | ------------------------------- |
| `stress`        | Generate artificial system load |
| `--cpu 2`       | Use 2 CPU workers               |
| `--timeout 300` | Run for 300 seconds (5 minutes) |



Lab Activity

&#x20;Your EC2 instance will now start performing additional CPU-intensive tasks.



**Tip:** Choose the number of CPU workers based on your EC2 instance size. For a 2-vCPU instance, `--cpu 2` is a reasonable starting point. On larger instances, use more workers if needed.

**Step 10: Monitor CPU Utilization**

While the stress command is running:

1. Open another browser tab.
2. Navigate to CloudWatch.
3. Select **Metrics → All Metrics**.
4. Select EC2 → Per-Instance Metrics.
5. Open CPUUtilization for your EC2 instance.
6. Observe the CPU utilization graph.



You should see CPU utilization increase.

If it crosses 80% for the configured evaluation period, the CloudWatch Alarm should change to ALARM.

## **7. Verify Email Notification**

**Step 11: Check Your Email**

Once CPU utilization crosses the configured threshold:

- CloudWatch Alarm changes from OK to ALARM.
- Amazon SNS receives the alarm notification.
- SNS sends an email to your subscribed email address.

Example notification:

**AWS CloudWatch Alarm Notification**

ALARM

**Alarm Name:** High-CPU-Alert-Day10

**Instance:** Your EC2 Instance ID

**Metric:** CPUUtilization

**Threshold:** Greater than 80%

**Current State:** ALARM

**Reason:** CPU utilization exceeded the configured threshold.

## **8. Verify Recovery – CPU Returns to Normal**

**Step 12: Stop Stress Testing**

After 5 minutes, the stress command will automatically stop.

You can also stop it manually using:

```
Ctrl + C
```

Now:

1. CPU utilization should decrease.
2. CloudWatch continues monitoring the metric.
3. Alarm changes from ALARM to OK after the configured recovery evaluation.
4. If you configured an OK notification action, SNS sends another email.



## **9. Expected Final Output**

Your practical lab should demonstrate the following flow:

## **CloudWatch CPU Alert Flow**

1. **Normal CPU utilization**

   30% CPU

   EC2 instance working normally.
2. **Generate CPU load**

   90% CPU (example)

   Stress utility increases CPU utilization.
3. **CloudWatch detects high CPU**

   CPU utilization crosses the 80% threshold.
4. **CloudWatch Alarm triggered**

   ALARM

   Alarm detects the threshold breach.
5. **SNS sends email**

   Administrator receives an alert.
6. **CPU returns to normal**

   OK

   Stress test ends and CPU utilization decreases.

## **10. Important Troubleshooting**

| Problem              | Solution                                                             |
| -------------------- | -------------------------------------------------------------------- |
| No email received    | Check SNS email subscription confirmation.                           |
| CPU not increasing   | Increase CPU workers according to instance size.                     |
| Alarm not triggering | Check threshold, period and evaluation settings.                     |
| No CPU graph         | Check that the EC2 instance is running and metric data is available. |
| Alarm remains ALARM  | Wait for recovery evaluation and fresh metric data.                  |

**Important:** This practical creates an email notification only. If you want AWS to launch additional EC2 instances automatically, you must separately configure an EC2 Auto Scaling Group, scaling policy, and CloudWatch alarm integration. An alarm alone does not launch instances.

## **Student Practical Checklist**

**Lab progress**

# **0/12**

Launch or select an Ubuntu EC2 instance

Open CloudWatch

Select EC2 CPUUtilization metric

Create alarm with CPU > 80%

Create SNS topic ec2-cpu-alerts

Confirm SNS email subscription

Create High-CPU-Alert-Day10 alarm

Install stress utility on EC2

Generate CPU load using stress

Verify CloudWatch ALARM state

Check email notification

Stop stress and verify OK state

Reset checklist

**AWS Documentation:** [Creating CloudWatch alarms that send email notifications](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html?utm_source=chatgpt.com).

**Teaching tip:** Ask students to intentionally increase CPU utilization and wait for the email. This makes the relationship between EC2, CloudWatch, CloudWatch Alarms, and SNS very easy to understand.
