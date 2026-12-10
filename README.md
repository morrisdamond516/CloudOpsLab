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
