<img width="100" height="100" alt="image" src="https://github.com/user-attachments/assets/1172ed7f-b135-4d27-b04c-3105a554ebbf" />

# AWS IAM — Identity and Access Management

> Users | Groups | Policies | Roles | MFA | Least Privilege

<img width="635" height="300" alt="image" src="https://github.com/user-attachments/assets/89c7f9e5-bf63-44f0-9d7c-3c618e98e4b7" />

---

## WHAT IS IT?

IAM controls **who can sign in to AWS (authentication)** and **what they can do once inside (authorization)**.

IAM is used to manage users, groups, roles, and permissions in AWS so that the right person gets the right access to the right resources.:

<img width="979" height="452" alt="image" src="https://github.com/user-attachments/assets/a3fee787-ae75-4858-a807-dfc2043d94c2" />


## **IAM = Authentication + Authorization**

| Concept | Question it answers | Example |
|---|---|---|
| Authentication | **Who are you?** | Username + password, access key, MFA code |
| Authorization | **What are you allowed to do?** | Can view EC2, can start EC2, cannot terminate EC2 |

**Analogy (airport):** Passport check = authentication. Boarding pass = authorization (which flight you can board).

**Analogy (security guard):** Guard checks your ID = authentication. Guard checks whether you may enter the server room = authorization.

**Real-world problem:** A company has 10 employees. Developers should access EC2 but must not delete production resources. The Finance team should access billing but not EC2. IAM solves this by giving each team only the permissions its job needs.

<img width="1162" height="401" alt="image" src="https://github.com/user-attachments/assets/7eeaaacd-85d9-42ea-a819-0c8104449a82" />

```mermaid
flowchart LR
    A[Developers Group] --> B[Developer Policy] --> C[View / Start / Stop EC2<br/>No delete]
    D[Finance Group] --> E[Finance Policy] --> F[View Billing<br/>No EC2]
```
## WHY DO WE USE IT?

Gives **least-privilege access** with **no shared root password**. IAM itself is **free** (and global — no region selection).

| # | Reason | Meaning |
|---|---|---|
| 1 | Security | Protects the account from misuse and mistakes |
| 2 | Least privilege | Give only the access a job needs |
| 3 | Individual access | One login per person, never shared |
| 4 | Role-based access | Permissions follow the job role |
| 5 | Avoid root | Root has unlimited power, so lock it away |
| 6 | Audit | CloudTrail records who did what |

**Risk of a shared root login:** no accountability, no limits, and one leaked password exposes everything.

> Never use the root user for daily work.

---

## KEY COMPONENTS

**Users, groups, roles, policies (JSON), MFA, access keys**

```mermaid
flowchart TD
    P[Policy - JSON permissions] -->|attached to| U[User]
    P -->|attached to| G[Group]
    P -->|attached to| R[Role]
    G --> U
```

### 1. IAM User — one identity
Represents **one person or application**, with its own name and credentials (separate from root). A new user has **no permissions** until a policy is attached.

<img width="977" height="402" alt="image" src="https://github.com/user-attachments/assets/cafd1d0d-9088-411d-8458-05837e2a95fc" />


Three ways a user proves identity:

| Method | Used for |
|---|---|
| Console password | People signing in to the web console |
| Access keys | CLI, SDK or API calls (keep them secret) |
| MFA device | A second proof, e.g. an authenticator app |

### 2. IAM Group — a team of users
A collection of users that share permissions. Attach the policy **once to the group** instead of to every user.

- Every user in the group inherits its permissions
- A user can belong to many groups
- Groups **cannot** contain other groups
- Change the policy once and everyone is updated


<img width="987" height="372" alt="image" src="https://github.com/user-attachments/assets/5675009e-f5c8-4dee-bfd4-76b810660047" />




