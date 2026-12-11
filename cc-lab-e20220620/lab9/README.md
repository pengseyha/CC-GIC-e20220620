# Cloud Lab 9 Submission — Amazon ECS


- **Student name:** Peng Seyha
- **Student ID:** e20220620
- **Learner Lab user name:** `user5623008=PENG_SEYHA`
- **Build environment used:** Amazon Linux 2023 EC2 `t2.micro` (`i-094fb22974421182a`, `us-east-1a`) with `LabInstanceProfile`
- **Date completed:** 2026-12-11 (redeployment and verification)

---

The six screenshots in `lab9/images/` show the verified redeployment before cleanup. The console captures show the Learner Lab username, and both application captures show the ALB address.

## 1. Image in ECR

![ECR repository with the latest image](images/01-ecr-image.png)

The private repository contains `782664677202.dkr.ecr.us-east-1.amazonaws.com/ecs-container-repo:latest`. ECR recorded the new push at **2026-12-11 21:38:01 (UTC+07:00)**. Both running containers report image digest `sha256:0eeede7266f1a5d89b170eb618811e46121c68795e4240f3ef1c797d075267ba`.

Capture `01-ecr-image.png` with the `latest` tag, the image URI containing the account ID, and **Pushed at**. Open the image details if the repository list does not show all three fields. [ECR repository](https://us-east-1.console.aws.amazon.com/ecr/repositories/private/782664677202/ecs-container-repo?region=us-east-1)

## 2. Target group health

![Two healthy targets](images/02-target-health.png)

The IP target group `ecs-target-group` checks HTTP `/` on port 5000. Both targets were healthy, and their private IP addresses matched the running ECS tasks.

| Availability Zone | Target | Health |
| --- | --- | --- |
| `us-east-1a` | `172.31.40.49:5000` | Healthy |
| `us-east-1b` | `172.31.11.204:5000` | Healthy |

Capture `02-target-health.png` on **Targets** with both IPs, port 5000, and the two **Healthy** statuses visible. [EC2 target groups](https://us-east-1.console.aws.amazon.com/ec2/home?region=us-east-1#TargetGroups:search=ecs-target-group)

## 3. ECS service

![ecs-demo-service with 2 running tasks](images/03-ecs-service.png)

The `ecs-demo-service` service in `ecs-demo-cluster` had **2 desired, 2 running, and 0 pending** tasks. It uses Fargate and task definition `ecs-demo-task:2` with Linux/x86_64, 0.5 vCPU, 1 GB of memory, and `LabRole` as both task and execution role.

Capture `03-ecs-service.png` from the cluster's **Services** tab with the service name and desired and running task counts visible. [ECS cluster services](https://us-east-1.console.aws.amazon.com/ecs/v2/clusters/ecs-demo-cluster/services?region=us-east-1)

## 4. Load balancer

![ecs-demo-alb details](images/04-load-balancer.png)

The internet-facing `ecs-demo-alb` listens on HTTP port 80 and forwards to `ecs-target-group`. Its DNS name is `ecs-demo-alb-866756370.us-east-1.elb.amazonaws.com`. The `alb-sg` group (`sg-035aa901f9df0b303`) accepts HTTP from the internet. `ecs-task-sg` (`sg-0eda04439967db7c4`) accepts TCP port 5000 from `alb-sg`.

Capture `04-load-balancer.png` with the load balancer's full DNS name and its `alb-sg` security group visible. If needed, zoom out so the load balancer details and the **Security** tab fit. [EC2 load balancers](https://us-east-1.console.aws.amazon.com/ec2/home?region=us-east-1#LoadBalancers:search=ecs-demo-alb)

## 5–6. Application in two Availability Zones

![Zone us-east-1a](images/05-app-zone-a.png)

![Zone us-east-1b](images/06-app-zone-b.png)

The new ALB served **4 HTTP 200 responses** from `us-east-1a` and **4 HTTP 200 responses** from `us-east-1b` in the verification run.

Open the HTTP address below. Capture the whole browser window with the address bar and **Current Availability Zone: us-east-1a** for `05-app-zone-a.png`, and **Current Availability Zone: us-east-1b** for `06-app-zone-b.png`. Refresh or open a private window if a request keeps returning the same zone. [Application URL before cleanup](http://ecs-demo-alb-866756370.us-east-1.elb.amazonaws.com/)

## Application files

- [app/app.py](app/app.py)
- [app/Dockerfile](app/Dockerfile)

---

## Questions

1. Put these in the order they happen and say what each does: `docker push`, `docker build`, `docker login`, `docker tag`.

   First, `docker login` authenticates Docker with the ECR registry. Next, `docker build` creates the image from the Dockerfile. Then, `docker tag` gives it the ECR repository name and tag. Finally, `docker push` uploads the tagged image to ECR.
2. What is the difference between the ECR **repository**, the ECS **task definition**, a **task** and the ECS **service**?

   The ECR repository stores container images. The task definition describes how to run the container, including the image, memory, CPU, and port. A task is a running copy of that definition. The ECS service keeps the desired number of tasks running and registers them with the load balancer.
3. `ecs-task-sg` allows port 5000 only from `alb-sg`. What would happen if you opened `http://<task-public-IP>:5000` directly in your browser? Why is this rule safer than allowing port 5000 from anywhere?

   The direct request would time out because the task security group accepts port 5000 traffic only from the load balancer security group. This keeps the task port from being exposed to the internet and makes clients use the load balancer.
4. Why must the target group use the target type **IP addresses** for Fargate tasks?

   Each Fargate task in this lab has its own network interface and private IP address. The load balancer registers those IP addresses and sends traffic directly to the tasks on port 5000.
5. Stop one of the two tasks in the console (optional). What does the service do, and why?

   I have not run the optional task-stop test. ECS is expected to start a replacement task to restore the desired count of two.

## Problems and how I solved them (optional)

The Learner Lab reset removed the previous deployment. After renewing the session, I rebuilt the application using the instructor’s EC2 alternative because Cloud9 access had been denied earlier. EC2 user data installed Docker, built the image from the instructor’s files, and pushed it using `LabInstanceProfile`. The builder used `ecs-task-sg` and needed no SSH ingress.

## AI note (optional)

The assistant suggested checking the Availability Zone shown by the app and comparing it with the ECS task details. I verified both zones through the ALB and matched each healthy target IP to its running task.

## Clean up

After the screenshots were verified, I deleted `ecs-demo-service` and confirmed both Fargate tasks were stopped before deleting `ecs-demo-cluster`. AWS confirmed that `ecs-demo-alb`, `ecs-target-group`, and the private ECR repository `ecs-container-repo` and its `latest` image were gone.

EC2 confirmed that the build instance `i-094fb22974421182a` was terminated. Its root EBS volume `vol-0bc8561c074083592` and all five network interfaces from the builder, tasks, and load balancer were removed. Both Lab 9 security groups were deleted, and the two ALB-managed Elastic IP allocations were released. Task definition revision `ecs-demo-task:2` was deregistered, and revision `ecs-demo-task:1` was already inactive after the reset. No active Lab 9 task definition or billable Lab 9 resource remained in the AWS checks.

- [x] ECS service and cluster deleted.
- [x] Load balancer and target group deleted.
- [x] Cloud9 environment (or EC2 build instance) deleted.
- [x] ECR repository deleted.
- [x] Security groups `ecs-task-sg` and `alb-sg` deleted.
