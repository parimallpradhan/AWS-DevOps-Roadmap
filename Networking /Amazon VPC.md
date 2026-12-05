<img width="99" height="99" alt="image" src="https://github.com/user-attachments/assets/fae0524c-b614-4b96-8762-436ca52c9c3e" />

# **Amazon VPC – Virtual Private Cloud | Networking**

# **WHAT IS IT?**

Amazon VPC (Virtual Private Cloud) is your own private network inside AWS where you can launch AWS resources such as EC2 instances, databases and applications.

You control:

- IP address ranges.
- Public and private subnets.
- Network traffic and routing.
- Security and access rules.

<img width="579" height="395" alt="image" src="https://github.com/user-attachments/assets/8a30efa3-dfcf-4987-a5c4-c2167bb3ba47" />



**Simple Example:**

Imagine you purchase a house and build a boundary wall around it. Inside your house, you decide:

- Which rooms are accessible to everyone.
- Which rooms are private.
- Who can enter and leave.
- Which doors should remain locked.

Similarly, Amazon VPC creates an isolated network in AWS where you control how your resources communicate with each other and the internet.

[Understanding AWS Cloud Infrastructure: A Practical Beginner’s Walkthrough | by Kiradsahil | Medium](https://images.openai.com/static-rsc-4/ZS9ypi_VfWcuLqFmrdLIUX6XcRJxUNvI1WjEh0pvFNvYFfSW2Qif0ahRFji-BzoUXNmBvLnP1FaNYNooPFQoZOKVknXiMERjkYTkwFVI9SxRchwnWhN1VWSqnf8-R-t26Z6OH1f3tInLjA67ofafYGtWIYVXDzO4kKAfrSmLZvA?purpose=inline)

[medium.com](https://medium.com/%40kiradsahil882/understanding-aws-cloud-infrastructure-a-practical-beginners-walkthrough-7473d539f2a6?utm_source=chatgpt.com)

**WHY DO WE USE IT?**

We use Amazon VPC to securely manage our AWS resources and control network communication.

| Reason                  | Simple Explanation                                                    |
| ----------------------- | --------------------------------------------------------------------- |
| Network Isolation       | Keeps your AWS resources inside your own virtual network.             |
| Security                | Controls who can access your servers and databases.                   |
| Public & Private Access | Makes web servers public while keeping databases private.             |
| Traffic Control         | Controls how network traffic enters, leaves and moves inside the VPC. |
| Resource Communication  | Allows EC2, databases and other services to communicate securely.     |

**Real-Time Example:**

Imagine you are running an online shopping website.

- Customers should access your website.
- Your web server should communicate with the database.
- Customers should NOT directly access your database.

Using VPC:

- Web server is placed in a Public Subnet.
- Database is placed in a Private Subnet.
- Only authorized resources can communicate with the database.

This helps protect sensitive customer information.

**WHEN TO USE IT**

Use Amazon VPC whenever you want to run AWS resources with controlled network access and security.

**Examples:**

1. **Hosting a Website:** Keep web servers accessible to customers and databases private.
2. **Running Applications:** Allow application servers to communicate securely with databases.
3. **Enterprise Applications:** Separate development, testing and production environments.
4. **Secure Infrastructure:** Control which resources can communicate with the internet.

**Simple Rule:** Whenever you create production infrastructure in AWS, VPC networking is an important foundation.

**KEY COMPONENTS**

Let's understand the important components of Amazon VPC in simple language.

[Deploy Highly Available and Secure 2-Tier Application on AWS | by Usman Barakat | Medium](https://images.openai.com/static-rsc-4/TKsrgumnmjDkuc0Pn_xdKo_-lZliEErKwjdWjfMzQpiiUdp-AHKxaAoUVcYwOcD89gNUq-AS4U_kB2mGmujBqqNfftNrlaKobRDqQXJSK4qDR4pVoOIWRQtWLS866TbzFsn-N0AbX6LUhPqvwGkrMjLYc6XFlYwAbrNJZDGcj3U?purpose=inline)

**1. Subnets**

A subnet is a smaller network inside a VPC.

- Public Subnet: Resources that need direct internet connectivity.
- Private Subnet: Resources that should not be directly accessible from the internet.

**Example:** Web server in a public subnet and database in a private subnet.

[Route Tables -  Scaler Topics](https://images.openai.com/static-rsc-4/ITDDpW2e-utPfnohV1wgNyQUnc_BPXseWikJxzv6HHhun48N1I1aoCcT6ivhnrrrUjFphf_NKENUA4yjKU3my44W2MEJLxaVij5iuysUU7-vO3KhwBCihwVfLsyuiRVrv0gp8HWSjvjg4topixcxXVqXWsxIIj6TfD8qWbz624c?purpose=inline)

**2. Route Tables**

Route tables decide where network traffic should go.

**Example:** When a user accesses your website, the route table helps direct internet traffic through the Internet Gateway.

Think of it as a GPS that decides the correct path for network traffic.

[Network Services | AWS](https://images.openai.com/static-rsc-4/Gbl0qcAUQM5DfY_MtzzayOtjasPdzL_ZhrLu49AgnKwjSPjE8Wkv7e9Y7v3sKX9V1zlvcQca1WoL3kjN82gjIR5fsqj8RdbA-NRELjvDwUqBzm_oCo53pvV_FilZUAY1Dam7EiiR2HhLKWELof3Qo0BIOEOVuXtfrRqjWPUKhfg?purpose=inline)

**3. Internet Gateway (IGW)**

An Internet Gateway allows communication between your VPC and the internet.

**Example:** Customers access your public EC2 web server through the internet using an Internet Gateway.

Without an IGW and a suitable route, a public subnet cannot communicate directly with the internet.

[AWS Networking:  VPC, Internet Gateway, NAT Gateway, Route Table, Network ACL, Security Group, and Endpoints.](https://images.openai.com/static-rsc-4/bP59t3-cJR6oT8reZQ0UEJ2ZqcD_LOtnKwMx-6nbhX9CHJMR5Ojwn9j4p9UMX8ekFPkITe_nGf5epkWL-5juI1nuQ_WakXMhp8CeAqbQLxZRx26zUFpjcoecDQBB5_poC0deb8I0Ae_UH0cnmuAjGhV-szEqX0L_yvb78o9uIN8?purpose=inline)

**4. NAT Gateway**

NAT Gateway allows resources in a private subnet to initiate connections to the internet without allowing unsolicited internet connections directly to those resources.

**Example:** A private EC2 instance needs to download software updates. It uses a NAT Gateway to access the internet.

The internet cannot directly initiate a connection to that private EC2 instance through the NAT Gateway.

[Amazon EC2- Elastic Compute Cloud | by Nidhi Ashtikar | Medium](https://images.openai.com/static-rsc-4/fkTDYMGWLfXANOvct9k1_l0RsqtZq7OItnhUJpW5V45PLiSicuSy5DOADDfY_OJ8GJrLcR28AXYkaahLTH9jYQR12kK2sojp_wirFZyiLKJZGBhQ_xc0KnojBUGj-k-h2LXE85kCPu77AQZWYo60-aR93jw4SXu-zPiiIxn4tBM?purpose=inline)

**5. Security Groups**

Security Groups act like a virtual firewall for resources such as EC2 instances.

They control:

- Inbound traffic (incoming).
- Outbound traffic (outgoing).

**Example:** Allow HTTP traffic on port 80 so customers can access your website.

[Amazon VPC のインフラストラクチャセキュリティ - Amazon Virtual Private Cloud](https://images.openai.com/static-rsc-4/uPed2tBKHNmMaw5vr7lYqOauubqfBqpflHK1ChKUSTT4F9UxH5T4_Yjbe8a3OSYrRi66SgSQM2nb4gy6s3u3oi6-ndgxlpCTklEEYzVGgLdeqT5UUwol4ZqZKmqVZfBPkvf92B5GCjzjBxgVLNbkjpcreJ3Ei6tbo_PAN2q0uwY?purpose=inline)

**6. Network ACL (NACL)**

NACL acts like a firewall at the subnet level.

It controls inbound and outbound traffic for the entire subnet.

**Example:** Allow HTTP traffic and deny traffic from a particular IP address.

Unlike Security Groups, NACLs are stateless, meaning inbound and outbound rules are evaluated separately.

**Important Difference: Security Group vs NACL**

| Feature    | Security Group       | NACL                    |
| ---------- | -------------------- | ----------------------- |
| Works at   | Instance level       | Subnet level            |
| Stateful   | Yes                  | No                      |
| Rules      | Allow rules only     | Allow and Deny          |
| Applies to | Associated resources | All resources in subnet |

**USE CASES**

**1. Three-Tier Web Application**

Imagine an online shopping application with three layers:

- Web Tier: Handles customer requests.
- Application Tier: Processes business logic.
- Database Tier: Stores customer information.

How VPC helps:

- Web servers are placed in public subnets.
- Application servers are placed in private subnets.
- Database servers are placed in private subnets.

Customers can access the website, but they cannot directly access the database.

[GitHub - bgcodehub/aws-three-tier-web-architecture · GitHub](https://images.openai.com/static-rsc-4/uAfiAeuz2hTxzdP7K3b-DL_KlfBZi0gSoy-gTSF8nC0wF4AyMu1FncXKkNw26BJd_aKUuuRVCZermOxY9Rk1j_hRaEjxsuQ5Bd2W1ll8Sf-7W6_KU6XALfH2Vzn89DC7p_X4PgpCs16ivxZS_rKetMfFSSTnjUvCWVMANNhhwgc?purpose=inline)

[github.com](https://github.com/bgcodehub/aws-three-tier-web-architecture?utm_source=chatgpt.com)

**2. Safe Outbound Internet Access**

Imagine your company has an EC2 instance in a private subnet.

The server needs to download security updates from the internet.

But you don't want to make the server publicly accessible.

Solution:

- Keep EC2 inside the private subnet.
- Create a NAT Gateway in a public subnet.
- Configure the private subnet route table to send internet-bound traffic through NAT Gateway.

Now the private EC2 instance can access the internet without having a direct public internet connection.

[notes.kodekloud.com](https://notes.kodekloud.com/docs/AWS-Certified-Developer-Associate/Networking-Fundamentals/NAT-Gateway/page?utm_source=chatgpt.com)

**3. Environment Isolation**

Imagine your company has three environments:

- Development (Dev): Developers test new features.
- Testing (Test): QA team tests the application.
- Production (Prod): Real customers use the application.

Using separate VPCs:

- Dev VPC for development resources.
- Test VPC for testing resources.
- Prod VPC for live application resources.

This helps prevent development or testing activities from affecting the production environment.

[Architecting HIPAA-Compliant Cloud-Native AI/LLM Services on AWS](https://images.openai.com/static-rsc-4/W0DV-n2oBpna79ecV3H2GrB0HCHNk1HDQ0JVUtEaeKNXZSYqjW9lB_4Uhp-9ZaypzCJB0GbemwNVSff25EQMB_vWIwrh_6Gh4O6vJbt1zdtSOj3CNzizf_fOE0w5nJaaz27vHHjZdPsCHR4WZs0XyhcQCNw7yCuY_eNvGBRDluE?purpose=inline)

[nexusnotes.co](https://www.nexusnotes.co/p/architecting-hipaa-compliant-cloud?utm_source=chatgpt.com)

**HANDS-ON LAB**

**Objective:** Create an Amazon VPC with one public subnet and one private subnet.

Beginner-friendly practical lab

**Step 1: Create a VPC**

1. Open AWS Management Console.
2. Search for VPC.
3. Navigate to Your VPCs.
4. Click Create VPC.
5. Select VPC only.
6. Enter:

| Setting   | Value        |
| --------- | ------------ |
| Name      | My-Demo-VPC  |
| IPv4 CIDR | 10.0.0.0/16  |
| IPv6      | No IPv6 CIDR |
| Tenancy   | Default      |

Click Create VPC.

**Step 2: Create Public Subnet**

1. Navigate to Subnets.
2. Click Create subnet.
3. Select My-Demo-VPC.
4. Enter:

| Setting           | Value         |
| ----------------- | ------------- |
| Name              | Public-Subnet |
| Availability Zone | ap-south-1a   |
| IPv4 CIDR         | 10.0.1.0/24   |

Click Create subnet.

**Step 3: Create Private Subnet**

Repeat the process:

| Setting           | Value          |
| ----------------- | -------------- |
| Name              | Private-Subnet |
| Availability Zone | ap-south-1b    |
| IPv4 CIDR         | 10.0.2.0/24    |

Click Create subnet.

**Step 4: Create and Attach Internet Gateway**

1. Navigate to Internet Gateways.
2. Click Create Internet Gateway.
3. Name it `My-IGW`.
4. Click Create.
5. Select the IGW.
6. Click Actions → Attach to a VPC.
7. Select `My-Demo-VPC`.

**Step 5: Configure Public Route Table**

1. Navigate to Route Tables.
2. Create a route table named `Public-RT`.
3. Select `My-Demo-VPC`.
4. Open Routes → Edit routes.
5. Add:

| Destination | Target                    |
| ----------- | ------------------------- |
| 10.0.0.0/16 | local                     |
| 0.0.0.0/0   | Internet Gateway (My-IGW) |

6. Save changes.
7. Open Subnet Associations.
8. Associate `Public-Subnet`.

**Step 6: Configure Private Route Table**

1. Create another route table named `Private-RT`.
2. Select `My-Demo-VPC`.
3. Keep the default local route:

| Destination | Target |
| ----------- | ------ |
| 10.0.0.0/16 | local  |

4\. Associate `Private-Subnet`.

For this basic lab, do not add a NAT Gateway. The private subnet will not have direct internet access.

**Step 7: Enable Public IP Assignment**

1. Navigate to Subnets.
2. Select `Public-Subnet`.
3. Click Actions → Edit subnet settings.
4. Enable Auto-assign public IPv4 address.

**Final Architecture**

[Part 7. How to Set Up Networking](https://images.openai.com/static-rsc-4/aHT802GuShOLH1GDOqbzvhDEQL3tGVvLkCXmihbLrq74I4jq3fg9IACm9qMBpnLQMbRvSXB5VRTyqsrWXj1-_tn6Hg97hP2562DSCKj72DImBx-sdhFRJVikApNSBGhhICquNGURbJ9Ml7eTlxuu6IcWwcESa0eII9vK655nfvE?purpose=inline)

[books.gruntwork.io](https://books.gruntwork.io/books/fundamentals-of-devops/setup-networking-vpc-vpn-dns?utm_source=chatgpt.com)

Lab completed

**Expected Result:**

- VPC successfully created.
- Public and private subnets created.
- Internet Gateway attached.
- Public route table configured.
- Private route table configured.
- Public and private subnet associations completed.

Note: A subnet is considered public when its route table has a route to an Internet Gateway. For an EC2 instance to be reachable from the internet, it also needs a public IPv4 address or Elastic IP and appropriate Security Group/NACL rules.

**INTERVIEW Q&A**

**1. What is Amazon VPC?**

Amazon VPC is a logically isolated virtual network in AWS where we can launch resources and control IP addresses, subnets, routing and network security.

**2. What is the difference between a Public Subnet and a Private Subnet?**

- Public Subnet: Has a route to an Internet Gateway.
- Private Subnet: Does not have a direct route to an Internet Gateway.

**Example:** Web servers are commonly placed in public subnets, while databases are placed in private subnets.

**3. What is an Internet Gateway?**

An Internet Gateway allows communication between resources in a VPC and the internet when the necessary routes and public IP addressing are configured.

**4. What is a NAT Gateway?**

A NAT Gateway allows instances in private subnets to initiate outbound internet connections without allowing unsolicited inbound connections from the internet.

**5. What is a Route Table?**

A route table contains rules that determine where network traffic should be directed.

**6. What is a CIDR Block?**

CIDR defines the IP address range of a network.

Example: `10.0.0.0/16` provides a large private IP address range for a VPC.

**7. What is the difference between Security Groups and NACL?**

Security Groups work at the resource level and are stateful. NACLs work at the subnet level and are stateless.

**8. Can we create multiple subnets inside one VPC?**

Yes. We can create multiple public and private subnets inside one VPC across different Availability Zones.

**9. Can two VPCs communicate with each other?**

Yes. We can connect two VPCs using VPC Peering, Transit Gateway or other supported networking solutions.

**10. Can a private subnet access the internet?**

Yes. A private subnet can access the internet through a NAT Gateway, provided the route table is configured correctly.

**11. What is the default VPC?**

AWS automatically creates a default VPC in each Region (where supported), allowing users to launch resources without creating a VPC manually.

**12. What happens if we delete an Internet Gateway?**

Resources in the VPC will no longer have internet connectivity through that Internet Gateway. Internal VPC communication can still work.

**One important concept to remember for your students:**

**How all VPC components work together**

**Internet / Customers**

**Internet Gateway**

Entry and exit point for internet traffic

**Amazon VPC – 10.0.0.0/16**

**Public Subnet**

**Web Server**

10.0.1.0/24

**Private Subnet**

**Database**

10.0.2.0/24

Route tables control traffic. Security Groups and NACLs control access.

Conceptual architecture for teaching purposes.

**Easy way to remember:**

- VPC = Your private network.
- Subnet = Smaller network inside VPC.
- Route Table = Traffic direction.
- Internet Gateway = Internet connectivity.
- NAT Gateway = Private subnet outbound internet access.
- Security Group = Resource-level firewall.
- NACL = Subnet-level firewall.
