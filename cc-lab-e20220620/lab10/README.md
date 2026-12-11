# Cloud Lab 10 Submission — Infrastructure as Code


- **Student name:** Peng Seyha
- **Student ID:** e20220620
- **Learner Lab user name:** `user5623008=PENG_SEYHA`
- **Where I ran Terraform** (Windows/WSL/macOS/Linux, Terraform version): Ubuntu (Linux AMD64), Terraform 1.17.3. I installed the official HashiCorp binary after checking its signed checksum.
- **Date completed:** December 12, 2026

---

## Part 10.1 — AWS CloudFormation

### Stack created

Stage A reached **CREATE_COMPLETE** in `us-east-1` using the original instructor template. CloudFormation created `Instance` (`i-008d846443cc0cf34`, `t2.micro`, Amazon Linux 2 AMI `ami-05d94ad2e55fb9009`) and `SecurityGroup` (`sg-07b9f469a929e8e01`). The `InstanceEndpoint` output returned **HTTP 200** with **Hello World from Educative**.

- `01-cf-resources.png` — Show `cf-lab-stack` and both resources with their creation status. [Resources](https://us-east-1.console.aws.amazon.com/cloudformation/home?region=us-east-1#/stacks/resources?stackId=arn%3Aaws%3Acloudformation%3Aus-east-1%3A782664677202%3Astack%2Fcf-lab-stack%2Fc61259f0-f57b-11f1-86f0-0afff63d21e5)
- `02-cf-outputs.png` — Show the `InstanceEndpoint` key and value. [Outputs](https://us-east-1.console.aws.amazon.com/cloudformation/home?region=us-east-1#/stacks/outputs?stackId=arn%3Aaws%3Acloudformation%3Aus-east-1%3A782664677202%3Astack%2Fcf-lab-stack%2Fc61259f0-f57b-11f1-86f0-0afff63d21e5)
- `03-cf-browser.png` — Show the page text and address bar. [InstanceEndpoint](http://ec2-98-81-153-136.compute-1.amazonaws.com:80)

Keep your Learner Lab username visible in the first two captures. Open the [stack details](https://us-east-1.console.aws.amazon.com/cloudformation/home?region=us-east-1#/stacks/stackinfo?stackId=arn%3Aaws%3Acloudformation%3Aus-east-1%3A782664677202%3Astack%2Fcf-lab-stack%2Fc61259f0-f57b-11f1-86f0-0afff63d21e5) and select the relevant tab if either tab link opens the stack overview. I verified that all three Stage A screenshots are readable PNGs. Before updating the stack, I used EC2 Instance Connect to run `curl localhost` on the first instance. It returned `Hello World from Educative`.

![Stack resources](images/01-cf-resources.png)

![Stack outputs](images/02-cf-outputs.png)

![First instance in the browser](images/03-cf-browser.png)

### Stack updated

The original updated template brought `cf-lab-stack` to **UPDATE_COMPLETE** with both parameter values retained. CloudFormation added `SecondInstance` and `SecondSecurityGroup`. The change set showed `Instance` as **Modify** with **Replacement: Conditional**. The first instance kept its physical ID and received a new public URL during the update.

| Logical resource | Verified AWS ID |
| --- | --- |
| `Instance` | `i-008d846443cc0cf34` |
| `SecurityGroup` | `sg-07b9f469a929e8e01` |
| `SecondInstance` | `i-0dec42044da9542b6` |
| `SecondSecurityGroup` | `sg-0e25ede58cef93387` |

| Output | HTTP response |
| --- | --- |
| `InstanceEndpoint` (`http://ec2-54-85-81-206.compute-1.amazonaws.com:80`) | 200 — `Hello World from Educative` |
| `SecondInstanceEndpoint` (`http://ec2-3-87-235-199.compute-1.amazonaws.com:80`) | 200 — `Hello World from Second Instance` |

I verified that EC2 stored the updated user data with the hostname command. The first page still served the original text, consistent with EC2 running user data only on the first boot by default. [EC2 user data documentation](https://docs.aws.amazon.com/us_en/AWSEC2/latest/UserGuide/user-data.html)

- `04-cf-updated-resources.png` — Show all four logical resources and the stack’s **UPDATE_COMPLETE** status. [Resources](https://us-east-1.console.aws.amazon.com/cloudformation/home?region=us-east-1#/stacks/resources?stackId=arn%3Aaws%3Acloudformation%3Aus-east-1%3A782664677202%3Astack%2Fcf-lab-stack%2Fc61259f0-f57b-11f1-86f0-0afff63d21e5)
- `05-cf-updated-outputs.png` — Show both endpoint keys and values. [Outputs](https://us-east-1.console.aws.amazon.com/cloudformation/home?region=us-east-1#/stacks/outputs?stackId=arn%3Aaws%3Acloudformation%3Aus-east-1%3A782664677202%3Astack%2Fcf-lab-stack%2Fc61259f0-f57b-11f1-86f0-0afff63d21e5)
- `06-cf-second-browser.png` — Show **Hello World from Second Instance** and the browser address bar. [Second instance](http://ec2-3-87-235-199.compute-1.amazonaws.com:80)

Keep the Learner Lab username visible in screenshots 04 and 05. I verified all six CloudFormation PNGs before deleting the stack. Screenshot 05 shows both updated output URLs, and screenshot 06 shows the second URL and its expected page.

![Resources after the update](images/04-cf-updated-resources.png)

![Outputs after the update](images/05-cf-updated-outputs.png)

![Second instance in the browser](images/06-cf-second-browser.png)

Templates: [original](cloudformation/CloudFormation_Lab_Template.yaml) · [updated](cloudformation/CloudFormation_Lab_Updated_Template.yaml)

---

## Part 10.2 — Terraform

For Task 6, I ran `terraform init`, `terraform plan` and `terraform apply` against the instructor’s local configuration. Terraform added one `null_resource`, and reading `example.txt` printed `Congratulations!`.

### S3 bucket, object and policy

Stage D created `my-bucket-e20220620` in `us-east-1`. I verified `BucketOwnerPreferred`, the four bucket-level Block Public Access settings set to false, and a `public-read` ACL. Terraform tracks the bucket and all three settings. At the Stage D screenshot checkpoint, the bucket was empty.

For `07-tf-s3-apply.png`, open a terminal in `lab10/terraform` and display the actual successful apply output and the four state entries. The first attempt created the bucket, and the successful retry added the remaining three settings.

```bash
cat .lab10-logs/stage-d-apply.log
~/.local/bin/terraform state list
```

![terraform apply: bucket](images/07-tf-s3-apply.png)

Stage E added only the instructor’s `aws_s3_object.my_object`. Terraform reported **1 added, 0 changed, 0 destroyed**. S3 listed `index.html` at **216 bytes** with content type `text/html`. The downloaded file matched the local starter byte for byte.

Screenshot 08 shows the genuine saved Terraform apply output. For screenshot 09, I used the S3 console Objects tab, which shows index.html (216 bytes), as permitted by the lab instructions.

![terraform apply: index.html](images/08-tf-object-apply.png)

![index.html in the bucket](images/09-tf-s3-ls.png)

Stage F attached the instructor’s bucket policy to `my-bucket-e20220620`. Terraform reported **1 added, 0 changed, 0 destroyed**. S3 reported the policy as public, and an unsigned request for `index.html` returned **HTTP 200** with all 216 bytes matching the local file. The policy grants public `s3:GetObject` access.

I used a reviewed plan with `-refresh=false` and the temporary bucket lifecycle rule to leave the existing bucket in place. The plan created only the policy. After applying it, I restored the instructor’s configuration.

Screenshot 10 shows the bucket policy in the S3 Permissions tab, including public s3:GetObject access, as permitted by the instructor.

![Bucket policy](images/10-tf-bucket-policy.png)

### Lambda function and function URL

The Stage G apply ran in my Ubuntu terminal and added `LambdaFunction`. Screenshot 11 shows the live apply and **1 added, 0 changed, 0 destroyed**. AWS reported the function as **Active** with Python 3.11, handler `lambda.lambda_handler`, and `LabRole`. The deployed code hash matched the ZIP generated by `archive_file`.

![terraform apply: Lambda](images/11-tf-lambda-apply.png)

The Stage H manual apply added three resources. Screenshot 12 shows the successful apply and the [Function URL](https://m4vcax3erkrwdlnbkjngue3pn40ntybt.lambda-url.us-east-1.on.aws/). AWS confirmed authorization type `NONE` and both invocation permissions. The `lambda:InvokeFunction` permission is restricted to requests through the function URL.

The initial browser request displayed **Internal Server Error**. CloudWatch recorded `Status: timeout` after **3,000 ms** on 2026-12-12 at 00:05:50 (UTC+07:00), request ID `fda8121a-88aa-4099-ab24-3860cbcc27c4`. Later unsigned requests returned **HTTP 200** with all 216 bytes matching `index.html`. I verified that screenshots 12 and 13 show the same Function URL, with the live Terraform output in screenshot 12 and the sample website in screenshot 13.


![function_url output](images/12-tf-function-url.png)

![Function URL in the browser](images/13-tf-function-url-browser.png)

### EC2 instance

The Stage I manual apply created `allow-port-3000` (`sg-0565cd67c8b0959d0`). AWS confirmed inbound TCP 3000 from `0.0.0.0/0` and all outbound IPv4 traffic. Screenshot 14 shows the live inbound rule.

![Security group port 3000](images/14-tf-security-group.png)

![public_ip output](images/15-tf-public-ip.png)

The Stage J manual apply successfully created the clab-app EC2 instance (i-0c98598e5313c105f), using t2.micro, Amazon Linux 2023 and the allow-port-3000 security group. Terraform reported 1 added, 0 changed, 0 destroyed. The public IP was 18.212.231.123. I opened http://18.212.231.123:3000 and verified that the React application displayed 'Your app is Live!'.

![React app](images/16-tf-react-app.png)

My Terraform code: [main.tf](terraform/main.tf) · [lambda.py](terraform/lambda.py) · [index.html](terraform/index.html)

---

## Questions

1. In the CloudFormation **Changeset preview** of the update, which resources were added, and was the first instance changed or replaced? How can you tell?

   The preview added `SecondInstance` and `SecondSecurityGroup`. It listed the first `Instance` as **Modify** with **Replacement: Conditional**. After the update, its physical ID was still `i-008d846443cc0cf34`, so CloudFormation kept the same instance.
2. To remove everything in Part 10.1 you deleted one stack. What is the advantage compared with deleting each resource in the console?

   CloudFormation tracks the resources and their dependencies. Deleting the stack let it terminate the two instances and remove their security groups in the correct order with one command.
3. Why did you run `terraform init` again before creating the Lambda function?

   I ran terraform init again because the Lambda configuration introduced the archive provider. Terraform needed to install this provider to package lambda.py into a ZIP file.

4. What is stored in `terraform.tfstate`, and why must it **not** be committed to Git?

   The state file stores resource IDs, attributes and the mapping between Terraform configuration and actual infrastructure. It may contain sensitive information, so I keep it out of Git.

5. The `aws_s3_bucket_acl` block has a `depends_on`. What would go wrong without it?

   Terraform could apply the ACL before the ownership controls enable ACLs or before the public access block settings allow a public ACL. S3 could reject the public-read ACL in either case.
6. Compare CloudFormation and Terraform: name one thing they have in common and one difference you noticed in this lab.

   Both tools use Infrastructure as Code to create and remove resources automatically. CloudFormation is AWS-specific and manages resources as a stack, while Terraform supports multiple providers and tracks resources using a state file.


## Problems and how I solved them (optional)

The AWS provider created the bucket, then received an explicit denial from the Learner Lab service control policy when reading optional S3 Object Lock metadata. After confirming the bucket belonged to this account and was empty, I cleared its Terraform taint. I used a reviewed plan with `-refresh=false` and a temporary lifecycle rule so Terraform would leave the bucket in place and apply only the three remaining settings. AWS confirmed all three settings, and I restored the instructor’s configuration. The denied read can still affect a normal Terraform refresh. The first and successful apply logs are saved locally under `terraform/.lab10-logs/`. For Stage E, I used the same temporary lifecycle rule and a reviewed plan with `-refresh=false`. The plan added only the object. After the apply, I restored the instructor’s configuration and checked the uploaded file through S3.

## AI note (optional)

AI suggested using a reviewed Terraform plan with -refresh=false because the Learner Lab denied the Object Lock metadata read. I checked the planned changes, verified the actual AWS resources and captured the live terminal results for the later stages.

## Clean up

CloudFormation reported `DELETE_COMPLETE` after I deleted `cf-lab-stack`. EC2 reported both instances (`i-008d846443cc0cf34` and `i-0dec42044da9542b6`) as `terminated`. Both security groups (`sg-07b9f469a929e8e01` and `sg-0e25ede58cef93387`) and their instances’ root EBS volumes were gone.

- [x] Stack `cf-lab-stack` deleted.
For Terraform cleanup, I prepared and reviewed a saved destroy plan:

```bash
terraform plan -destroy -refresh=false -out=stage-final-destroy.tfplan
terraform apply stage-final-destroy.tfplan
```

The actual result was:

```text
Apply complete! Resources: 0 added, 0 changed, 12 destroyed.
```

The Terraform state list was empty. AWS confirmed that the EC2 instance was terminated and its root EBS volume and network interface no longer existed. I also deleted the automatically created CloudWatch log group and verified that it was removed.

No remaining Lab 10 resources were identified in these checks.

- [x] Terraform destruction completed successfully using the reviewed destroy plan.
