
<img width="99" height="99" alt="image" src="https://github.com/user-attachments/assets/95bbc40d-bfb5-477a-a79b-eb4e046a44c6" />

# **AWS KMS – Key Management Service | Security**

## **1. WHAT IS IT?**

**AWS KMS (Key Management Service)** is an AWS service used to create, manage, and control encryption keys that protect our data.

In simple words:

Imagine you have an important document containing customer information. You don't want anyone to read it without permission.

You lock the document using a key. Only someone with the correct permission can unlock and read it.

AWS KMS works similarly. It manages the encryption keys that AWS services and applications use to protect data.

**Real-time example:**

An e-commerce company stores customer details, such as names, addresses, and payment-related information, in an S3 bucket.

- Without encryption, someone who gains unauthorized access to the data might read it.
- With encryption, the stored data is converted into an unreadable format.
- AWS KMS manages the encryption key used to protect that data.
- Only authorized users or services can decrypt the data.



**Interview answer:**

"AWS KMS is a managed AWS service that helps us create, manage, and control encryption keys to protect sensitive data. It integrates with services like S3, EBS, and RDS to provide encryption."

## **2. WHY DO WE USE IT?**

We use AWS KMS for the following reasons:

| Reason                     | Simple explanation                                        |
| -------------------------- | --------------------------------------------------------- |
| Data Security              | Protects sensitive information using encryption.          |
| Centralized Key Management | Manage encryption keys from one place.                    |
| Access Control             | Decide who can use or manage encryption keys.             |
| Audit and Monitoring       | Track key usage through AWS CloudTrail.                   |
| AWS Integration            | Easily encrypt S3, EBS, RDS and other supported services. |
| Compliance                 | Helps meet security and encryption requirements.          |

**Real-time example:**

A bank stores customer documents in Amazon S3.

The bank wants to ensure that:

- Customer documents are encrypted.
- Only authorized employees can access them.
- Key usage can be audited.
- Encryption keys are managed centrally.

AWS KMS helps achieve these requirements.

## **3. WHEN TO USE KMS?**

Use AWS KMS when:

1. You want to encrypt sensitive customer information.
2. You need encryption for S3 buckets and objects.
3. You want to protect EBS volumes and RDS databases.
4. Your organization requires control over encryption keys.
5. You need to track who uses encryption keys.
6. Your organization has security or compliance requirements.

**Simple example:**

If a company stores employee salary details in an S3 bucket, it can use SSE-KMS encryption to protect those documents.

Even if someone obtains access to the stored encrypted object, they also need the appropriate permissions to decrypt it.

## **4. KEY COMPONENTS**

AWS KMS has five important components.

### **1. KMS Keys**

A KMS key is used to encrypt and decrypt data or to generate data keys.

Think of it as a digital lock and key used to protect your information.

**Example:**

A company creates a KMS key named `customer-data-key` to encrypt customer documents stored in S3.

### **2. Key Policies**

A key policy defines who can use or manage a KMS key.

In simple words, it is like a permission document that decides who is allowed to use the key.

**Example:**

- Admin: Can manage the KMS key.
- Application: Can encrypt and decrypt data.
- Unauthorized user: Cannot use the key.

Remember: KMS key policies are important because they control access to the key. IAM policies can also grant access when the key policy allows it.

### **3. Grants**

A grant provides specific permissions to use a KMS key.

Think of it like giving someone temporary or limited access to a key for a particular task.

**Example:**

An EC2 application needs to decrypt a file using a KMS key. A grant can provide the required cryptographic permission.

### **4. Key Rotation**

Key rotation means periodically changing the backing cryptographic material associated with a KMS key.

In simple words, it is like regularly changing the lock's key to improve security.

**Example:**

A company enables automatic key rotation for its customer-data encryption key.

AWS KMS supports automatic rotation for eligible customer-managed symmetric encryption keys. The old encrypted data remains decryptable using the same KMS key.

### **5. Envelope Encryption**

Envelope encryption means encrypting data using one key and protecting that key using another key.

Think of it like this:

- You put an important document inside a locked box.
- You lock that box using a key.
- You then put that key inside another protected box.

