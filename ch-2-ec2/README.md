# Chapter 3 — EC2 (Elastic Compute Cloud)

## What is EC2?

EC2 = **Elastic Compute Cloud** — AWS's service for renting virtual machines (VMs) on the cloud.

- You are essentially **spinning up a VM on the cloud**.
- Instead of buying a physical server, you **rent a server** from AWS and pay only for what you use.

---

## How Virtualization Works (Nitro)

```
┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│   EC2 (VM)  │  │   EC2 (VM)  │  │   EC2 (VM)  │
└──────┬──────┘  └──────┬──────┘  └──────┬──────┘
       │                │                │
       └────────────────┴────────────────┘
                        │
               ┌────────▼────────┐
               │   Hypervisor    │
               └────────┬────────┘
                        │
               ┌────────▼────────┐
               │    Hardware     │
               └─────────────────┘
```

- Multiple VMs (EC2 instances) run on top of a **Hypervisor** which runs on physical hardware.
- **Nitro** is AWS's next-generation hypervisor — very powerful, near bare-metal performance, with dedicated hardware for networking and storage. Most modern instance types run on Nitro.

---

## Launching an EC2 Instance — What to Configure

### 1. Name & Tags
- Give your server a **name** (e.g., `my-web-server`).

![Launch an Instance — Name and AMI section](./assets/01-launch-instance.png)

---

### 2. AMI — Amazon Machine Image (Golden Image)

An AMI is a **template** (snapshot/golden image) that contains:
- Operating System
- Pre-installed software / application server

You **select your OS through an AMI**. Options include:
- Amazon Linux, Ubuntu, Windows, Red Hat, SUSE Linux, Debian

> Think of AMI as a **pre-configured disk snapshot** that your new instance boots from. You can also create custom AMIs from existing instances.

![AMI Browser — Quick Start and full catalog](./assets/02-ami-browser.png)

---

### 3. Instance Type — CPU & RAM

The instance type determines **how much compute power** your VM has.

| Category | Use Case | Examples |
|----------|----------|---------|
| **General Purpose** | Balanced CPU/RAM for most workloads | `t2.micro`, `t3.medium`, `m5.large` |
| **Compute Optimized** | High CPU for batch jobs, gaming servers | `c5.large`, `c6g.xlarge` |
| **Memory Optimized** | High RAM for databases, caching (Redis) | `r5.xlarge`, `x1e.32xlarge` |
| **Storage Optimized** | High disk I/O for data warehouses | `i3.large`, `d3.xlarge` |

#### Which Instance Type Should You Pick?

| Your Application | Load / Users | Recommended Type |
|-----------------|--------------|-----------------|
| Blog, portfolio, small API | < 1K users/day | `t3.micro` / `t3.small` (General Purpose) |
| Startup web app / Node.js / Django | 1K–50K users/day | `t3.medium` / `m5.large` (General Purpose) |
| Large-scale web app, microservices | 50K–500K users/day | `m5.xlarge` / `m5.2xlarge` (General Purpose) |
| Video encoding, ML inference, batch jobs | CPU-heavy, fewer users | `c5.large` / `c5.xlarge` (Compute Optimized) |
| In-memory DB (Redis), real-time analytics | High RAM, moderate users | `r5.large` / `r5.xlarge` (Memory Optimized) |
| Large relational DB (MySQL, Postgres) | DB server | `r5.xlarge` / `r5.2xlarge` (Memory Optimized) |
| Log storage, data warehouse, Elasticsearch | High disk I/O | `i3.large` / `i3.xlarge` (Storage Optimized) |

> **Rule of thumb:**
> - Start with **General Purpose** (`t3` for low traffic, `m5` for steady production load).
> - Move to **Compute Optimized** if your CPU is consistently > 80%.
> - Move to **Memory Optimized** if your RAM is the bottleneck (DB, caching).
> - `t3` instances are **burstable** — they accumulate CPU credits during idle time and spend them during spikes. Good for unpredictable workloads, bad for sustained high CPU.

![Instance Type — t2.micro selected with pricing details](./assets/03-instance-type.png)

---

### 4. Key Pair (Login)

- A **key pair** is used to **SSH into your EC2 instance**.
- AWS stores the public key, you download the **private key (`.pem` file)**.
- Keep the `.pem` file safe — you cannot re-download it.

**Steps after downloading the `.pem` file:**

```bash
# Step 1 — restrict permissions on the key file (required, or SSH will refuse to use it)
chmod 400 my-key.pem

# Step 2 — connect to your EC2 instance
ssh -i "my-key.pem" ec2-user@<public-ip>
```

> **Why `chmod 400`?** SSH is strict about key file permissions. If your `.pem` file is readable by others (`644` or `777`), SSH will throw:
> `WARNING: UNPROTECTED PRIVATE KEY FILE!` and refuse to connect.
> `chmod 400` = owner can **read only**, nobody else has any access — which SSH requires.

---

### 5. Network Settings

| Setting | What it means |
|---------|--------------|
| **VPC ID** | Which VPC to place the instance in |
| **Subnet** | Which subnet (public or private) |
| **Auto-assign Public IP** | Enable or disable a public IP |
| **Security Group** | The firewall rules for this instance |

