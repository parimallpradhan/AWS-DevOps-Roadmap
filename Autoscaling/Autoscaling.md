# **AWS Auto Scaling**

## **1. WHAT IS IT?**

**AWS Auto Scaling** is an AWS service that automatically increases or decreases the number of resources based on application demand.

In simple words, Auto Scaling automatically adds EC2 instances when traffic increases and removes unnecessary instances when traffic decreases.


<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/74929b2c-9aa6-4782-b9ce-34981cc93ca8" />


**Example:**

- Normal traffic: 2 EC2 instances are running.
- High traffic: Auto Scaling launches 2 additional EC2 instances.
- Low traffic: Auto Scaling terminates unnecessary instances.

This helps maintain application availability and control infrastructure costs.

## **2. WHY DO WE USE IT?**

We use Auto Scaling for the following reasons:


<img width="903" height="62" alt="image" src="https://github.com/user-attachments/assets/85d79aae-4d65-4715-96f2-e0c4488b1a26" />


1. **High Availability:** Automatically replaces unhealthy EC2 instances.
2. **Cost Optimization:** Removes unnecessary EC2 instances when traffic decreases.
3. **Automatic Scaling:** Adds or removes instances based on application demand.
4. **Fault Tolerance:** Maintains the required number of healthy instances.
5. **Performance:** Helps applications handle unexpected traffic increases.
6. **Reduced Manual Work:** No need for administrators to manually launch or terminate instances.

## **3. KEY COMPONENTS**

