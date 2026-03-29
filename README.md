# AWS Auto-Scaling EC2 Infrastructure with Terraform

## Overview

Production-grade auto-scaling web infrastructure on AWS, fully provisioned with Terraform. Automatically adds or removes EC2 instances based on CPU load — no manual intervention required.

## Architecture
```
Internet
   │
   ▼
Application Load Balancer
   │
   ├──▶ EC2 Instance (us-east-1a)
   └──▶ EC2 Instance (us-east-1b)
        │
        └── Auto Scaling Group
              ├── Scale UP when CPU > 70%
              └── Scale DOWN when CPU < 30%
```

## What Gets Deployed

| Resource | Purpose |
|---|---|
| `aws_vpc` | Private network for all resources |
| `aws_subnet` x2 | One subnet per availability zone |
| `aws_internet_gateway` | Allows internet access |
| `aws_lb` | Application Load Balancer |
| `aws_lb_target_group` | Routes traffic to EC2 instances |
| `aws_launch_template` | Blueprint for new EC2 instances |
| `aws_autoscaling_group` | Manages EC2 fleet automatically |
| `aws_autoscaling_policy` x2 | Scale up and scale down policies |
| `aws_cloudwatch_metric_alarm` x2 | CPU alarms that trigger scaling |

## Scaling Rules

| Condition | Action |
|---|---|
| CPU > 70% for 4 minutes | Add 1 EC2 instance |
| CPU < 30% for 4 minutes | Remove 1 EC2 instance |

## Prerequisites

- AWS account
- Terraform >= 1.5
- AWS CLI configured with valid credentials

## Deploy
```bash
cd terraform
terraform init
terraform plan
terraform apply
```

After deploy, Terraform will output your load balancer URL.
Open it in your browser to see the live site!

## Verify Auto Scaling
```bash
# Check how many instances are running
aws autoscaling describe-auto-scaling-groups \
  --auto-scaling-group-names aws-autoscaling-asg

# Check CloudWatch alarms
aws cloudwatch describe-alarms \
  --alarm-names aws-autoscaling-high-cpu aws-autoscaling-low-cpu
```

## Tear Down
```bash
terraform destroy
```

## Key Concepts

**VPC** — A private isolated network on AWS. All resources live inside it.

**Load Balancer** — Distributes incoming traffic evenly across all EC2 instances. If one instance goes down, traffic is automatically routed to healthy ones.

**Auto Scaling Group** — Monitors your fleet and automatically adds instances when traffic spikes and removes them when traffic drops. You only pay for what you use.

**Launch Template** — A blueprint that tells AWS exactly how to create a new EC2 instance when scaling up.

**CloudWatch Alarms** — Watch CPU metrics and trigger scaling policies automatically.

## Tech Stack

- **AWS VPC** — Networking
- **AWS EC2** — Compute
- **AWS ALB** — Load balancing
- **AWS Auto Scaling** — Automatic scaling
- **AWS CloudWatch** — Monitoring and alarms
- **Terraform** — Infrastructure as Code