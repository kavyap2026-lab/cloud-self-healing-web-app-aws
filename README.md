# Self-Healing Cloud Infrastructure on AWS

## Overview
A highly available, fault-tolerant AWS infrastructure that automatically 
recovers from instance failures with zero manual intervention.

## Architecture
                 Users
                   │  
                   ▼
    ┌──────────────────────────────┐
    │   Application Load Balancer  │
    │   (Health Check: every 30s)  │
    └───────────┬──────────────────┘
                   │
          ┌────────┴────────┐
          ▼                 ▼
    ┌─────────────┐   ┌─────────────┐
    │  EC2 (AZ-1) │   │  EC2 (AZ-2) │
    └─────────────┘   └─────────────┘
           │                 │
           └────────┬────────┘
                    │
                    ▼
    ┌──────────────────────────────┐
    │   Auto Scaling Group         │
    │   Min: 2  │  Max: 4          │
    │   Scale-out: CPU > 70%       │
    │   Scale-in:  CPU < 30%       │
    └──────────────┬───────────────┘
                   │
                   ▼
    ┌──────────────────────────────┐
    │   CloudWatch (5 Alarms)      │
    │   • CPU Utilisation          │
    │   • Network In / Out         │
    │   • EC2 Status Check         │
    │   • Disk Usage               │
    └──────────────┬───────────────┘
                   │
                   ▼
    ┌──────────────────────────────┐
    │   SNS Alert                  │
    │   → Auto-replace failed      │
    │     instance                 │
    └──────────────────────────────┘
                  ▲
    ┌──────────────┴───────────────┐
    │   Jenkins CI/CD              │◄── GitHub Webhook
    └──────────────────────────────┘

## Tech Stack
- **Cloud:** AWS EC2, ALB, Auto Scaling, CloudWatch, SNS
- **CI/CD:** Jenkins + GitHub Webhooks
- **OS:** Amazon Linux 2

## Key Design Decisions
| Decision | Reason |
|---|---|
| Multi-AZ deployment | Eliminate single point of failure |
| ALB health checks every 30s | Fast detection of unhealthy instances |
| CloudWatch alarm threshold: CPU > 70% | Trigger scale-out before degradation |
| Cost-aware scale-in policy | Terminate excess instances after load drops |

## Observability
- 5 CloudWatch alarms: CPU, network in/out, status check, disk usage
- Dashboard for real-time cluster health monitoring
- Log analysis for root cause identification during incidents

## What I Learned
- Simulated instance failures to validate self-healing end-to-end
- Tuned Auto Scaling cooldown periods to avoid thrashing
- Configured IAM roles with least-privilege for EC2 and CloudWatch access

## Note
AWS infrastructure has been decommissioned after free tier expiry.
This repository documents the architecture, configuration decisions, and learnings.
