# Cloud Lab 8 Submission — Cost Estimation

[Instructor instructions](https://github.com/RathpiseyAlpha/ITC-I5GIC-CC/blob/main/labs/lab8/lab8-instruction.md) · [Official report template](https://github.com/RathpiseyAlpha/ITC-I5GIC-CC/blob/main/labs/lab8/README.md)

- **Student name:** Peng Seyha
- **Student ID:** e20220620
- **Date completed:** December 11, 2026
- **Public estimate link:** [AWS Pricing Calculator estimate](https://calculator.aws/#/estimate?id=d2242f17e19351d26ed4de15fb4a3b70da25c522)
- **CSV export:** [estimate.csv](estimate.csv)

---

## 1. Services added

![My Estimate with three services](images/01-services-added.png)

## 2. Load balancer configuration

![Elastic Load Balancing configuration](images/02-load-balancer.png)

## 3. EC2 configuration

![EC2 configuration](images/03-ec2.png)

The screenshot shows `t4g.small`, Daily spike traffic, On-Demand pricing, and 30 GB of gp3 storage. The IOPS and throughput fields are left at their defaults.

## 4. Cost summary

![Estimate summary](images/04-summary.png)

The estimate uses **US West (Oregon)** and has **$0.00** in upfront costs. The figures below come from the calculator and its CSV export.

| Service | Monthly cost (USD) | 12-month cost (USD) |
|---|---:|---:|
| Elastic Load Balancing | 51.47 | 617.64 |
| Amazon EC2 | 32.19 | 386.31 |
| Amazon RDS for MySQL | 285.07 | 3,420.84 |
| **Total** | **368.73** | **4,424.76** |

The calculator reports **$4,424.76** for the first year. The service-level figures in the CSV add up to **$4,424.79**. The EC2 row retains `32.1925` USD per month, while the displayed estimate uses two decimal places.

## 5. CSV export

![CSV export](images/05-csv-export.png)

The screenshot shows the exported CSV details in a spreadsheet. The AWS export confirmation dialog is outside the capture.

## 6. Shared link

![Share dialog](images/06-share-link.png)

The Share dialog confirms the estimate was saved and displays the same estimate ID as the public link above.

---

## Questions

1. Which service costs the most in your estimate? Give one reason from its configuration.

   Amazon RDS for MySQL costs the most at **$285.07 per month**. The Multi-AZ setup adds a standby database instance in another Availability Zone for failover.
2. Change the RDS deployment from **Multi-AZ** to **Single-AZ** (do not save it in your shared estimate). How does the RDS cost change, and what do you lose by choosing Single-AZ?

   The calculator comparison showed **$140.71 per month** for Single-AZ, down from **$285.07** for Multi-AZ. That saves **$144.36 per month (50.64%)**. With Single-AZ, I would lose the standby in another Availability Zone and the ability to fail over to it automatically.
3. The EC2 workload uses **Daily spike traffic** (1 instance, 2 at peak). Why is this cheaper than running 2 instances all the time?

   Most of the time, the app needs only one instance. The second instance runs during weekday peaks, so I pay for fewer instance-hours than I would with two instances running all the time.
4. Why is it useful to estimate the cost of an architecture **before** deploying it?

   Estimating first helps me see whether the design fits the budget and which services cost the most. I can compare options and adjust the design before I start paying for resources.

## AI note (optional)

The assistant suggested comparing Single-AZ separately from the shared estimate. I recorded the Single-AZ result and checked that the exported estimate still lists Multi-AZ.