In AWS:

1. A data key encrypts the actual data.
2. A KMS key encrypts the data key.
3. The encrypted data and encrypted data key are stored.
4. When authorized access is requested, KMS helps decrypt the data key.
5. The data key is used to decrypt the actual data.


**Interview point:** Envelope encryption is useful because KMS does not need to directly encrypt large amounts of application data. It protects the data keys used for that encryption.

## **5. KMS – 3 USE CASES**

### **Use Case 1: Encrypt customer documents in S3**

**Scenario:**

An e-commerce company stores customer documents, invoices, and personal information in an S3 bucket.

**Problem:**

The company wants to protect these documents from unauthorized access.

**Solution:**

Use AWS KMS with SSE-KMS (Server-Side Encryption with AWS KMS keys).

How it works:

1. Create a KMS key.
2. Create an S3 bucket.
3. Enable default SSE-KMS encryption.
4. Upload customer documents.
5. S3 encrypts the objects using encryption keys protected by KMS.
6. Authorized users with the required S3 and KMS permissions can access and decrypt the objects.

**Simple example:** Even if someone downloads the encrypted object without the required decryption permissions, they cannot read its original contents.

### **Use Case 2: Encrypt EBS and RDS**

**Scenario:**

A company runs an application on EC2 and stores customer information in an RDS database.

**Problem:**

The company wants to protect its data even if someone gets unauthorized access to the underlying storage.

**Solution:**

Use AWS KMS encryption for EBS volumes and RDS databases.

**EBS example:**

- EC2 uses an EBS volume to store application data.
- Enable EBS encryption using a KMS key.
- Data stored on the volume is encrypted.
- Authorized EC2 operations can access the data normally.

**RDS example:**

- A company stores customer records in RDS.
- Enable RDS encryption using a KMS key.
- Database storage, automated backups, snapshots and supported logs are encrypted.


### **Use Case 3: Control and audit key usage**

**Scenario:**

A company has multiple employees and applications accessing encrypted customer information.

**Problem:**

The security team wants to know:

- Who can use the encryption key?
- Who can decrypt the data?
- When was the key used?
- Who can manage the key?

**Solution:**

Use KMS Key Policies, IAM permissions and AWS CloudTrail.

| AWS service/component | Purpose                                   |
| --------------------- | ----------------------------------------- |
| KMS Key Policy        | Controls access to the KMS key            |
| IAM Policy            | Grants permissions to IAM users and roles |
| AWS CloudTrail        | Records KMS API activity                  |
| KMS Grants            | Provides specific key permissions         |

**Example:**

If an application uses a KMS key to decrypt customer information, CloudTrail can record the relevant KMS API activity, including the caller identity and event details.

**Interview answer:**

"We use KMS key policies and IAM policies to control access to encryption keys, and CloudTrail to audit key-related API activity."

## **6. HANDS-ON LAB – Encrypt an S3 Bucket Using AWS KMS**

Practical demonstration

**Lab Objective:** Create a KMS key and use it to encrypt files stored in an S3 bucket.

### **Step 1: Create a KMS key**

1. Open AWS Management Console.
2. Search for **Key Management Service (KMS)**.
3. Select Customer managed keys.
4. Click Create key.
5. Select:
   - Key type: Symmetric
   - Key usage: Encrypt and decrypt
6. Click Next.
7. Enter alias:

```
s3-encryption-key
```

8. Configure key administrators and users.
9. Review and finish creating the key.

### **Step 2: Create an S3 bucket**

1. Open Amazon S3.
2. Click Create bucket.
3. Enter a unique bucket name.

Example:

```
kms-training-demo-2026
```

4. Select your AWS Region.
5. Keep Block Public Access enabled.
6. Create the bucket.

### **Step 3: Enable KMS encryption**

1. Open your S3 bucket.
2. Go to Properties.
3. Find Default encryption.
4. Click Edit.
5. Select Server-side encryption with AWS Key Management Service keys (SSE-KMS).
6. Select your customer-managed KMS key:

```
s3-encryption-key
```

7\. Save changes.


### **Step 4: Upload a file**