> Place web/bastion servers in **public subnet**, app/DB servers in **private subnet**.

![Network Settings — VPC, subnet, public IP, security group](./assets/04-network-settings.png)

![Subnet Dropdown — all 4 dsobs subnets visible (public + private)](./assets/05-subnet-dropdown.png)

---

### 6. Storage (EBS Volume)

- Default: **8 GiB** root volume, `gp3`, 3000 IOPS.
- Free tier: up to **30 GiB** of EBS General Purpose (SSD) or Magnetic storage.
- You can add more volumes (data disks) as needed.

![Configure Storage — 8 GiB gp3 root volume](./assets/06-storage.png)

---

### 7. Advanced Details

| Option | Purpose |
|--------|---------|
| **IAM Instance Profile** | Assign an **IAM Role** to EC2 so it can call AWS services (S3, DynamoDB, etc.) without storing credentials |
| **User Data** | A **shell script** that runs automatically on first boot — used to install software, configure the instance |

![Advanced Details — IAM instance profile, hostname, shutdown behavior](./assets/07-advanced-details.png)

**Example User Data script:**
```bash
#!/bin/bash
yum update -y
yum install -y httpd
systemctl start httpd
```

![User Data — shell script text area on first boot](./assets/10-user-data.png)

---

## Security Group (SG)

A Security Group is a **virtual firewall** that controls inbound and outbound traffic for your EC2 instance.

### Key Defaults

| Direction | Default |
|-----------|---------|
| **Inbound** | All denied by default |
| **Outbound** | All allowed by default |

> AWS's **default SG** (auto-created with each VPC): No inbound rules, all outbound allowed.

---

### Creating a Security Group

| Field | Example |
|-------|---------|
| **Name** | `my-web-server-sg` |
| **Description** | `Allows SSH access to developers` |
| **VPC** | Select your VPC |

![Create Security Group — name, description, VPC, inbound empty by default](./assets/12-create-sg.png)

![Security Group — outbound all traffic allowed to 0.0.0.0/0 by default](./assets/13-sg-outbound.png)

---

### Inbound Rules

| Type | Protocol | Port | Common Source |
|------|----------|------|--------------|
| SSH | TCP | 22 | My IP |
| HTTP | TCP | 80 | Anywhere IPv4 |
| HTTPS | TCP | 443 | Anywhere IPv4 |
| ICMP | ICMP | — | Anywhere IPv4 |
| Custom TCP | TCP | 3000, 3001, 2007 | Anywhere / ALB SG |

---

### Source Options for Inbound Rules

| Source | When to use |
|--------|------------|
| **Anywhere (0.0.0.0/0)** | Public-facing services |
| **My IP** | SSH access only from your machine |
| **ALB Security Group** | EC2 only accepts traffic from Load Balancer |
| **CloudFront Prefix List** | EC2 only accepts traffic from CloudFront |
| **Custom SG** | EC2 accepts traffic only from specific other EC2s |

**Custom SG example — DB tier security:**

```
[App EC2s] ──(App SG)──▶ [DB EC2] ──(DB SG allows App SG)──▶ ✅ Accepted
[Random Internet]        [DB EC2] ──(DB SG blocks unknown)──▶ ❌ Rejected
```

The DB's security group only allows inbound if the request is **coming from the Application SG**. This means only EC2s with the App SG attached can connect to the DB — anything else is blocked.

---

### Security Groups Are Stateful

**Stateful** means SG **remembers connections**.

- When your EC2 **sends** a request outbound, the response is **automatically allowed back in** — even if there's no inbound rule for it.
- You don't need to add a separate inbound rule for the response traffic.

```
EC2 ──outbound──▶ external server
EC2 ◀──response── external server  ✅ (allowed automatically — stateful)
```

> This is different from NACLs (covered in VPC chapter) which are **stateless** — you must allow both directions manually.

> **Request timeout error** = the SG is blocking the traffic (connection hangs, not refused immediately).

---

## Elastic IP

By default, an EC2's **public IP changes** every time you stop and start it.

An **Elastic IP** is a **static public IP** that you can:
1. Allocate for a specific region.
2. Attach to any EC2 instance.
3. Re-attach to a different instance if needed (e.g., failover).

> **Important:** Elastic IPs are **chargeable** — you pay when the IP is allocated but **not attached** to a running instance. Attach it or release it.

