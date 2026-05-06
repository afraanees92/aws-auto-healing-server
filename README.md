# AWS Auto-Healing Server Project

## Project Overview
This project demonstrates an automated self-healing infrastructure built using AWS services including EC2, CloudWatch, SNS, Lambda, and IAM.

The system continuously monitors the CPU utilization of an EC2 instance. Whenever CPU usage exceeds 80%, CloudWatch triggers an alarm which activates SNS email notifications and invokes a Lambda function to automatically perform recovery actions on the server.


## AWS Services Used
- Amazon EC2
- Amazon CloudWatch
- AWS Lambda
- Amazon SNS
- IAM
- Amazon Linux 2023


## Workflow
1. Launch an EC2 instance.
2. Install the stress tool to simulate high CPU usage.
3. Configure a CloudWatch alarm for CPU utilization above 80%.
4. Create SNS email notifications.
5. Create an IAM role with required permissions.
6. Create a Lambda function for auto-healing actions.
7. Trigger high CPU usage using stress testing.
8. CloudWatch detects the issue and changes alarm state.
9. SNS sends email notifications.
10. Lambda automatically performs recovery actions on the EC2 instance.


## Stress Test Command
stress --cpu 2 --timeout 120


## Features
- Automated monitoring
- Real-time alert notifications
- Auto-healing mechanism
- Event-driven server recovery
- Cloud-native DevOps workflow

  
## Outcome
Successfully implemented a self-healing AWS infrastructure capable of detecting high CPU usage and automatically triggering recovery actions without manual intervention.

## Author
Afra Anees