1. Open the Objects tab.
2. Click Upload.
3. Upload a sample file.

Example:

```
customer-details.txt
```

4\. Complete the upload.

### **Step 5: Verify encryption**

1. Open the uploaded object.
2. Check the Properties tab.
3. Find Server-side encryption.
4. Verify that SSE-KMS is displayed.
5. Check the KMS key information.



Expected result

**S3 object successfully encrypted using AWS KMS.**

- Bucket encryption: SSE-KMS
- Encryption key: `s3-encryption-key`
- Object: `customer-details.txt`

**Step 6: Demonstrate access control (optional)**

Explain that downloading an encrypted object requires appropriate S3 permissions and, for SSE-KMS, the required KMS decrypt permission.

You can demonstrate this using a test IAM role without the required KMS permissions, then grant the permissions and test again.

**Important:** Do not remove your own administrative permissions or disable the KMS key during the demonstration.

## **7. KMS – INTERVIEW Q&A**

### **Q1. What is AWS KMS?**

**Answer:** AWS KMS is a managed service used to create, manage, and control encryption keys that protect sensitive data.

**Example:** Encrypting customer documents stored in S3.

### **Q2. Why do we use AWS KMS?**

**Answer:** We use KMS to protect sensitive data, manage encryption keys centrally, control access, and audit key usage.

**Example:** A bank uses KMS to encrypt customer information.

### **Q3. What is a KMS key?**

**Answer:** A KMS key is a logical key used for cryptographic operations such as encrypting data, decrypting data, and generating data keys.

**Example:** A company creates a KMS key to protect its S3 bucket objects.

### **Q4. What is the difference between AWS-managed and customer-managed keys?**

| AWS-managed keys                     | Customer-managed keys                           |
| ------------------------------------ | ----------------------------------------------- |
| Created and managed by AWS services  | Created and managed by the customer             |
| Less customization                   | More control over policies and permissions      |
| Limited key-management customization | Supports configurable key policies and rotation |
| Example: `aws/s3`                    | Example: `s3-encryption-key`                    |

### **Q5. What is Key Rotation?**

**Answer:** Key rotation means periodically changing the cryptographic material associated with a KMS key to improve security.

**Example:** A company enables automatic annual rotation for its eligible KMS key.

### **Q6. What is Envelope Encryption?**

**Answer:** Envelope encryption means encrypting actual data using a data key and then encrypting that data key using a KMS key.

**Example:** Encrypting large customer documents without directly using the KMS key to encrypt the entire document.

### **Q7. What is a Key Policy?**

**Answer:** A key policy defines who can access, manage, encrypt, and decrypt using a KMS key.

**Example:** Allowing an application role to decrypt customer documents while preventing unauthorized roles from using the key.

### **Q8. What is the difference between Encryption and Decryption?**

**Answer:**

- Encryption converts readable data into unreadable data.
- Decryption converts encrypted data back into readable data.

**Example:**

```
Original: Hello World

Encryption: X7@P#9K!2

Decryption: Hello World
```

*Illustrative encrypted text.*

### **Q9. Can we use KMS with S3, EBS, and RDS?**

**Answer:** Yes. AWS KMS integrates with these services to protect stored data using encryption.

**Example:** Encrypting S3 objects, EC2 EBS volumes, and RDS database storage.

### **Q10. How can we monitor KMS key usage?**

**Answer:** We use AWS CloudTrail to record KMS API activities, such as encryption, decryption, and key-management operations.

**Example:** A security team checks CloudTrail to identify which IAM role performed a KMS decrypt operation.

## **Quick Revision for Students**

| Topic               | Remember this                             |
| ------------------- | ----------------------------------------- |
| What is KMS?        | Manages encryption keys                   |
| Why KMS?            | Protect sensitive data                    |
| KMS Key             | Used for cryptographic operations         |
| Key Policy          | Controls key access                       |
| Grants              | Provides specific key permissions         |
| Key Rotation        | Changes backing key material periodically |
| Envelope Encryption | Data key + KMS key                        |
| CloudTrail          | Audits KMS API activity                   |
| SSE-KMS             | S3 server-side encryption using KMS       |