### 3. IAM Policy — the permission document
A **JSON document** that defines which actions are allowed or denied, and on which resources.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["ec2:DescribeInstances"],
      "Resource": "*"
    }
  ]
}
```

Read it as: **Allow → view EC2 → on all EC2 resources**.

| Element | Purpose | Example |
|---|---|---|
| Version | Policy language version (always `2012-10-17`) | `2012-10-17` |
| Effect | Allow or Deny | `Allow` |
| Action | Which operation | `ec2:StartInstances` |
| Resource | On which AWS resource (`*` = all) | `arn:aws:ec2:...` |
| Principal | Who gets access (used in role trust policies) | — |
| Condition | Only when... | Only from my IP |

> **Beginner tip:** Start with Effect + Action + Resource. Learn Principal and Condition later.

**Evaluation rule:** Default is **deny**. An **explicit Deny always beats any Allow**.

Example actions:

| Action | Meaning |
|---|---|
| `ec2:DescribeInstances` | View EC2 instances |
| `ec2:StartInstances` / `ec2:StopInstances` | Start / stop EC2 |
| `s3:GetObject` | Read objects from S3 |

**Three kinds of policies**

| Type | Description | Best for |
|---|---|---|
| AWS managed | Created and updated by AWS, e.g. `AmazonEC2ReadOnlyAccess` | Learning, common jobs |
| Customer managed | Written by you, reusable, e.g. `EC2-ReadOnly-Policy` | Production, least privilege |
| Inline | Embedded in one user/group/role; deleted with it | Rare one-off exceptions |

> Prefer **customer managed** policies: reusable and easy to audit.

### 4. IAM Role — temporary access
A role is **not a person**. A user, an AWS service or another account **assumes** it and receives **short-lived credentials**. No permanent password or access keys.


<img width="1167" height="402" alt="image" src="https://github.com/user-attachments/assets/5dce40d2-eca4-457c-9d71-366984ec564a" />


| Bad | Good |
|---|---|
| Access keys stored on EC2: they can leak and never expire | Attach a role: no keys stored, credentials are temporary and rotate automatically |

A role has two parts:
- **Trust policy** — who can assume it
- **Permissions policy** — what it can do

### 5. MFA — second proof
Multi-factor authentication adds a second proof after the password, so a stolen password alone is not enough.

- Something you **know** (password) + something you **have** (authenticator app / security key)
- Enable MFA on **root** and on **every IAM user**
- Delete root access keys; use root only for tasks that require it

### 6. Access keys
Long-term credentials (access key ID + secret) for CLI/SDK/API. Keep them secret and never embed them in servers. Prefer roles for AWS services.

### Quick comparison

| Component | Think of it as | Example | Remember |
|---|---|---|---|
| User | Person identity (employee badge) | `rahul` | Who |
| Group | Team / department | `Developers` | Which team |
| Policy | Permission letter | `EC2 ReadOnly` | What |
| Role | Temporary / service identity (visitor pass) | `EC2-Demo-Role` | Assume permissions |

**User vs Role**

| IAM User | IAM Role |
|---|---|
| Usually represents a person | Used by AWS services/applications or assumed identities |
| Long-term identity | Temporary credentials when assumed |
| Username/password or access keys | No permanent password |
| Example: Developer | Example: EC2 accessing S3 |

> Users get permissions from groups and policies. Services get them from roles.

---

## Use Cases

### 1. Developer access control
Developers can use EC2 but **cannot delete production S3 buckets**.

Real company example:

| Group | Policy | Grants |
|---|---|---|
| Developers | EC2 Developer Policy | Start / Stop EC2 |
| Testers | EC2 ReadOnly | View EC2 |
| Operations | Admin Policy | Manage all AWS |

A new hire joins a group and gets the right access on day one, with no custom setup.

### 2. EC2 role to reach S3
Attach a role so apps read S3 **without stored access keys**.

```
EC2 Instance → assumes → IAM Role → has → S3 Read Policy → allows → S3 Bucket
```

### 3. MFA for admins
Require multi-factor authentication for privileged users, so a leaked password alone cannot compromise the account.

---

## USE IT WHEN

**Always.** Every AWS account needs it from day one.

---

## HANDS-ON LAB

**Goal:** Create a user and group, attach a policy and create an IAM role for EC2.

> Tip: use a private browser window so you stay signed in as admin elsewhere.

### Lab 1 — Create an IAM user
1. AWS Console → search **IAM** → **Users**
2. **Create user** → name it `dev-user`
3. Tick console access and set a custom password
4. Choose **Attach policies directly**, select none, then **Create user**
5. Sign in with the account sign-in URL and open EC2

**Expected result:** EC2 shows *"You are not authorized"* — a new user has no permissions by default.

### Lab 2 — Create and attach a policy
1. **IAM → Policies → Create policy**
2. Select service **EC2**, tick action **DescribeInstances**
3. Resource: **All resources**; open the **JSON** tab to compare with the example above
4. Name it `EC2-ReadOnly-Policy` → **Create policy**
5. **Users → dev-user → Add permissions** → attach `EC2-ReadOnly-Policy`

**Test:** Sign in as `dev-user` → EC2 → Instances.

| Action | Result |
|---|---|
| View instances | Success (`DescribeInstances` allowed) |
| Stop an instance | Access denied (`StopInstances` not allowed) |

> The EC2 console also calls other Describe actions, so some panels may still show errors. That is expected.

### Lab 3 — Create a group
1. **IAM → User groups → Create group** → name it `Developers`
2. Attach `EC2-ReadOnly-Policy` (or a Developer policy)
3. Add members: `dev-user` and a second user such as `dev-user2`
4. **Detach policies from the users** so only the group grants access
5. Sign in as `dev-user2` and confirm EC2 is viewable

> Always attach policies to groups rather than to individual users.

*(Training variant: group `Developers` with `AmazonEC2ReadOnlyAccess`, user `rahul` added to it. Rahul can view EC2 but a terminate attempt is denied — "this is IAM authorization in action.")*

### Lab 4 — Create a role for EC2
1. **IAM → Roles → Create role**
2. Trusted entity: **AWS service → EC2** (this builds the trust policy)
3. Attach `AmazonS3ReadOnlyAccess`
4. Name it `EC2-Demo-Role` → **Create role**
5. **EC2 → select instance → Actions → Security → Modify IAM role**

**Expected result:** From the instance, `aws s3 ls` works with **no configured access keys**.

> Use a `t2.micro` or `t3.micro` instance to stay inside the free tier.

### Lab 5 — Challenge: View, Start, Stop but NOT Terminate
Create `Developer-EC2-Policy`, attach it to the `Developers` group, test as a group member (Describe/Start/Stop work, Terminate is denied).

<details>
<summary>Solution (try first, then compare)</summary>

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": [
      "ec2:DescribeInstances",
      "ec2:StartInstances",
      "ec2:StopInstances"
    ],
    "Resource": "*"
  }]
}
```
</details>

