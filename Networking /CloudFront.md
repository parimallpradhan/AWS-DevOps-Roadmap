<img width="99" height="99" alt="image" src="https://github.com/user-attachments/assets/0f49240c-c83f-4b7d-a30d-587d1a605722" />

# **Amazon CloudFront – Content Delivery Network (CDN) | Networking**

## **1. WHAT IS IT?**

**Amazon CloudFront** is an AWS Content Delivery Network (CDN) service that delivers website content, images, videos, and application data to users with low latency and high transfer speeds.

In simple words:

Imagine an e-commerce company hosts its website in Mumbai, India. A customer from the USA visits the website.

Without CloudFront:

- The customer's request travels all the way to the server in Mumbai.
- Images, CSS, JavaScript, and other files must be downloaded from the original server.
- Website loading may take more time because of geographical distance.

With CloudFront:

- CloudFront stores copies of frequently requested content in locations closer to customers.
- A customer from the USA can receive content from a nearby CloudFront Edge Location.
- The website loads faster because content travels a shorter distance.

**Real-time example:**

Imagine you are watching a video on an online streaming platform.

- The original video is stored on a server.
- CloudFront caches video content at Edge Locations around the world.
- When someone watches the video, CloudFront can deliver it from a nearby location instead of repeatedly accessing the original server.



**Interview answer:**

"Amazon CloudFront is an AWS Content Delivery Network service that delivers static and dynamic web content to users from geographically distributed Edge Locations. It reduces latency, improves website performance, and helps reduce the load on origin servers."

## **2. WHY DO WE USE IT?**

We use Amazon CloudFront for the following reasons:

| Reason                  | Simple explanation                                                          |
| ----------------------- | --------------------------------------------------------------------------- |
| Faster Content Delivery | Delivers content from locations closer to users.                            |
| Low Latency             | Reduces the time required to load website content.                          |
| Global Reach            | Delivers content to users across different geographical locations.          |
| Caching                 | Stores copies of frequently requested content.                              |
| Reduced Server Load     | Reduces repeated requests reaching the original server.                     |
| Security                | Supports HTTPS, AWS WAF integration and DDoS protection through AWS Shield. |
| Cost Optimization       | Reduces origin data transfer and requests in suitable workloads.            |

**Real-time example:**

An e-commerce website has customers from India, the USA, and the UK.

Without CloudFront, all customers may access images directly from the origin server in India.

With CloudFront:

- Indian customers can receive cached content from a nearby Indian Edge Location.
- US customers can receive cached content from a nearby US Edge Location.
- UK customers can receive cached content from a nearby UK Edge Location.

This improves content delivery speed and reduces repeated requests to the origin server.

## **3. WHEN TO USE CLOUDFRONT?**

Use Amazon CloudFront when:

1. You want to improve website loading speed.
2. Your application has users across different countries.
3. You want to deliver images, videos, CSS, and JavaScript faster.
4. You want to reduce repeated requests to your origin server.
5. You want to deliver streaming media.
6. You need secure content delivery using HTTPS.
7. You want to protect your web application using AWS security integrations.

**Simple example:**

If a company hosts product images in an S3 bucket and customers access those images from different countries, CloudFront can cache and deliver those images from nearby Edge Locations.

## **4. KEY COMPONENTS**

Amazon CloudFront has six important components.

### **1. Distribution**

A distribution is the main configuration used to deliver content through CloudFront.

In simple words, it connects users to the original location where your content is stored.

**Example:**

A company creates a CloudFront distribution to deliver its website images stored in an S3 bucket.

Think of a distribution as the delivery setup for your website content.

### **2. Origin**

An origin is the original location where your website content or application data is stored.

CloudFront fetches content from the origin when it needs to retrieve content that is not available in its cache.

**Examples:**

- Amazon S3 bucket
- EC2 instance
- Application Load Balancer
- Custom HTTP server

**Example:**

A company stores product images in an S3 bucket. That S3 bucket acts as the CloudFront origin.&#x20;



Amazon CloudFront+1



### **3. Edge Locations**

Edge Locations are geographically distributed locations where CloudFront delivers content and caches copies of frequently requested files.

In simple words, they are like nearby delivery centers.

**Example:**

- Your original website content is stored in an S3 bucket in Mumbai.
- A customer from the USA requests a product image.
- CloudFront can deliver the cached image from a nearby US Edge Location.

This reduces the distance content needs to travel.


### **4. Cache**

Caching means temporarily storing copies of content so that the same content does not need to be fetched repeatedly from the origin.

CloudFront uses caching to improve performance.

