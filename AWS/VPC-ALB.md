# AWS Core Concepts — Linux Administrator Guide

---

## Table of Contents
1. [VPC](#1-vpc)
2. [IGW — Internet Gateway](#2-igw--internet-gateway)
3. [NAT Gateway](#3-nat-gateway)
4. [Security Group](#4-security-group)
5. [NACL](#5-nacl)
6. [EC2](#6-ec2)
7. [Lost Key Pair — Access Recovery](#7-lost-key-pair--access-recovery)
8. [EC2 Serial Console](#8-ec2-serial-console)
9. [ALB — Application Load Balancer](#9-alb--application-load-balancer)
10. [EFS — Elastic File System](#10-efs--elastic-file-system)
11. [Scenario Based Interview Questions](#11-scenario-based-interview-questions)

---

## 1. VPC

Your own isolated network inside AWS. Every resource (EC2, RDS, EFS) lives inside a VPC.

**Key components:**
- **Subnets** — divide VPC into smaller networks (public or private)
- **Route Tables** — control where traffic goes
- **CIDR Block** — IP range of your VPC (e.g. 10.0.0.0/16)

**Public Subnet** — has route to IGW, resources can reach internet  
**Private Subnet** — no direct internet, uses NAT Gateway to go outbound

---

## 2. IGW — Internet Gateway

The door between your VPC and the internet.

- Attach to VPC and add route `0.0.0.0/0 → IGW` in route table
- Without IGW → no internet in or out
- EC2 needs IGW + public IP to be reachable from internet
- Highly available by default — no management needed

---

## 3. NAT Gateway

Allows EC2s in **private subnets to reach the internet** without being reachable from outside.

- Sits in a **public subnet**
- Private subnet route table points `0.0.0.0/0` to NAT Gateway
- NAT Gateway uses IGW to reach internet
- **Outbound only** — internet cannot initiate connection back

```
Private EC2 → NAT Gateway (public subnet) → IGW → Internet
Internet    → Cannot initiate connection to private EC2
```

| Feature | NAT Gateway | NAT Instance |
|---|---|---|
| Managed by | AWS | You |
| Availability | Highly available | Single point of failure |
| Scaling | Automatic | Manual |
| Recommended | Yes | Legacy only |

---

## 4. Security Group

**Stateful firewall** at the EC2 (instance) level.

- **Stateful** — inbound allowed = response automatically allowed outbound
- Default: all inbound denied, all outbound allowed
- **Allow rules only** — no deny rules
- Changes apply immediately
- Multiple rules evaluated — all rules checked (not first-match)

---

## 5. NACL

**Stateless firewall** at the **subnet** level.

- **Stateless** — must explicitly allow both inbound AND outbound
- Rules are numbered — **lowest number evaluated first**
- Supports **allow and deny** rules
- Applied to entire subnet, not individual instances
- Must allow ephemeral ports (1024-65535) for return traffic

| Feature | Security Group | NACL |
|---|---|---|
| Level | Instance | Subnet |
| Stateful | Yes | No |
| Deny rules | No | Yes |
| Rule evaluation | All rules | Lowest number first |
| Default | Deny all inbound | Allow all |

---

## 6. EC2

Virtual machine in AWS. Key things for Linux admins:

- **Instance type** — CPU/RAM size (t3.micro, m5.large)
- **AMI** — OS image (RHEL, Amazon Linux, Ubuntu)
- **Key Pair** — SSH access using private key
- **Security Group** — attached firewall
- **User Data** — bootstrap script that runs at first boot
- **Instance Profile** — IAM role attached for AWS API access

---

## 7. Lost Key Pair — Access Recovery

### Method 1 — EC2 Serial Console (Easiest, instance stays running)
- AWS Console → EC2 → Connect → EC2 Serial Console
- Requires OS password to be set for the user
- Works without SSH or key pair

### Method 2 — SSM Session Manager (Best for fleets)
- AWS Console → Systems Manager → Session Manager
- No SSH or key needed
- Requires SSM agent running + IAM role on EC2

### Method 3 — Edit User Data (Instance must be stopped)
1. Stop the instance
2. Actions → Instance Settings → Edit User Data
3. Add script to inject new public key into `~/.ssh/authorized_keys`
4. Start instance — script runs on boot
5. SSH in with new key

### Method 4 — Detach Root Volume (Instance must be stopped)
1. Stop the instance
2. Detach root EBS volume
3. Attach it to another EC2 as secondary volume
4. Mount it: `mount /dev/xvdf1 /mnt/recovery`
5. Add new public key to `/mnt/recovery/home/ec2-user/.ssh/authorized_keys`
6. Unmount → detach → reattach to original instance → start

---

## 8. EC2 Serial Console

Direct out-of-band console access to EC2 — works even when network is down or SSH is broken.

- AWS Console → EC2 → Connect → EC2 Serial Console
- Must be **enabled at account level** first (EC2 → Account Settings)
- Requires console password set on the OS user
- Use cases: broken sshd config, bad fstab, boot failures, kernel panics

---

## 9. ALB — Application Load Balancer

### What is ALB?

ALB (Application Load Balancer) works at **Layer 7 (HTTP/HTTPS)**. It distributes incoming web traffic across multiple EC2 instances (or containers or IPs) based on rules you define. It understands HTTP — it can route based on URL path, hostname, headers, and query strings.

```
User Request (HTTP/HTTPS)
        │
        ▼
    ALB (Layer 7)
        │
   ┌────┴────┐
   ▼         ▼
EC2-1      EC2-2      ← Target Group
```

---

### ALB Terminology

| Term | What it means |
|---|---|
| **Listener** | The port and protocol ALB listens on (e.g. port 80 HTTP, port 443 HTTPS) |
| **Target Group** | A group of EC2s (or IPs or Lambdas) that receive traffic |
| **Target** | Individual EC2 instance or IP inside a target group |
| **Rule** | Condition that decides which target group gets the request |
| **Health Check** | ALB periodically pings targets to check if they are healthy |
| **Sticky Sessions** | Binds a user's session to a specific target using a cookie |
| **Access Logs** | ALB logs every request to S3 for auditing |
| **Security Group** | ALB has its own SG — EC2 SG must allow traffic from ALB's SG |
| **SSL Certificate** | Attach ACM certificate to ALB for HTTPS termination |
| **SSL Termination** | ALB decrypts HTTPS traffic and sends plain HTTP to EC2s |
| **Cross-Zone Load Balancing** | Distributes traffic evenly across all AZs (enabled by default on ALB) |
| **Idle Timeout** | How long ALB keeps an idle connection open (default 60 seconds) |
| **Deregistration Delay** | Time ALB waits before removing an unhealthy target (default 300 seconds) |

---

### Layer 7 Routing — What Makes ALB Powerful

ALB can route based on:

| Rule Type | Example |
|---|---|
| Path-based | `/api/*` → API servers, `/images/*` → image servers |
| Host-based | `app.example.com` → App servers, `admin.example.com` → Admin servers |
| HTTP Header | Route based on User-Agent or custom header |
| Query String | `?version=v2` → new target group |
| HTTP Method | Route GET and POST to different targets |

---

### Health Checks

ALB sends periodic HTTP requests to each target to check if it is alive.

| Setting | Default | Meaning |
|---|---|---|
| Protocol | HTTP | Protocol used for health check |
| Path | / | URL path checked |
| Healthy threshold | 5 | Consecutive successes to mark healthy |
| Unhealthy threshold | 2 | Consecutive failures to mark unhealthy |
| Timeout | 5 sec | Time to wait for response |
| Interval | 30 sec | Time between checks |

If a target fails health checks → ALB stops sending traffic to it automatically.

---

### Steps to Create an ALB

#### Step 1 — Prepare EC2 Instances
- Launch at least 2 EC2s in **different AZs** (for high availability)
- Install and start your web server (Apache/Nginx)
- Security Group on EC2: allow inbound **HTTP port 80 from ALB's Security Group** (not from 0.0.0.0/0)

#### Step 2 — Create a Target Group
- AWS Console → EC2 → Target Groups → Create Target Group
- Target type: **Instances**
- Protocol: **HTTP**, Port: **80**
- VPC: select your VPC
- Health check path: `/` (or a specific health endpoint like `/health`)
- Register your EC2 instances as targets
- Click **Create Target Group**

#### Step 3 — Create the ALB
- AWS Console → EC2 → Load Balancers → Create Load Balancer
- Choose **Application Load Balancer**
- Name: give it a name
- Scheme: **Internet-facing** (public) or **Internal** (private)
- IP address type: IPv4
- VPC: select your VPC
- Subnets: select **at least 2 public subnets** in different AZs
- Security Group: create or select one that allows **inbound HTTP 80 and HTTPS 443** from internet

#### Step 4 — Configure Listener
- Listener: **HTTP — Port 80**
- Default action: **Forward to** your target group created in Step 2
- (Optional) Add HTTPS listener on port 443 and attach ACM SSL certificate

#### Step 5 — Review and Create
- Review all settings
- Click **Create Load Balancer**
- Wait for ALB state to become **Active** (takes 1-2 minutes)

#### Step 6 — Test the ALB
- Copy the **DNS name** of the ALB (e.g. `my-alb-1234567890.ap-south-1.elb.amazonaws.com`)
- Open in browser — traffic should reach your EC2s
- Check Target Group → Targets tab — all targets should show **healthy**

#### Step 7 — (Optional) Path-Based Routing
- Go to ALB → Listeners → View/Edit Rules
- Add a new rule:
  - IF path is `/api/*` → Forward to API target group
  - IF path is `/static/*` → Forward to static server target group

#### Step 8 — (Optional) HTTPS with ACM
- Request a certificate in **AWS Certificate Manager (ACM)**
- Add HTTPS listener on port 443 to ALB
- Attach ACM certificate
- Add redirect rule: HTTP 80 → HTTPS 443

---

### Security Group Setup for ALB (Important)

```
Internet
    │
    ▼
ALB Security Group
    Inbound: 80, 443 from 0.0.0.0/0
    Outbound: 80 to EC2 SG
    │
    ▼
EC2 Security Group
    Inbound: 80 from ALB SG only (not internet directly)
    Outbound: all allowed
```

EC2s should **not** be directly accessible from the internet — only via ALB.

---

### ALB vs NLB vs CLB

| Feature | ALB | NLB | CLB (Legacy) |
|---|---|---|---|
| Layer | 7 (HTTP/HTTPS) | 4 (TCP/UDP) | 4 and 7 |
| Routing | Path, host, header | IP and port only | Basic |
| SSL termination | Yes | Yes (passthrough too) | Yes |
| Use case | Web apps, APIs | High performance, TCP | Legacy only |
| Static IP | No (use NLB) | Yes | No |
| WebSocket | Yes | Yes | No |

---

## 10. EFS — Elastic File System

Managed shared file storage. Multiple EC2s can mount simultaneously via NFS.

### Install (Amazon Linux)
```bash
dnf install -y amazon-efs-utils
```

### Install (RHEL — build from source)
```bash
dnf install -y git make rpm-build gcc rust cargo openssl-devel nfs-utils stunnel
git clone https://github.com/aws/efs-utils
cd efs-utils
make rpm
dnf install -y build/amazon-efs-utils*rpm
```

### Mount Commands
```bash
# Create mount point
mkdir -p /mnt/efs

# Mount helper (recommended)
mount -t efs fs-xxxxxxxx:/ /mnt/efs

# Mount with TLS
mount -t efs -o tls fs-xxxxxxxx:/ /mnt/efs

# Native NFS
mount -t nfs4 -o nfsvers=4.1 fs-xxxxxxxx.efs.<region>.amazonaws.com:/ /mnt/efs

# Verify
df -h | grep efs

# Unmount
umount /mnt/efs
```

### Persistent Mount — /etc/fstab
```
fs-xxxxxxxx:/ /mnt/efs efs _netdev,tls 0 0
```

Test without reboot:
```bash
mount -a
```

### Common Issues

| Symptom | Cause | Fix |
|---|---|---|
| Mount hangs | SG not allowing TCP 2049 | Open port 2049 on mount target SG |
| Connection timed out | No mount target in AZ | Create mount target in EC2's AZ |
| DNS fails | VPC DNS not enabled | Enable DNS hostnames in VPC |
| Permission denied | POSIX ownership mismatch | `chown` the EFS directory |
| Mount lost after reboot | Missing `_netdev` | Add `_netdev` to fstab |

### Troubleshooting
```bash
mount | grep efs
nc -zv <mount-target-ip> 2049
nslookup fs-xxxxxxxx.efs.<region>.amazonaws.com
cat /var/log/amazon/efs/mount.log
journalctl -xe | grep efs
ps aux | grep stunnel
mount -a
```

---

## 11. Scenario Based Interview Questions

---

### VPC & Networking

**Q: EC2 in private subnet cannot download packages. What do you check?**

Is there a NAT Gateway in a public subnet? Does private subnet route table have `0.0.0.0/0 → NAT Gateway`? Does NAT Gateway subnet have route to IGW? Is NAT Gateway in Available state? Check EC2 Security Group outbound rules.

---

**Q: EC2 in public subnet with public IP — cannot SSH. What do you check?**

Security Group — port 22 open for your IP? NACL — port 22 allowed inbound AND ephemeral ports (1024-65535) outbound? IGW attached to VPC? Route table has `0.0.0.0/0 → IGW`? Instance in running state?

---

**Q: Need to block a specific IP from reaching any EC2 in a subnet. How?**

Use NACL. Add a deny rule with lower number than allow rules for that specific IP. Security Groups cannot deny — only NACLs support explicit deny rules.

---

### Security Group & NACL

**Q: Port 22 allowed in SG but SSH times out. NACL is default. What is wrong?**

Check Source IP in SG rule — is it correct? Does EC2 have a public IP? Does route table have IGW route? Default NACL allows all so that is not the issue.

---

**Q: Application broke after editing NACL. Most likely mistake?**

Forgot outbound rules for ephemeral ports (1024-65535). NACLs are stateless — must allow both inbound request and outbound response explicitly.

---

### ALB Scenarios

**Q: Users are hitting the ALB but getting 502 Bad Gateway. What do you check?**

Check Target Group → Targets tab — are targets showing healthy or unhealthy? If unhealthy, check the health check path is correct and web server is running on EC2. Check EC2 Security Group — does it allow inbound port 80 from ALB's Security Group? Check if the application is listening on the correct port.

---

**Q: You want `/api` traffic to go to one set of EC2s and `/web` to another. How?**

Create two Target Groups — one for API servers, one for web servers. On the ALB Listener, add path-based routing rules: IF path is `/api/*` → forward to API target group. IF path is `/web/*` → forward to web target group. This is path-based routing — a Layer 7 ALB feature.

---

**Q: Your EC2s behind ALB are directly accessible from the internet. How do you fix this?**

Update EC2 Security Group — remove inbound rules that allow port 80/443 from `0.0.0.0/0`. Only allow inbound port 80 from the ALB's Security Group. Now EC2s are only reachable through the ALB, not directly.

---

**Q: One of your EC2s behind ALB is getting more traffic than others. What could cause this?**

Cross-Zone Load Balancing may be disabled — enable it so traffic is distributed evenly across all AZs. Also check if Sticky Sessions are enabled — if so, users are pinned to a specific EC2. Check if one target group has fewer registered targets than others.

---

**Q: How do you do zero-downtime deployment behind an ALB?**

Use a rolling or blue-green approach. For rolling: deregister one EC2 from the target group, wait for deregistration delay (connections drain), deploy new version, re-register. Repeat for each EC2. For blue-green: launch a new set of EC2s (green), register them in a new target group, update the ALB listener rule to forward to the new target group, decommission old (blue) EC2s.

---

### Lost Key / Access Recovery

**Q: Critical production EC2 is running. Key is lost. Cannot stop the instance. How do you get in?**

Use EC2 Serial Console if enabled — connect directly from AWS Console. Or use SSM Session Manager if SSM agent is running and instance has the IAM role. Both work on a running instance without stopping it.

---

**Q: After editing /etc/fstab, EC2 is stuck at boot. Cannot SSH. How do you fix it?**

Connect via EC2 Serial Console → enter emergency/rescue mode → fix the fstab entry (wrong UUID or missing `_netdev`) → reboot. No need to stop or terminate the instance.

---

**Q: Rotate SSH keys across 50 EC2 instances. How?**

Use SSM Run Command with `AWS-RunShellScript` targeting all instances by tag. Script removes old public key and adds new one to `~/.ssh/authorized_keys`. No SSH or key pair needed — requires SSM agent and IAM role on all instances.

---

### Mixed Real-World Scenario

**Q: Walk through what happens when a user hits your ALB URL to reach a private EC2.**

1. User's DNS query resolves ALB DNS name to ALB's public IP
2. Request hits ALB on port 80 or 443
3. ALB checks listener rules — matches a rule, selects target group
4. ALB picks a healthy EC2 from target group (round robin by default)
5. ALB forwards request to EC2's private IP on port 80
6. EC2 Security Group allows inbound from ALB's Security Group
7. EC2 processes request, sends response back to ALB
8. ALB forwards response to user
9. EC2 never directly exposed to internet — only ALB is

---

**Q: Walk through what happens when a private EC2 behind ALB does a yum update.**

1. EC2 sends DNS query → resolved via VPC DNS (169.254.169.253)
2. Traffic hits private subnet route table → `0.0.0.0/0 → NAT Gateway`
3. NAT Gateway translates source IP to its Elastic IP
4. Traffic goes through NAT Gateway's public subnet → IGW → internet
5. Yum repo responds → comes back through IGW → NAT Gateway → EC2
6. ALB is not involved — ALB handles inbound traffic from users, not outbound from EC2
