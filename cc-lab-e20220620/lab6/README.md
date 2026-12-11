# Cloud Lab 6 Submission — S3 Events with AWS Lambda

[Course instructions and report template](https://github.com/RathpiseyAlpha/ITC-I5GIC-CC/tree/main/labs/lab6)

- **Student name:** Peng Seyha
- **Student ID:** e20220620
- **Learner Lab user name:** `user5623008=PENG_SEYHA`
- **Bucket name:** `my-bucket-782664677202`
- **Date completed:** 2026-12-11

---

## Files sorted by type

![Uploaded file moved into its type folder](images/01-s3-organized.png)

I uploaded each file individually with `PutObject` in `us-east-1` and verified its move before uploading the next file. The final S3 listing showed the three destination keys and no objects at the bucket root.

| Uploaded file | Verified S3 key | Size |
| --- | --- | ---: |
| `lab6-test.png` | `png/lab6-test.png` | 69 bytes |
| `lab6-test.txt` | `txt/lab6-test.txt` | 25 bytes |
| `lab6-test.pdf` | `pdf/lab6-test.pdf` | 598 bytes |

## CloudWatch logs

![CloudWatch log events](images/02-cloudwatch-logs.png)

CloudWatch Logs recorded three invocations in `/aws/lambda/educative-lambda-function`. Each had matching `START`, `END`, and `REPORT` entries and no error entries. The count output appeared at the following times on December 11, 2026 (UTC+07:00).

| Upload | Time | Counts in the log |
| --- | --- | --- |
| PNG | 11:24:50.234 | 1 PNG |
| TXT | 11:25:14.973 | 1 PNG, 1 TXT |
| PDF | 11:25:18.274 | 1 PDF, 1 PNG, 1 TXT |

## Function code

My function code is in [lambda_function.py](lambda_function.py). I deployed the Python block from the course handout to `educative-lambda-function` using Python 3.12, x86_64, and the existing `LabRole`. The AWS code hash matched the local deployment ZIP. The bucket notification listed only `s3:ObjectCreated:Put` and had no prefix or suffix filters.

---

## Questions

1. Describe, step by step, what happens from the moment you click **Upload** until the log line appears in CloudWatch. Name each AWS service involved.

   Amazon S3 stores the uploaded object and sends an event with the bucket name and key to AWS Lambda. Lambda assumes the AWS IAM execution role `LabRole`. The handler reads the extension, copies the object to the matching S3 prefix, deletes the original, then lists the objects to count each type. The function prints the counts, and Lambda sends its output to Amazon CloudWatch Logs.
2. Why was the trigger limited to **PUT** events? What would happen with **All object create events**?

   A small upload uses `PutObject`. The function uses `CopyObject`, which produces a separate copy event. The PUT-only trigger responds to the upload and excludes the function's copy event. Selecting **All object create events** also delivers the copy event. This code would try to copy the organized object onto itself, which S3 rejects, and Lambda could retry the failed invocation.
3. The function uses `LabRole`. Which two permissions does this role need for the function to work?

   The role needs two sets of permissions. For Amazon S3 it needs to list the bucket and read, write, and delete objects (`s3:ListBucket`, `s3:GetObject`, `s3:PutObject`, `s3:DeleteObject`). For CloudWatch Logs it needs to create the log group and log streams and write events (`logs:CreateLogGroup`, `logs:CreateLogStream`, `logs:PutLogEvents`).
4. You never started or stopped a server in this lab. Who runs your code, and what do you pay for?

   AWS Lambda provisions and manages the compute that runs the handler. On-demand Lambda pricing is based on the number of requests and the billed duration at the configured memory size, subject to the free tier. [AWS Lambda pricing](https://aws.amazon.com/lambda/pricing/)

## Problems and how I solved them (optional)

The installed CLI returned `badly formed help string` for `aws s3api list-objects-v2`. I used `aws s3 ls --recursive` to verify the final S3 keys and CloudWatch Logs to verify the counts.

## AI note (optional)

The assistant suggested using `s3api put-object` for the small uploads and checking each move before sending the next file. I verified the PUT-only notification in AWS and matched the three uploads to the S3 listing and CloudWatch count lines.

## Clean up

After both screenshots were captured, I deleted `educative-lambda-function`, emptied `my-bucket-782664677202`, and deleted the bucket. AWS confirmed the function was missing (`ResourceNotFoundException`) and the bucket was missing (`404 Not Found`).

- [x] Lambda function deleted.
- [x] S3 bucket emptied and deleted.