**Example:**

A product image is requested for the first time.

1. CloudFront checks its cache.
2. If the image is not cached, it fetches the image from S3.
3. CloudFront returns the image to the customer and caches it according to the caching configuration.
4. Another customer requests the same image.
5. CloudFront can deliver it from the cache without requesting it again from S3.

**Important terms:**

- **Cache Hit:** Requested content is available in the cache.
- **Cache Miss:** Requested content is not available in the cache, so CloudFront needs to retrieve it from the origin.

### **5. Cache Behavior**

Cache behavior defines how CloudFront handles requests for different types of content.

In simple words, it decides which origin should receive a request and how that content should be cached.

**Example:**

An e-commerce website has:

| URL Path    | Cache behavior                                 |
| ----------- | ---------------------------------------------- |
| `/images/*` | Cache product images                           |
| `/videos/*` | Cache video content                            |
| `/api/*`    | Forward dynamic requests to application server |

CloudFront supports path-based cache behaviors and different origin routing configurations.&#x20;


Amazon CloudFront



### **6. Invalidation**

Invalidation is used to remove specific cached content from CloudFront Edge Locations before its normal cache expiration.

In simple words, it tells CloudFront that the old cached file should no longer be served.

**Example:**

An e-commerce company updates its product image in S3.

But customers are still seeing the old image because CloudFront has a cached copy.

Solution:

Create an invalidation for:

```
/images/product1.jpg
```

CloudFront removes the affected cached content so that subsequent requests retrieve the updated version from the origin.



Amazon CloudFront



## **5. CLOUDFRONT – 3 USE CASES**

### **Use Case 1: Deliver website images and static files**

**Scenario:**

An e-commerce company stores thousands of product images, CSS files, and JavaScript files in an S3 bucket.

**Problem:**

Customers from different countries access these files. Directly downloading everything from the S3 origin can increase latency and origin requests.

**Solution:**

Use Amazon CloudFront with an S3 bucket as the origin.

How it works:

1. Upload product images to an S3 bucket.
2. Create a CloudFront distribution.
3. Configure the S3 bucket as the origin.
4. Customers access images through the CloudFront domain.
5. CloudFront caches frequently requested images.
6. Subsequent requests can be served from nearby Edge Locations.



**Simple example:**

```
Original image:
S3 Bucket

CloudFront:
d123example.cloudfront.net

Customer:
https://d123example.cloudfront.net/product.jpg
```

### **Use Case 2: Deliver videos and streaming content**

**Scenario:**

An online learning platform provides recorded training videos to students across different countries.

**Problem:**

Students experience slow video loading and buffering because the video content is hosted in one location.

**Solution:**

Use CloudFront to deliver video content from geographically distributed Edge Locations.

How it works:

1. Upload videos to an S3 bucket.
2. Configure CloudFront with S3 as the origin.
3. Students access videos through the CloudFront URL.
4. CloudFront caches and delivers video content closer to students.
5. Students experience faster content delivery.


**Simple example:** A student in the USA watches a training video stored in an S3 bucket in India. CloudFront helps deliver the content from a nearby Edge Location when cached.

### **Use Case 3: Improve website security and performance**

**Scenario:**

A banking company runs an online banking application used by customers worldwide.

**Problem:**

The company wants faster content delivery and better protection for its application.

**Solution:**

Use CloudFront with HTTPS, AWS WAF and AWS Shield integrations.

How it works:

1. Configure CloudFront in front of the application.
2. Enable HTTPS using an SSL/TLS certificate.
3. Integrate AWS WAF to filter unwanted web requests.
4. Use AWS Shield protections against DDoS attacks.
5. Deliver cached content from Edge Locations.



**Simple example:** CloudFront can help protect and accelerate a banking website by delivering content through its global network and integrating with AWS security services.

## **6. HANDS-ON LAB – Host a Website Using S3 and CloudFront**

Practical demonstration

**Lab Objective:** Host a simple static website in Amazon S3 and use CloudFront to deliver website content through Edge Locations.

### **Lab Architecture**

**Users / Customers**

Access website from different locations

**Amazon CloudFront**

Distribution • Cache • Edge Locations

**Amazon S3 Bucket**

Origin • Original website files

### **Step 1: Create an S3 bucket**

1. Open AWS Management Console.
2. Search for Amazon S3.
3. Click Create bucket.
4. Enter a unique bucket name.

Example:

```
cloudfront-training-demo-2026
```

5. Select your AWS Region.
6. Keep Block Public Access enabled.
7. Click Create bucket.

### **Step 2: Create a sample website**