[Auto Scaling Group trên AWS - Viblo](https://images.openai.com/static-rsc-4/Zh6rup_Ks5EDW44f2ZGz-bWpA2hWfKKxYswqAwWlUxF5W_upsI8lrJmYxnp676OCDJLcAH_jFUHYtuCzzfQL86CQ8gx6cer01sRy5C0EN6kl4x-VyT7hCU2apgxqFspjOzZAWMUgUubF3GhZ4KaMrjRVkTRMvkjScqYbTp6bWL4?purpose=inline)

**1. Launch Template**

Contains the configuration required to launch EC2 instances.

- AMI ID
- Instance type
- Key pair
- Security groups
- Storage configuration

[Cloud Icons | Amazon EC2 Auto Scaling](https://images.openai.com/static-rsc-4/RV5RCQ_JE1SDHjcuOSxUsM5P_aKaQKB4EfreRAJF_jAXkGlJ5FKP2Frfnwkd1qklhJo7AbnWi_C_J2GqCYTl97zIqL0xkDlmnlC5rIhFWE7qSbgnRp3KmgdBuIrvcHfAq9xTLdOmJM3p7MaqeGcl8if8xtdMDXFu7rpeR7r9NQg?purpose=inline)

**2. Auto Scaling Group (ASG)**

Manages a collection of EC2 instances and maintains the required capacity.

Example: Minimum 1, Desired 2, Maximum 5.

[What is AWS CloudWatch?](https://images.openai.com/static-rsc-4/PwwWGahzuUjQkCpZeDZO6of9qKfx7v_MBOMYB49a0J7TeQgZME05YNIdoh75INe1zj5_aAxFRdJ1XA0OhhevqXDrlsLkoSJcCVQi2ne-ZlSHh3QUJpVIJ25jrhAp6CayAajtav2pJYMq7lr0gMObYP_yhSzGKZQ1dLSKdgTYfE8?purpose=inline)

**3. CloudWatch**

Monitors EC2 metrics such as CPU utilization and triggers scaling actions through alarms.

[List of AWS Icons | EdrawMax](https://images.openai.com/static-rsc-4/Uv5HBDJYyBFHisCIRFYDwHbak1g7Fvw7yDvTwgj8gv1GuE8L3f6ZyEaJVYCWoUvIYiELHxBglYGUq9pKn30TyVr4xxb2XR64I_g4uhX0E1QvbpPB-ZcENzmDFNKLfktrvoydmuY75Qu_5EZBjIPBneie7BEcYicO7F0RcnKnpgI?purpose=inline)

**4. Scaling Policies**

Define when and how Auto Scaling should add or remove instances.

- Target Tracking Scaling
- Step Scaling
- Simple Scaling
- Scheduled Scaling

## **AWS Auto Scaling – Scaling Policies**

In simple language, **Auto Scaling policies tell AWS when to add more EC2 instances and when to remove extra EC2 instances.**

Imagine an e-commerce website:

- Normal traffic: 1,000 users → 2 EC2 instances are enough.
- Diwali sale: 50,000 users → 6 EC2 instances may be required.
- After the sale: traffic decreases → extra EC2 instances can be removed.

A scaling policy defines the rules for this process.

There are four common scaling policy types:

[How Auto Scaling Works in AWS](https://images.openai.com/static-rsc-4/bOfe-Qu29nIWERl_xLgZu4bs3qEh-Ym9vGJmvj36RjNgBsYpivix34Cblx2KSqTH2xQglC1y5QkxmWPC1GgnM7HNfcaj-D9ZsMC9Mvbmm5cclI7X7PZHsQNhq4unNjyA3L_iaagjFLYCFl6EFr730XkVWLnnULjwVeP_AvylQrI?purpose=inline)

[Scaling Auto Scaling Groups with Multiple Step Scaling Policies in Terraform](https://images.openai.com/static-rsc-4/z5580J0XmFGQaapqyc4TFSwHq5Jia9BYNWrDPM1ASDNAiqFOfmA7PoXMPnAZ36gCHFtFg6Nkl3CAaRXFQo1wARrLqy4yk8rNTIpPYDljt3se0SqKVIw7JetdGM-SjWSl5nJNV11kOUqXmx-GQ35rdIw1_YcLuchp-7qGVqD8n2o?purpose=inline)

[EC2 Auto Scaling Group Simple Scaling policy with AWS CLI | by Sourav Karmakar | Medium](https://images.openai.com/static-rsc-4/IgckJmAI4JZ8ckctBW6zD9D6-BWKEyM48uOulVCp6kjzqLX8zhynj3_cfDcfnD5H6f6vIukvPpdlIBkTLznWUOFcgbAbumxd-XBgfejBZFdTZu662hZlSy_LGgI7DXQDb8wFBAHHgG5cQTxkPNqAQveegBs2NHvP5zORiOWzOVw?purpose=inline)

5

## **1. Target Tracking Scaling**

Most commonly used

**Concept:** Maintain a particular metric at a target value.

You tell AWS: "Keep the average CPU utilization around 50%."

AWS automatically adds or removes EC2 instances to maintain that target.

[How Auto Scaling Works in AWS](https://images.openai.com/static-rsc-4/bOfe-Qu29nIWERl_xLgZu4bs3qEh-Ym9vGJmvj36RjNgBsYpivix34Cblx2KSqTH2xQglC1y5QkxmWPC1GgnM7HNfcaj-D9ZsMC9Mvbmm5cclI7X7PZHsQNhq4unNjyA3L_iaagjFLYCFl6EFr730XkVWLnnULjwVeP_AvylQrI?purpose=inline)

[techopsexamples.com](https://www.techopsexamples.com/p/how-auto-scaling-works-in-aws?utm_source=chatgpt.com)

### **Example**

| Average CPU          | Auto Scaling action    |
| -------------------- | ---------------------- |
| CPU increases to 80% | Add EC2 instances      |
| CPU stays around 50% | Maintain capacity      |
| CPU decreases to 20% | Remove extra instances |

**Real-world use case:** An e-commerce website wants to maintain CPU utilization around 50% throughout the day.

**Remember:** You set the target. AWS manages the scaling automatically.

## **2. Step Scaling**

**Concept:** Scale by different amounts depending on how much the metric exceeds or falls below a threshold.

You define multiple steps or ranges.

[Scaling Auto Scaling Groups with Multiple Step Scaling Policies in Terraform](https://images.openai.com/static-rsc-4/z5580J0XmFGQaapqyc4TFSwHq5Jia9BYNWrDPM1ASDNAiqFOfmA7PoXMPnAZ36gCHFtFg6Nkl3CAaRXFQo1wARrLqy4yk8rNTIpPYDljt3se0SqKVIw7JetdGM-SjWSl5nJNV11kOUqXmx-GQ35rdIw1_YcLuchp-7qGVqD8n2o?purpose=inline)

[shiftasia.com](https://shiftasia.com/community/scaling-auto-scaling-groups-with-multiple-step-scaling-policies-in-terraform/?utm_source=chatgpt.com)

### **Example**

Suppose CPU utilization exceeds 60%.

| CPU utilization | Action    |
| --------------- | --------- |
| 60%–70%         | Add 1 EC2 |
| 70%–85%         | Add 2 EC2 |
| Above 85%       | Add 3 EC2 |

If CPU utilization decreases, you can configure scale-in steps as well.

**Real-world use case:** During a sale, traffic increases gradually or suddenly. The company wants to add more instances based on the severity of the traffic.

**Remember:** Bigger problem = bigger scaling action.

## **3. Simple Scaling**

**Concept:** Perform one scaling action when a CloudWatch alarm is triggered.

Simple Scaling typically uses a cooldown period after the scaling action, during which Auto Scaling waits before another simple scaling action.

[EC2 Auto Scaling Group Simple Scaling policy with AWS CLI | by Sourav Karmakar | Medium](https://images.openai.com/static-rsc-4/IgckJmAI4JZ8ckctBW6zD9D6-BWKEyM48uOulVCp6kjzqLX8zhynj3_cfDcfnD5H6f6vIukvPpdlIBkTLznWUOFcgbAbumxd-XBgfejBZFdTZu662hZlSy_LGgI7DXQDb8wFBAHHgG5cQTxkPNqAQveegBs2NHvP5zORiOWzOVw?purpose=inline)

[souravkarmakar96.medium.com](https://souravkarmakar96.medium.com/ec2-auto-scaling-simple-scaling-policy-with-aws-cli-2dad6db3cfa3?utm_source=chatgpt.com)

### **Example**

You configure:

- CPU utilization greater than 70%
- Action: Add 1 EC2 instance
- Cooldown: 300 seconds

When CPU exceeds 70%, Auto Scaling adds one instance.

Then it waits for the cooldown period before another simple scaling action.

**Real-world use case:** A small application needs a basic rule to add one EC2 instance when CPU becomes high.

**Remember:** One alarm → one scaling action → cooldown.

## **4. Scheduled Scaling**

**Concept:** Scale EC2 instances at a specific date and time.

This is useful when you already know when traffic will increase or decrease.

[When Traffic Spikes Stop Being Incidents: A Practical Guide to AWS Auto Scaling | by Vishal | Medium](https://images.openai.com/static-rsc-4/YJPeo67d8cTwY9DDObwQ_EoqvLlIgyi4dsCeCvA7UQb5C64oaQRP6UQYZ_VWoD1qkgOubVZ5rUZe6PT8I0gPzVPpGaFr6oXvvqJCuGuU-X8HIgCRsXZNlvNKBuOXnbqCk8W-Az5AiqBp1LTgqNKpGH31iLQYzHTBk_0f_Px_Nkw?purpose=inline)

[medium.com](https://medium.com/%40vishal2159/when-traffic-spikes-stop-being-incidents-a-practical-guide-to-aws-auto-scaling-69be98260d15?utm_source=chatgpt.com)

### **Example**

An online shopping website expects more customers every evening.

| Time  | Desired EC2 capacity        |
| ----- | --------------------------- |
| 9 AM  | 2 EC2 instances             |
| 6 PM  | Increase to 5 EC2 instances |
| 11 PM | Reduce to 2 EC2 instances   |

AWS changes the desired capacity according to the schedule.

**Real-world use case:** A company expects high traffic during office hours, a daily sale, or a planned event.

**Remember:** Known time → scheduled scaling.

## **Quick comparison**

| Policy            | How it works                                    | Best suited for                           |
| ----------------- | ----------------------------------------------- | ----------------------------------------- |
| Target Tracking   | Maintains a target metric                       | Normal applications with changing traffic |
| Step Scaling      | Scales by different amounts based on thresholds | Different levels of traffic spikes        |
| Simple Scaling    | Performs a scaling action with cooldown         | Basic, older-style scaling configuration  |
| Scheduled Scaling | Scales at a predefined time                     | Predictable traffic patterns              |

### **Easy way to remember**

- **Target Tracking:** Maintain a target.
- **Step Scaling:** Scale in steps.
- **Simple Scaling:** One action, then cooldown.
- **Scheduled Scaling:** Scale at a scheduled time.

For a modern AWS application, Target Tracking is often a good starting point because AWS automatically adjusts capacity to maintain the configured metric.

**5. Availability Zones**

Distributes EC2 instances across multiple Availability Zones to improve availability.

[AWS EC2 3/3 Health Checks Explained — What It Means and Why It Matters | by Partha Patnaik | Medium](https://images.openai.com/static-rsc-4/CRL0cC-tRIJP2v-QI9gSaKKWI33XWm00rpqRRBMKx_TO8rv5-cHiqJA-d8YK3NUb7ljgt1JglPE4iYrNRjGWml87POfiY1DOa5eOkY9nGMmblA-7xinniV_zeY6X5YdnJRxi1EMz2qj0froUv1l3zG9456CABdF0Ra-yMXcAyfc?purpose=inline)

**6. Health Checks**

Monitors instance health. If an instance becomes unhealthy, Auto Scaling can terminate and replace it.

## **4. WHEN TO USE AUTO SCALING?**

Use Auto Scaling when traffic is variable or unpredictable and the application must remain highly available.

Typical situations:

- Application traffic increases during business hours.
- E-commerce websites experience sudden traffic spikes.
- Applications need automatic recovery from instance failures.
- Infrastructure needs to scale according to demand.
- Organizations want to optimize AWS infrastructure costs.

## **5. AUTO SCALING: USE CASES**

### **Use Case 1: Festival Sale Traffic**



**Scenario:**

An e-commerce company runs a Diwali sale. Normally, 1,000 users access the website, but during the sale, traffic increases to 50,000 users.

**Without Auto Scaling:**

- Existing EC2 instances become overloaded.
- Website response becomes slow.
- Customers experience application failures.

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/dde14d5b-7431-48c1-a2e2-a456a84fb781" />


**With Auto Scaling:**

- Automatically launches additional EC2 instances.
- Distributes traffic across available instances using an Application Load Balancer.
- Removes additional instances when traffic decreases.


<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/34183291-d2bc-4c95-a4b2-91c17f23ffd4" />


### **Use Case 2: Self-Healing Fleet**

[Achieving Zero-Downtime Deploys on Amazon EC2 Instances | by Clearwater Analytics Engineering | cwan-engineering | Medium](https://images.openai.com/static-rsc-4/9MzPxeDFHsVZOt-N1f1mKeDLip8_pGwJ3Ms7z2lZZJzmy5jl8tF3TjGEDVKpVwbyV4SbhwnY7_6PtcTwlOCBLXPmCnHSYmE2wsTZ-XSeLos1krm1OH-AJ8tx_BHvZlLWAz06HIBXp1TEBZvAa1IUnS_oSNcWfqX8pLzYNYM0guo?purpose=inline)

[medium.com](https://medium.com/cwan-engineering/achieving-zero-downtime-deploys-on-amazon-ec2-instances-50731f9d7df0?utm_source=chatgpt.com)

**Scenario:**

An application runs on 3 EC2 instances. Suddenly, one EC2 instance becomes unhealthy.

**Without Auto Scaling:**

- Administrator must identify the issue.
- Manually terminate and launch another EC2 instance.

  <img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/fabf17ec-70c6-4637-bc18-9af6f46f535b" />


**With Auto Scaling:**

- Detects the unhealthy instance.
- Terminates the unhealthy instance.
- Automatically launches a replacement EC2 instance.
- Maintains the desired capacity.

### **Use Case 3: Scheduled Scaling**

[When Traffic Spikes Stop Being Incidents: A Practical Guide to AWS Auto Scaling | by Vishal | Medium](https://images.openai.com/static-rsc-4/YJPeo67d8cTwY9DDObwQ_EoqvLlIgyi4dsCeCvA7UQb5C64oaQRP6UQYZ_VWoD1qkgOubVZ5rUZe6PT8I0gPzVPpGaFr6oXvvqJCuGuU-X8HIgCRsXZNlvNKBuOXnbqCk8W-Az5AiqBp1LTgqNKpGH31iLQYzHTBk_0f_Px_Nkw?purpose=inline)

[medium.com](https://medium.com/%40vishal2159/when-traffic-spikes-stop-being-incidents-a-practical-guide-to-aws-auto-scaling-69be98260d15?utm_source=chatgpt.com)

**Scenario:**

A company's application is heavily used during office hours (9 AM–6 PM).

**With Auto Scaling:**

- 8:30 AM: Increase EC2 instances to 5.
- 9 AM–6 PM: Handle business traffic.
- 7 PM: Reduce EC2 instances to 2.
- Night: Maintain minimum infrastructure.

This helps reduce infrastructure costs.

## **6. HANDS-ON LAB: CREATE AN AUTO SCALING GROUP**

Beginner-friendly practical lab

**Objective:** Create an Auto Scaling Group with minimum 1, desired 2, maximum 3 EC2 instances and observe automatic scaling based on CPU utilization.

### **Architecture**

[EC2 Auto Scaling Group Simple Scaling policy with AWS CLI | by Sourav Karmakar | Medium](https://images.openai.com/static-rsc-4/IgckJmAI4JZ8ckctBW6zD9D6-BWKEyM48uOulVCp6kjzqLX8zhynj3_cfDcfnD5H6f6vIukvPpdlIBkTLznWUOFcgbAbumxd-XBgfejBZFdTZu662hZlSy_LGgI7DXQDb8wFBAHHgG5cQTxkPNqAQveegBs2NHvP5zORiOWzOVw?purpose=inline)

[souravkarmakar96.medium.com](https://souravkarmakar96.medium.com/ec2-auto-scaling-simple-scaling-policy-with-aws-cli-2dad6db3cfa3?utm_source=chatgpt.com)

### **Step 1: Create a Launch Template**

1. Open AWS Management Console.
2. Search for EC2.
3. Navigate to Launch Templates.
4. Click Create launch template.
5. Enter the following details:

| Configuration  | Value                               |
| -------------- | ----------------------------------- |
| Name           | Demo-Launch-Template                |
| AMI            | Amazon Linux                        |
| Instance Type  | t2.micro or eligible available type |
| Key Pair       | Select your key pair                |
| Security Group | Allow SSH and HTTP                  |
| Storage        | Default                             |

Click **Create launch template**.

### **Step 2: Create Auto Scaling Group**

1. Navigate to EC2 → Auto Scaling Groups.
2. Click Create Auto Scaling group.
3. Enter name: `Demo-ASG`.
4. Select the launch template created earlier.
5. Select your VPC.
6. Select at least two Availability Zones and suitable subnets.

### **Step 3: Configure Group Size**

Set the following values:

**Auto Scaling Group Configuration**

# **1**

Minimum

# **2**

Desired

# **3**

Maximum

These are the initial group capacity settings.

Click Create Auto Scaling Group.

### **Step 4: Configure Scaling Policy**

1. Open your Auto Scaling Group.
2. Navigate to Automatic Scaling.
3. Click Create dynamic scaling policy.
4. Select Target Tracking Scaling.
5. Metric: Average CPU Utilization.
6. Target value: 50%.
7. Instance warmup: Configure an appropriate value, such as 120 seconds.

Save the policy.

### **Step 5: Generate CPU Load**

Connect to one EC2 instance using SSH and execute:

```
sudo yum install stress -y
```

Generate CPU load:

```
stress --cpu 2 --timeout 600
```

This generates CPU load for 10 minutes.

If the average CPU utilization remains above the target, Auto Scaling can launch another instance, subject to its scaling behavior and capacity limits.

### **Step 6: Verify Auto Scaling**

Navigate to:

EC2 → Auto Scaling Groups → Demo-ASG → Instance Management

Observe:

- Initial: 2 EC2 instances.
- High CPU utilization: Additional EC2 instance may launch.
- Maximum: 3 EC2 instances.
- After CPU load decreases: Auto Scaling may terminate an unnecessary instance.

Expected Result

The Auto Scaling Group automatically maintains the required number of EC2 instances according to the configured scaling policy.

**Important:** For this lab, ensure your EC2 instance type supports the selected AMI and that your AWS account has sufficient EC2 quota. Remember to delete the resources after testing to avoid unnecessary charges.

## **7. AUTO SCALING: INTERVIEW Q&A**

**Q1. What is AWS Auto Scaling?**

AWS Auto Scaling automatically increases or decreases computing resources based on application demand.

**Q2. What is an Auto Scaling Group?**

An Auto Scaling Group is a logical group of EC2 instances that maintains the required number of instances.

**Q3. What are Minimum, Desired and Maximum capacities?**

- Minimum: Lowest number of instances allowed.
- Desired: Number of instances the group tries to maintain.
- Maximum: Highest number of instances allowed.

**Q4. What happens when an EC2 instance becomes unhealthy?**

Auto Scaling can terminate the unhealthy instance and launch a replacement to maintain the desired capacity.

**Q5. What is a Launch Template?**

A Launch Template contains the configuration required to launch EC2 instances, such as AMI, instance type, key pair and security groups.

**Q6. What is Target Tracking Scaling?**

It automatically adjusts the number of instances to maintain a target metric value.

Example: Maintain average CPU utilization around 50%.

**Q7. What is the difference between Scale Out and Scale In?**

- Scale Out: Adds more EC2 instances.
- Scale In: Removes unnecessary EC2 instances.

**Q8. What is Scheduled Scaling?**

Scheduled Scaling increases or decreases the number of instances at predefined times.

**Q9. What is the role of CloudWatch in Auto Scaling?**

CloudWatch monitors metrics such as CPU utilization and provides alarms that can trigger scaling policies.

**Q10. Can Auto Scaling work without an Application Load Balancer?**

Yes. An Application Load Balancer is not mandatory for Auto Scaling. However, it is commonly used to distribute application traffic across instances.

**Q11. What is the difference between Auto Scaling and Load Balancing?**

| Auto Scaling                    | Load Balancing                     |
| ------------------------------- | ---------------------------------- |
| Adds or removes instances       | Distributes incoming traffic       |
| Manages infrastructure capacity | Manages traffic distribution       |
| Maintains desired capacity      | Routes requests to healthy targets |

**Q12. What are the different types of scaling policies?**

- Target Tracking Scaling
- Step Scaling
- Simple Scaling
- Scheduled Scaling

## **8. REAL-TIME INTERVIEW EXAMPLE**

**Question: Explain how you implemented AWS Auto Scaling in your real-time project.**

**Answer:**

"In my e-commerce project, we hosted our application on AWS EC2 instances.

During normal business hours, the application handled moderate traffic using two EC2 instances.

During festival sales and promotional campaigns, traffic increased significantly, causing higher CPU utilization.

To handle this situation, we implemented the following architecture:

1. Created an EC2 Launch Template containing the application server configuration.
2. Created an Auto Scaling Group with minimum 2, desired 2 and maximum 6 instances.
3. Configured the Auto Scaling Group across multiple Availability Zones.
4. Integrated an Application Load Balancer to distribute incoming traffic.
5. Configured a Target Tracking Scaling Policy with a 60% average CPU utilization target.
6. Used CloudWatch metrics to monitor CPU utilization.
7. When traffic increased, Auto Scaling automatically launched additional EC2 instances.
8. When traffic decreased, Auto Scaling removed unnecessary instances.

As a result, the application could handle variable traffic without requiring manual EC2 provisioning, while maintaining availability and optimizing infrastructure costs."

## **9. IMPORTANT CONCEPT TO REMEMBER**

**How AWS Auto Scaling works**

1. **User traffic increases**

   More users access the application.
2. **CloudWatch monitors CPU**

   CPU utilization increases.
3. **Scaling policy triggers**

   Target Tracking determines that more capacity is needed.
4. **Auto Scaling launches EC2**

   Additional instances are created using the Launch Template.
5. **Load Balancer distributes traffic**

   New healthy instances become available to handle requests.
6. **Traffic decreases**

   Auto Scaling can scale in and remove unnecessary instances.

<img width="920" height="590" alt="image" src="https://github.com/user-attachments/assets/bfa77191-792f-413e-9845-0765eec13df8" />


**One-line interview explanation:**

AWS Auto Scaling automatically maintains application capacity by launching or terminating EC2 instances based on demand, helping achieve high availability, better performance and cost optimization.
