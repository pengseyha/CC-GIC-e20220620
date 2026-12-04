# Midterm Practical Exam — Variant 12 (Allow-List Network ACLs and an Incident IP Block)

- **Student name:** Peng Seyha
- **Student ID:** e20220620
- **Learner Lab user name:**
- **Blocked public IP:**
- **Date completed:**

## 1. Custom VPC
![fw-vpc subnets and route table](images/01-fw-vpc-subnets.png)

## 2. Allow-List NACLs
![fw-web-nacl rules](images/02-fw-web-nacl-rules.png)
![fw-app-nacl rules](images/03-fw-app-nacl-rules.png)

## 3. Acceptance Tests
![Internet 8080 blocked despite fw-app-sg](images/04-app-8080-blocked.png)
![Web to app at-1#nd software updates](images/05-web-to-app-and-updates.png)
![Web tier through the browser](images/06-browser-web-tier.png)

## 4. Incident Block
![DENY rule for my /32](images/07-block-my-ip-rule.png)
![Browser blocked, CloudShell allowed](images/08-blocked-vs-cloudshell.png)

## 5. README Question
**Why no Security Group could do it (1–3 sentences):**

Security groups support allow rules only, so a public HTTP allow rule cannot exclude one source address. A network ACL evaluates rules in ascending order, so an earlier TCP 80 deny for that source IPv4 /32 takes precedence over the public allow rule.

## Clean-Up Confirmation
- [ ] `fw-web`, `fw-app`, `fw-web-sg`, `fw-app-sg`, `fw-igw`, and `fw-vpc` (with both NACLs) deleted.