Create a file named:

`index.html`

Add the following HTML code:

```
<!DOCTYPE html>
<html>
<head>
    <title>CloudFront Demo</title>
</head>
<body>
    <h1>Welcome to AWS CloudFront!</h1>
    <h2>Content Delivered Through Edge Locations</h2>
    <p>This website is hosted in Amazon S3.</p>
</body>
</html>
```

Upload this file to your S3 bucket.

### **Step 3: Create a CloudFront distribution**

1. Open AWS Console.
2. Search for Amazon CloudFront.
3. Click Create distribution.
4. Select your S3 bucket as the origin.
5. Under origin access, select Origin Access Control (OAC) or create a new one.
6. Use the recommended settings.
7. Configure the default root object:

```
index.html
```

8\. Complete the distribution creation.



**Important:** Keep the S3 bucket private. Use OAC so that CloudFront can access the bucket without making the bucket publicly accessible. AWS recommends OAC over the older OAI method.&#x20;



Amazon CloudFront+1



### **Step 4: Configure S3 bucket permissions**

When creating the distribution, AWS may offer to update the S3 bucket policy automatically.

If it does not:

1. Open the S3 bucket.
2. Go to Permissions.
3. Open Bucket Policy.
4. Allow the CloudFront service principal to access the objects through your specific distribution.
5. Ensure the OAC is configured to sign requests.

Do not make the bucket public just to make CloudFront work.

### **Step 5: Access the website using CloudFront**

1. Open CloudFront.
2. Select your distribution.
3. Wait until the distribution status becomes **Enabled** and deployment is complete.
4. Copy the Distribution domain name.

Example:

```
https://d123456abcdef.cloudfront.net
```

5\. Open the URL in your browser.



Expected result

**Welcome to AWS CloudFront!**

Your website should open using the CloudFront distribution URL without making the S3 bucket public.

### **Step 6: Demonstrate Cache Hit and Cache Miss**

This is an important part of the practical demonstration.

Open the browser Developer Tools → Network tab.

Refresh your CloudFront URL and check the response headers.

Look for:

```
X-Cache: Miss from cloudfront
```

On a subsequent request, you may see:

```
X-Cache: Hit from cloudfront
```

Explanation:

- First request: CloudFront may fetch the file from S3 because it is not cached.
- Second request: CloudFront may serve the cached file.
- Cache behavior depends on the cache policy and object expiration settings.

### **Step 7: Demonstrate Invalidation**

Now change your `index.html` file.

Replace:

```
<h1>Welcome to AWS CloudFront!</h1>
```

With:

```
<h1>Welcome to Updated CloudFront Website!</h1>
```

Upload the updated file to S3.

Refresh the CloudFront URL.

If the old content is still cached, students may continue seeing the previous version.

Now perform invalidation:

1. Open CloudFront.
2. Select your distribution.
3. Go to Invalidations.
4. Click Create invalidation.
5. Enter:

```
/index.html
```

6. Create invalidation.
7. Wait until its status becomes completed.
8. Refresh the CloudFront URL.

You should now see the updated content.



**Lab:**

- How to create an S3 bucket.
- How to upload website files.
- How to create a CloudFront distribution.
- How to configure S3 as an origin.
- How to configure Origin Access Control.
- How to access a website using a CloudFront URL.
- How caching works.
- How to invalidate cached content.

## **7. CLOUDFRONT – INTERVIEW Q&A**

### **Q1. What is Amazon CloudFront?**

**Answer:** Amazon CloudFront is an AWS Content Delivery Network (CDN) service that delivers website content, images, videos, and other files from geographically distributed Edge Locations.

**Example:** Delivering product images to customers in India and the USA from nearby Edge Locations.

### **Q2. Why do we use CloudFront?**

**Answer:** We use CloudFront to improve website loading speed, reduce latency, cache frequently requested content, and reduce the load on origin servers.

**Example:** An e-commerce website uses CloudFront to deliver product images faster.

### **Q3. What is an Origin in CloudFront?**

**Answer:** An origin is the original location where website content or application data is stored.

**Example:** An S3 bucket containing website images can act as a CloudFront origin.

### **Q4. What is an Edge Location?**

**Answer:** An Edge Location is a geographically distributed location where CloudFront can cache and deliver content closer to users.

**Example:** A customer in the USA receives cached website content from a nearby US Edge Location.

### **Q5. What is a CloudFront Distribution?**

**Answer:** A distribution is the configuration that tells CloudFront how to deliver content from an origin to users.

**Example:** Creating a CloudFront distribution connected to an S3 bucket.

