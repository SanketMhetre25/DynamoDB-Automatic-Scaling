#  Project Name

# AWS DynamoDB Automatic Scaling

---

#  Project Introduction

AWS DynamoDB Automatic Scaling is a cloud-native project that demonstrates how to automatically scale the read and write capacity of a DynamoDB table based on application traffic. This project ensures high availability, low latency, and cost optimization by dynamically adjusting capacity using AWS Application Auto Scaling and Amazon CloudWatch.

The project eliminates manual capacity management and allows the database to handle changing workloads efficiently.

---

#  Tools & Services Used

- Amazon DynamoDB
- AWS IAM
- AWS Application Auto Scaling
- Amazon CloudWatch
- AWS CloudTrail
- AWS CLI (Optional)
- AWS Management Console

---

#  Architecture Diagram

![alt text](a.png)

---

#  Project Steps

## Step 1: Launch an EC2 Instance

1. Log in to the AWS Management Console.
2. Navigate to **EC2**.
3. Click **Launch Instance**.
4. Launch the instance.
![alt text](lounch.png)

---

## Step 2: Connect to the EC2 Instance

Connect using SSH:

```bash
 ssh -i "my-key1.pem" ec2-user@ec2-52-200-147-66.compute-1.amazonaws.com

```
![alt text](connect.png)

Verify the connection:

---

## Step 3: Update the Server And Install Git

```bash
sudo yum update -y
```

Check Git:

```bash
git --version
```

If Git is not installed:

```bash
sudo yum install git -y
```

![alt text](up-git.png)

Verify:

```bash
git --version
```

---


## Step 6: Create a DynamoDB Table

1. Open the **AWS Management Console**.
2. Go to **DynamoDB**.
3. Click **Create Table**.
![alt text](<create table.png>)

---



## Step 7: Clone the GitHub Repository

Clone your project:

```bash
git clone https://github.com/iamtruptimane/Dynamodb-sample-file.git
```

Move into the project directory:

```bash
cd dynamodb-auto-scaling
```

Verify:

```bash
ls
```
![alt text](git-clone.png)

---

## Step 8:Create And Attach IAM Role to EC2

Create or use an IAM role with the following policies:
![alt text](cretae-Role.png)


- AmazonDynamoDBFullAccess
- CloudWatchFullAccess
- ApplicationAutoScalingFullAccess

Attach the IAM role to your EC2 instance:

**EC2 → Actions → Security → Modify IAM Role**
![alt text](<attach role.png>)


Verify credentials:

---

## Step 9: Verify Auto Scaling

Generate read/write traffic using your application or AWS CLI.


Monitor the table:
![alt text](verify.png)

---

#  Project Summary

This project demonstrates how AWS DynamoDB Automatic Scaling dynamically adjusts database capacity based on workload demand. By integrating DynamoDB with Amazon CloudWatch and AWS Application Auto Scaling, the solution provides a highly available, scalable, and cost-effective NoSQL database. It removes the need for manual capacity planning while ensuring consistent application performance under varying traffic conditions.

---

#  Author

**Sanket Mhetre**

Cloud & DevOps Engineer

📍 Pune, Maharashtra, India

GitHub: https://github.com/your-github-username

LinkedIn: https://linkedin.com/in/your-linkedin-profile
