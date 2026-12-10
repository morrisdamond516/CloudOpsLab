# Cloud Operations Lab

A small AWS operations lab in US East (N. Virginia). Version 1 is the account foundation: an IAM user and group, an S3 bucket, a budget, a monitored EC2 instance, and a habit of stopping the server when it is not in use.

The instance disk is the default Amazon Linux install. The portfolio piece is the infrastructure and the cost control around it.

## What was built

| Piece | Name | What it shows |
| --- | --- | --- |
| IAM user | `cloud-engineer` | Day-to-day sign-in is an IAM user, in one group |
| IAM group | `CloudEngineers` | Permissions are attached to the group |
| S3 | `damond-cloud-ops-lab-847883042581-us-east-1-an` | General purpose bucket, created December 4, 2026 |
| EC2 | `CloudOpsLab-Server` (`i-0a691dc352367c1bd`) | t3.micro in `us-east-1c`, key pair `CloudOpsLabKey` |
| CloudWatch | `CloudOpsLab-StatusCheckAlarm` | Status check alarm. State was OK after the instance started |
| Budget | `CloudOpsLabBudget` | $10 threshold. $0.14 used, health OK |

The instance security group is `launch-wizard-1` and allows SSH. Tightening that rule to a single address is the next hardening step. The alarm watches the status check and has no notification action yet, so it does not email anyone.

## Architecture

```mermaid
flowchart LR
  user[IAM user cloud-engineer]
  group[Group CloudEngineers]
  ec2[CloudOpsLab-Server t3.micro]
  alarm[Status check alarm]
  bucket[S3 lab bucket]
  budget[Budget 10 USD]

  user --> group
  user --> ec2
  user --> bucket
  ec2 --> alarm
  budget --> user
```

## Why these services

This version is an account foundation, so each service is the smallest one that does its job. The notes below are the explanation, in the order you can say it.

**IAM user and group.** Daily work should not use the root user. Root can close the account, and its permissions cannot be limited. The IAM user `cloud-engineer` can be limited. The group `CloudEngineers` holds the permissions, so another person gets the same access by joining the group. Attaching the same policies to each user one by one is the version that gets messy as soon as there is a second person.

**S3.** Lab files should outlive the server. Anything stored only on the instance disk is deleted when that server is terminated. The bucket keeps objects after the instance is gone. This lab has no database and no website, so a database or a content-delivery network would add a bill for files that are just objects.

**EC2, size t3.micro.** The exercise was to launch one Linux machine, attach a key pair and a security group, then start and stop it. `t3.micro` is a small burstable size, which is enough for a server with no application on it. A larger size would cost more for the same empty machine. Lambda was the wrong tool because there was no function to run. A load balancer, a private network, and a NAT gateway were the wrong tools because nothing needed to sit behind them.

**Key pair and security group.** The key pair `CloudOpsLabKey` is how SSH logs in. The security group `launch-wizard-1` is the firewall, and it allows SSH. The weak part of this version is that SSH is open to the internet. The tighter rule is one home IP address. The private key stays off GitHub.

**CloudWatch status-check alarm.** The useful question for this server was whether the instance failed its health check. `CloudOpsLab-StatusCheckAlarm` watches that built-in status check. A custom metric would need an agent or an application on the server, and this server has neither. After the instance was started, the alarm moved to OK. It still has no SNS topic, so it records the state and does not email anyone.

**Budget.** `CloudOpsLabBudget` is a $10 alert. A budget tells you when spend crosses a line. It does not turn resources off. That is the right tool for an account whose credits have expired and whose owner wants a warning before a small lab becomes a surprise. The billing console shows what already happened. The budget is what speaks up.

**Stop the instance, then terminate it when the disk should go too.** Stopping ends the compute charge and releases the public address. The 8 GB root volume stays and keeps billing. Terminating deletes the server and that volume. The screenshots and this page are the record, so the running machine is no longer needed for the portfolio.

**Region.** Everything is in `us-east-1` because that is where these resources were created. Copying them to another region would not change the lesson.

## Screenshots

These were taken on December 9, 2026. The instance was started for the screenshots and stopped again the same night.

**Running, just after start.** Status checks were still initializing in this frame. The public address was temporary and was released when the instance stopped.

![EC2 instance running](screenshots/ec2-running.png)

**Stopped.** Compute billing stops here. The 8 GB root volume is still attached.

![EC2 instance stopped](screenshots/ec2-stopped.png)

**S3 bucket.**

![S3 bucket](screenshots/s3-bucket.png)

**IAM user `cloud-engineer`, member of one group.**

![IAM user](screenshots/iam-user.png)

**IAM group `CloudEngineers`, one user, permissions defined.**

![IAM group](screenshots/iam-group.png)

**Budget at $10, with $0.14 used.** A budget sends an alert. It does not stop spending.

![AWS budget](screenshots/budget.png)

**Status-check alarm in OK, with no notification action.**

![CloudWatch alarm](screenshots/cloudwatch-alarm.png)

## Resume bullet

Built a cost-aware AWS lab in us-east-1: an IAM user and group, an S3 bucket, a t3.micro with a CloudWatch status-check alarm, and a $10 budget, then stopped the instance after verification so compute charges do not continue.

## Still open on this lab

- Add an SNS action so the status-check alarm notifies someone.
- Restrict SSH on `launch-wizard-1` to one IP address.
- The root volume keeps billing until the instance is terminated. Terminating deletes the server.

The SSH private key is not in this repository.