### **Q6. What is Caching in CloudFront?**

**Answer:** Caching means temporarily storing copies of frequently requested content to reduce repeated requests to the origin.

**Example:** A product image is stored in the CloudFront cache after its first request and can be delivered from the cache for subsequent requests.

### **Q7. What is the difference between Cache Hit and Cache Miss?**

**Answer:**

- Cache Hit: Requested content is available in the CloudFront cache.
- Cache Miss: Requested content is not available in the cache, so CloudFront retrieves it from the origin.

**Example:** The first request for an image may be a cache miss, while the next request may be a cache hit.

### **Q8. What is CloudFront Invalidation?**

**Answer:** Invalidation removes specified cached objects from CloudFront Edge Locations before their normal expiration.

**Example:** A company updates its website logo but customers still see the old logo. It creates an invalidation for `/logo.png`.

### **Q9. Can we use CloudFront with Amazon S3?**

**Answer:** Yes. We can configure an S3 bucket as the origin of CloudFront to deliver static website content, images, videos, and documents.

**Example:** Hosting product images in S3 and delivering them through CloudFront.

### **Q10. What is the difference between S3 and CloudFront?**

| Amazon S3                       | Amazon CloudFront                        |
| ------------------------------- | ---------------------------------------- |
| Object storage service          | Content Delivery Network                 |
| Stores original files           | Caches and delivers content              |
| Stores data in buckets          | Uses global Edge Locations               |
| Used to store images and videos | Used to deliver images and videos faster |

**Example:** S3 stores product images, while CloudFront delivers those images to customers.

### **Q11. How does CloudFront improve website performance?**

**Answer:** CloudFront caches frequently requested content at Edge Locations closer to users, reducing latency and repeated requests to the origin.

**Example:** A user in the USA can receive a cached image from a nearby Edge Location instead of repeatedly fetching it from an S3 bucket in India.

### **Q12. What is Origin Access Control (OAC)?**

**Answer:** OAC allows CloudFront to securely access a private S3 bucket without making the bucket publicly accessible.

**Example:** An S3 bucket contains confidential company documents, and only the configured CloudFront distribution is allowed to retrieve them.

### **Q13. Can CloudFront work with EC2 and Load Balancers?**

**Answer:** Yes. CloudFront supports EC2 instances and Application Load Balancers as origins.

**Example:** CloudFront delivers website content while an Application Load Balancer forwards dynamic application requests to EC2 instances.

### **Q14. What is the difference between CloudFront and a Load Balancer?**

**Answer:**

| CloudFront                           | Load Balancer                              |
| ------------------------------------ | ------------------------------------------ |
| Delivers content from Edge Locations | Distributes traffic across backend targets |
| Improves content delivery speed      | Distributes application traffic            |
| Provides caching                     | Provides health checks and traffic routing |
| Works as a CDN                       | Works as a load balancing service          |

**Example:**

CloudFront delivers website images quickly, while an ALB distributes application requests across multiple EC2 instances.

## **Quick Revision for Students**

| Topic               | Remember this                        |
| ------------------- | ------------------------------------ |
| What is CloudFront? | AWS Content Delivery Network         |
| Why CloudFront?     | Faster content delivery              |
| Distribution        | Delivery configuration               |
| Origin              | Original content location            |
| Edge Location       | Nearby content delivery location     |
| Cache               | Temporarily stores content           |
| Cache Hit           | Content available in cache           |
| Cache Miss          | Content fetched from origin          |
| Cache Behavior      | Controls request routing and caching |
| Invalidation        | Removes cached content               |
| OAC                 | Secure access to private S3 origin   |

## **Official AWS Documentation**

- [Amazon CloudFront Introduction](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html?utm_source=chatgpt.com)
- [Create a CloudFront Distribution](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/GettingStarted.SimpleDistribution.html?utm_source=chatgpt.com)
- [Origin Access Control (OAC)](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html?utm_source=chatgpt.com)
- [CloudFront Invalidation](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Invalidation.html?utm_source=chatgpt.com)

## **Important Lab Cleanup**

After completing the hands-on:

1. Disable and delete the CloudFront distribution (wait for the disable operation to complete).
2. Delete the S3 bucket and its objects if no longer needed.
3. Remove any unused OAC or other lab resources where applicable.

**One important interview tip:** Remember this simple flow:

**User requests website content**

**CloudFront Edge Location checks cache**

Cache Hit

**Deliver from cache**

Cache Miss

**Fetch from origin**

**Content delivered to user**

If students understand this flow, they can easily explain the basic working of Amazon CloudFront in an interview.