### Lab 6 — Enable MFA
1. Install an authenticator app (Google Authenticator, Authy, Microsoft Authenticator)
2. **IAM → Users → your user → Security credentials**
3. **Assign MFA device** → Authenticator app → name the device
4. Scan the QR code and enter two consecutive 6-digit codes → **Add MFA**
5. Sign out and back in; a code is now requested

> Do the same for the root user and store recovery details safely.

### Lab 7 — Clean up
1. EC2 → instance → Modify IAM role → **No IAM role**
2. Terminate test instances (stops billing)
3. Delete role `EC2-Demo-Role`
4. Remove group members, then delete the group, `dev-user` and other users
5. Delete customer managed policies

> IAM is free, but running EC2 instances are not.

### Assignment
Create an IAM group `S3-Developers` with permission to **read** S3 objects. Create user `student1`, add them to the group, and verify they can **read** S3 objects but **cannot delete** them.

---

## Interview Q&A with realtime example

**1. What is IAM?**

**Ans:** Identity and Access Management. It controls who can access AWS resources and what actions they can perform, using users, groups, roles and policies.

**Real-time example:** A company with 10 employees: developers get EC2 access, the Finance team gets billing only. Nobody shares one login.

**2. What is an IAM user?**

**Ans:** An identity for one person or application, with its own credentials. It has no permissions until a policy is attached.

