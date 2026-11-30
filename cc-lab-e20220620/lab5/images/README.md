- **Student name:** Peng Seyha
- **Student ID:** e20220620
---

## 1. Security Group Rules

The `aws-database-options-security-group` with its inbound rules (SSH port 22, Custom TCP ports 8000 and 5173) and its outbound rule.

![Security group rules](images/01-security-group.png)

---

## 2. EC2 Instance Running

The `aws-database-options-lab-instance` in the **Running** state with `aws-database-options-security-group` attached.

![EC2 instance running](images/02-ec2-running.png)

---

## 3. S3 Bucket

The `clab-imagestore-...` bucket with its public access settings and bucket policy visible.

![S3 bucket permissions](images/03-s3-bucket.png)

---

## 4. RDS DB Instance

The `aws-dbo-sql` database instance with the status **Available** and its endpoint visible.

![RDS DB instance](images/04-rds-sql.png)

---

## 5. Aurora DB Status

The `aws-dbo-aurora` cluster with the status **Available** and its writer and reader endpoints visible.

![Aurora DB status](images/05-aurora-cluster.png)

---

## 6. DynamoDB Table

The `posts` table with the status **Active** and its partition key `post_id` visible.

![DynamoDB table](images/06-dynamodb-table.png)

---

## 7. Application Configuration and Testing

### 7.1 Application Startup

The EC2 instance terminal after `npm start`, showing that the application started successfully.

![Application started in the terminal](images/07-app-start.png)

### 7.2 Application in the Browser

The application running in the browser at `http://<Public_IP_of_EC2>:5173`, with the address bar visible.

![Application in the browser](images/08-app-browser.png)

---

## 8. Final Infrastructure

A collage of all the AWS resources created during the lab:

- EC2 instance
- Security group
- RDS MySQL database
- Aurora database cluster
- DynamoDB table
- S3 bucket

![Final infrastructure](images/09-final-infrastructure.png)

---

## 9. Signup and Sample Post

The signup or login page and a successfully created sample post.

![Signup and sample post](images/10-signup-post.png)

---

## 10. Errors and Troubleshooting (Optional)

Document any errors encountered during the lab and explain how they were resolved.

---

## 11. Questions and Answers

### Question 1

Signup writes to the Aurora **writer** endpoint and login reads from the **reader** endpoint. Your cluster has no Aurora Replica. Which instance answers the reader endpoint, and why does the application still work?

**Answer:**

---

### Question 2

A post is split between the `user_post` table in RDS and the `posts` table in DynamoDB. What does each one store, and how does `/get_posts` join them?

**Answer:**

---

### Question 3

The post ID is the username followed by the time (`%H:%M:%S`). What happens if the same user publishes two posts in the same second, or on two different days at the same time?

**Answer:**

---

### Question 4

Why does the post content go into DynamoDB instead of a SQL table, according to the lab's database design?

**Answer:**

---

### Question 5

The `users` table stores the password exactly as the user typed it, and the S3 bucket allows anyone to read its objects. Name one risk of each choice.

**Answer:**

---

## 12. Resource Cleanup

- [ ] EC2 instance terminated.
- [ ] Security group `aws-database-options-security-group` deleted.
- [ ] RDS instance `aws-dbo-sql` deleted.
- [ ] Aurora cluster `aws-dbo-aurora` deleted.
- [ ] S3 bucket emptied and deleted.
- [ ] DynamoDB table `posts` deleted.

---
