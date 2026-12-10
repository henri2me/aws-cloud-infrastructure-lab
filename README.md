# AWS Cloud Infrastructure & Security Lab

**Author:** Matthew Henriques | **Type:** Independent hands-on project

## Overview

I deployed an NGINX web server on an Ubuntu EC2 instance in AWS to practice cloud networking, Linux administration, network access control, troubleshooting, and infrastructure monitoring. The goal was to apply traditional networking and security concepts in a cloud environment.

## Technologies Used

- Amazon EC2 and Amazon VPC
- AWS security groups and Amazon CloudWatch
- Ubuntu Linux and NGINX
- SSH, HTTP, TCP/IP, and PowerShell

## Architecture

```mermaid
flowchart TD
    PC[Local computer] -->|HTTP 80 / SSH 22| Internet[Internet]
    Internet --> IGW[Internet gateway]
    subgraph VPC[Amazon VPC]
        RT[Public subnet route table]
        subgraph Subnet[Public subnet]
            SG[Security group]
            EC2[Ubuntu EC2 instance / NGINX]
            SG --> EC2
        end
        RT --> SG
    end
    IGW --> RT
    EC2 -. EC2 metrics .-> CW[Amazon CloudWatch]
```

## 1. Cloud Network Configuration

I configured a VPC, public subnet, route table, and internet gateway to provide connectivity for the EC2 instance.

![VPC resource map](screenshots/vpc-resource-map.png)

## 2. EC2 Deployment and Web Server

I launched an Ubuntu EC2 instance, connected through SSH, and installed NGINX. I then deployed a custom HTML webpage and verified that it could be accessed from my computer over HTTP.

```bash
sudo apt update
sudo apt install nginx -y
sudo systemctl enable --now nginx
curl http://localhost
```

![EC2 instance details](screenshots/ec2-instance.png)

![Working NGINX website](screenshots/nginx.png)

## 3. Network Security

I configured AWS security group inbound rules to restrict access to the server. SSH access used a specific source IPv4 address rather than allowing connections from the entire internet. HTTP access was modified during testing to validate the effects of security group rules.

| Protocol | Port | Purpose |
| --- | --- | --- |
| TCP | 22 | SSH administration |
| TCP | 80 | HTTP web traffic |

![Security group configuration](screenshots/security-group.png)

### Access Control Validation

I tested TCP connectivity from my Windows computer before and after modifying the HTTP inbound rule.

```powershell
Test-NetConnection <EC2_PUBLIC_IP> -Port 80
```

| Test | Result |
| --- | --- |
| HTTP inbound rule removed | TCP connection blocked |
| HTTP inbound rule restored | TCP connection successful |

![HTTP blocked](screenshots/firewall-blocked.png)

![HTTP allowed](screenshots/firewall-allowed.png)

This demonstrated how AWS security groups can control network access without restarting an EC2 instance.

## 4. Troubleshooting

Initially, the website was inaccessible in my browser. I used PowerShell's `Test-NetConnection` to verify that TCP port 80 was reachable. The successful connection helped narrow down the problem to the application protocol rather than basic network connectivity. I identified that I was using HTTPS instead of HTTP. Switching to HTTP resolved the issue because TLS and port 443 had not been configured for this lab.

## 5. Infrastructure Monitoring

I used Amazon CloudWatch to review EC2 monitoring metrics, including CPU utilization, network traffic, and instance health checks. These metrics provide visibility into resource utilization and availability.

![CloudWatch monitoring](screenshots/cloudwatch.png)

## Lessons Learned

- How VPCs, subnets, route tables, and internet gateways work together.
- How to deploy and administer a Linux web server in AWS.
- How to configure and validate stateful cloud network access controls.
- How to distinguish TCP connectivity issues from application protocol issues.
- How to review cloud infrastructure health and performance metrics.

## Future Improvements

- Configure HTTPS with TLS certificates.
- Automate infrastructure deployment using Terraform.
- Implement IAM roles with least-privilege permissions.
- Configure centralized application logs and monitoring alarms.

## Scope

This is a temporary educational lab, not a production-ready deployment. No credentials or private keys are included in this repository.