**Real-time example:** `rahul` is created for developer Rahul. On day one he cannot see anything in EC2 until he is added to the Developers group.

**3. What is an IAM group?**

**Ans:** A collection of IAM users. Permissions attached to the group apply to every member.

**Real-time example:** 50 developers need the same access. Add them to one `Developers` group; changing the policy once updates all 50. A new hire joins the group and is productive on day one.

**4. What is an IAM policy?**

**Ans:** A JSON document that defines allowed or denied actions on resources. Default is deny; an explicit Deny beats any Allow.

**Real-time example:** `EC2-ReadOnly-Policy` allows only `ec2:DescribeInstances`. Rahul can list instances but cannot stop or terminate them.

**5. What is an IAM role?**

**Ans:** An identity that provides temporary permissions, assumed by AWS services, applications or other trusted identities. It has a trust policy (who can assume) and a permissions policy (what it can do).

**Real-time example:** A web app on EC2 reads images from S3. Attach `EC2-Demo-Role` to the instance; `aws s3 ls` works with no stored keys.

**6. User vs Role?**

**Ans:** A user is a long-term identity (usually a person) with a password or access keys. A role has no permanent credentials and gives temporary credentials to whoever assumes it.

**Real-time example:** Rahul (employee) = user. The EC2 server running the app = role.

**7. What is least privilege?**

**Ans:** Giving only the minimum permissions needed for a job. Start with no access, add only what is needed, review and remove unused permissions.

**Real-time example:** A developer needs to view, start and stop servers. Give `Describe`, `Start`, `Stop`, not `AdministratorAccess`. If his key leaks, the damage is limited.

**8. Why shouldn't we use the root user for daily activities?**

**Ans:** Root has complete, unlimited access to the account, and a leak would expose everything. Use limited IAM identities for daily work, enable MFA on root, and delete root access keys.

**Real-time example:** An admin logs in as root on a shared laptop and the password leaks. The attacker can delete everything and billing. With a limited IAM admin user plus MFA, the blast radius is much smaller and CloudTrail shows who did what.

**9. Authentication vs Authorization?**

**Ans:** Authentication proves who you are; authorization decides what you can do.

**Real-time example:** Rahul logs in with password + MFA (authentication). He then tries to terminate an instance and gets *Access Denied* (authorization).

**10. A developer must not terminate EC2. How do you enforce it?**

**Ans:** Create a policy allowing only Describe, Start and Stop, attach it to the Developers group, and test with a group member.

**Real-time example:** `Developer-EC2-Policy` on the `Developers` group: Rahul can start and stop a test server but gets an explicit access denied when he tries to terminate it.

**11. Should you store access keys inside an EC2 server?**

**Ans:** No. Keys can leak and never expire. Attach an IAM role so the instance gets temporary, auto-rotating credentials.

**Real-time example:** A backup script on EC2 uploads to S3. Instead of hard-coding keys in the script, attach a role with S3 write access.

**12. Why enable MFA?**

**Ans:** It requires a second proof (e.g. authenticator app code) so a stolen password alone cannot log in.

**Real-time example:** An admin's password is phished. Without the 6-digit code from the admin's phone, the attacker still cannot sign in.

**13. What are the types of policies?**

**Ans:** AWS managed, customer managed, and inline. Prefer customer managed for reusability and auditing.

**Real-time example:** Use AWS managed `AmazonEC2ReadOnlyAccess` while learning; write a customer managed `Developer-EC2-Policy` for production.

---

## Revision

| Term | Remember as |
|---|---|
| User | Person |
| Group | Collection of users |
| Policy | Permissions |
| Role | Temporary access |
| Least Privilege | Minimum required access |
| MFA | Second proof |
| Authentication | "Who are you?" |
| Authorization | "What can you do?" |

**Summary:** 

IAM tells AWS **WHO** can do **WHAT** on **WHICH** resource.
Always follow least privilege. Protect root and every user with MFA. Use **groups for people** and **roles for services**.