![Allocate Elastic IP — region-specific, from Amazon's IPv4 pool](./assets/11-elastic-ip.png)

---

## Tenancy

Controls **which physical hardware** your EC2 runs on.

```
┌──────────────┐      ┌──────────────────┐      ┌──────────────────┐
│    Shared    │      │ Dedicated Instance│      │  Dedicated Host  │
│              │      │                  │      │                  │
│ EC2  EC2     │      │  EC2    EC2      │      │  EC2    EC2      │
│ (yours)(others)│    │  (yours only)    │      │  (yours only)    │
│  Hypervisor  │      │  Hypervisor      │      │  Physical Server │
│  Physical    │      │  Physical        │      │  (you manage)    │
│  (shared)    │      │  (AWS manages)   │      │                  │
└──────────────┘      └──────────────────┘      └──────────────────┘
```

| Tenancy | Description | Who Manages Hardware |
|---------|-------------|---------------------|
| **Shared** (default) | Multiple customers share the same physical server via hypervisor | AWS |
| **Dedicated Instance** | Only your EC2s on that physical server, but AWS manages it | AWS |
| **Dedicated Host** | You get the entire physical server with direct hardware access | You |

> **Dedicated Host** is needed for **BYOL (Bring Your Own License)** software (e.g., Windows Server, Oracle) that is licensed per physical core/socket.

![Tenancy Dropdown — Shared, Dedicated, Dedicated Host options](./assets/09-tenancy.png)

---

## Placement Groups

Controls **where EC2 instances are physically placed** relative to each other.

Go to EC2 → Placement Groups → Create.

| Strategy | Description | Best For |
|----------|-------------|----------|
| **Cluster** | All instances in the **same rack** — very low latency, high network throughput | HPC, big data, tightly coupled workloads |
| **Spread** | Each instance on a **different rack** — maximum fault isolation | Critical instances, databases (max 7 per AZ) |
| **Partition** | Instances divided into **partitions** (groups of racks) — max **7 partitions per AZ** | Hadoop, Cassandra, Kafka |

---

## Detailed CloudWatch Monitoring

- By default, EC2 sends metrics to CloudWatch every **5 minutes**.
- Enable **Detailed Monitoring** to get metrics every **1 minute**.
- Useful for auto-scaling reactions and tighter alerting.
- There is an **additional cost** for detailed monitoring.

![Advanced Details — CloudWatch monitoring, Placement Group, Purchasing option](./assets/08-advanced-details-2.png)

---

## EC2 Pricing Models

### On Demand
- Pay **per second/hour**, no commitment.
- Most flexible, most expensive.
- Use for: unpredictable workloads, short-term experiments.

---

### Spot Instances
- Bid for **unused AWS capacity** — up to **96% cheaper** than On Demand.
- AWS can **terminate your instance** with a 2-minute warning when capacity is needed.
- Use for: fault-tolerant batch jobs, data processing, CI/CD.

---

### Reserved Instances (1 to 3 years)

Commit to a specific instance for 1 or 3 years in exchange for a large discount.

| Type | Flexibility | Example |
|------|-------------|---------|
| **Standard** | Can switch **within same family only** | `t2.small` → `t2.large` ✅ `t2.small` → `t3.large` ❌ |
| **Convertible** | Can change **instance family** | `t2.small` → `t3.small` ✅ |

![Reserved Instances — Term options (1–12 months or 12–36 months)](./assets/16-reserved-term.png)

![Reserved Instances — Offering class (Standard vs Convertible)](./assets/15-reserved-offering-class.png)

![Reserved Instances — Payment options (No upfront, Partial, All upfront)](./assets/14-reserved-payment.png)

---

### Savings Plans (1 to 3 years)

More flexible than Reserved Instances — you commit to a **spend amount ($/hr)**, not a specific instance.

| Plan | Applies To | Instance Family |
|------|-----------|----------------|
| **Compute Savings Plan** (best flexibility) | EC2, Lambda, Fargate | Can change freely |
| **Instance Savings Plan** | EC2 only | Cannot change family |

```
Compute Savings Plan  →  EC2, Lambda, Fargate  →  instance family can change ✅
Instance Savings Plan →  EC2 only              →  instance family cannot change ❌
```

> Use the **AWS Pricing Calculator** to estimate cost across different pricing models before committing.

---

## Summary — EC2 Launch Checklist

| Step | What you configure |
|------|--------------------|
| 1 | Name & tags |
| 2 | AMI (OS / Golden Image) |
| 3 | Instance type (CPU & RAM) |
| 4 | Key pair (SSH login) |
| 5 | VPC, Subnet, Public IP |
| 6 | Security Group (firewall) |
| 7 | Storage (EBS size) |
| 8 | IAM Instance Profile (role) |
| 9 | User Data (bootstrap script) |
| 10 | Tenancy, Placement Group, CloudWatch (optional) |

---

## Review Notes

- **AMI** = golden image. You can create your own AMI from a running instance (great for auto-scaling — pre-baked with your app).
- **Security Groups are stateful** — you only need to allow one direction; responses flow back automatically.
- **SG timeout vs connection refused**: timeout = SG blocked it (no response). Connection refused = SG allowed it but nothing is listening on that port.
- **Elastic IP** = static IP. Release it when not in use — you pay for idle allocated IPs.
- **Dedicated Host** = needed for per-socket/per-core software licenses (BYOL).
- **Spot is cheapest**, but your instance can be reclaimed by AWS — never use for stateful production workloads.
- **Compute Savings Plan** is the most flexible savings option — covers EC2, Lambda, and Fargate with freedom to change instance families.
- **CloudFront Prefix List as SG source** = your EC2 only accepts traffic that came through CloudFront — a great security pattern for public-facing apps.
