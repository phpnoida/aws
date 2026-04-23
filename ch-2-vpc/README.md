# Chapter 2 — VPC (Virtual Private Cloud)

## What is VPC?

1. It is the **networking service of AWS**.
2. When we were not on cloud, the first thing we had to do was set up networking. On AWS, VPC is that networking setup service.
3. It is a **region-specific service** — not global.

---

## Core Concepts Before VPC

### Region

AWS has data centers spread across the world, grouped into **Regions**.

- A Region = a geographic state/city.
- Each region has a **unique code**.
- Example: Mumbai = `ap-south-1`

**Why Regions?**
- Latency (serve users from nearest location)
- Failover / Backup
- Government data restriction (data residency laws)

| Region Name | Code |
|-------------|------|
| Mumbai | `ap-south-1` |
| New York (N. Virginia) | `us-east-1` |

---

### AZs (Availability Zones)

- Each region has **at least 2 AZs** (usually 3).
- Example: Mumbai (`ap-south-1`) has **3 AZs**: `ap-south-1a`, `ap-south-1b`, `ap-south-1c`
- These are **real/physical data centers** connected to **different electrical grids**.

**Why AZs?**
- **Failover** — if one AZ goes down (power outage, flood), others keep running.
- **No downtime** — deploy your project across multiple AZs.

```
ap-south-1 (Mumbai Region)
├── ap-south-1a  [Data Center A]
├── ap-south-1b  [Data Center B]
└── ap-south-1c  [Data Center C]
```

---

### Networking Basics

**Networking** = group of 2 or more computers connected together through wire/internet.

#### IP Address

Every device connected to the internet has an **IP address**.

| Type | Size | Format |
|------|------|--------|
| IPv4 | 32-bit | `X.X.X.X` (e.g. `192.168.1.1`) |
| IPv6 | 128-bit | longer hex format |

- **Public IP** — unique globally, expensive, used to reach internet.
- **Private IP** — unique only within the VPC/network, not routable on internet.

Special IPs:
- `127.0.0.1` → Loopback (your own machine)

#### Port Number

- **Port + IP** = identifies which application is running on that machine.
- Example: `192.168.1.1:3000` → IP + Port 3000 (your Node.js app)

#### CIDR (Classless InterDomain Routing)

CIDR is a modern way to define a **range of IPs**.

**Private IP Ranges:**

| Class | Range | CIDR |
|-------|-------|------|
| A | `10.0.0.0` – `10.255.255.255` | `/8` |
| B | `172.16.0.0` – `172.31.255.255` | `/16` |
| C | `192.168.0.0` – `192.168.255.255` | `/24` |

> Use Class C (`192.168.x.x/24`) for small-medium networks — this is what we use for our VPC.

---

### SubNetwork (Subnet)

A Subnet = a **subset of your VPC network**.

| Type | Internet Access |
|------|----------------|
| **Public Subnet** | Inbound + Outbound internet |
| **Private Subnet** | Outbound only (via NAT) |

---

## VPC Setup — Step by Step

We'll build this architecture: `dsobs-vpc` in `ap-south-1`

```
Internet
    │
[Internet Gateway: dsobs-ig]
    │
[dsobs-vpc: 192.168.0.0/24]
    ├── [Public Subnet 1a: 192.168.0.0/26]   ← EC2, Bastion, NAT
    ├── [Public Subnet 1b: 192.168.0.64/26]
    ├── [Private Subnet 1a: 192.168.0.128/26] ← DB, App Servers
    └── [Private Subnet 1b: 192.168.0.192/26]
```

---

### Step 1 — Create VPC

Go to **VPC Console → Your VPCs → Create VPC**

| Field | Value |
|-------|-------|
| Name | `dsobs-vpc` |
| Region | `ap-south-1` |
| IPv4 CIDR | `192.168.0.0/24` |

> **Important:** Keep CIDR **unique per project/client**. If VPC Peering is needed later (connecting two VPCs), overlapping CIDRs will block it.

> Each project gets its own VPC. 100 clients = 100 VPCs. AWS default limit is 5 VPCs per region (can be increased).

**Before creating VPC — Your VPCs list (only default exists):**

![VPC List Before Creation](./assets/01-vpc-list.png)

**Filling in VPC creation form:**

![Create VPC Form](./assets/02-create-vpc.png)

**VPC successfully created:**

![VPC Created](./assets/03-vpc-created.png)

---

### Step 2 — Create & Attach Internet Gateway

An **Internet Gateway (IGW)** is a virtual router that connects your VPC to the internet.

Go to **VPC Console → Internet Gateways → Create Internet Gateway**

| Field | Value |
|-------|-------|
| Name | `dsobs-ig` |

After creating, **attach it to `dsobs-vpc`**: Actions → Attach to VPC.

**Create Internet Gateway form:**

![Create Internet Gateway](./assets/04-create-igw.png)

**Attaching IGW to VPC:**

![Attach IGW to VPC](./assets/05-igw-attach.png)

---

### Step 3 — Create Subnets

We need **4 subnets** (2 public + 2 private, spread across 2 AZs for HA).

#### How to calculate subnet CIDRs?

We need 4 subnets from `192.168.0.0/24` (256 IPs total):
- 4 subnets → need 2 bits → `/26` (each subnet gets 64 IPs)

```
192.168.0.0/24  (256 IPs — your VPC)
 ├── 192.168.0.0/26    → 64 IPs  [Public  1a]
 ├── 192.168.0.64/26   → 64 IPs  [Public  1b]
 ├── 192.168.0.128/26  → 64 IPs  [Private 1a]
 └── 192.168.0.192/26  → 64 IPs  [Private 1b]
```

#### Create all 4 subnets:

| Name | AZ | CIDR |
|------|----|------|
| `dsobs-public-subnet-ap-south-1a` | `ap-south-1a` | `192.168.0.0/26` |
| `dsobs-public-subnet-ap-south-1b` | `ap-south-1b` | `192.168.0.64/26` |
| `dsobs-private-subnet-ap-south-1a` | `ap-south-1a` | `192.168.0.128/26` |
| `dsobs-private-subnet-ap-south-1b` | `ap-south-1b` | `192.168.0.192/26` |

> Keep all DB servers and application backends in **private subnets**.

**Create subnet form (public, AZ 1a):**

![Create Subnet Form](./assets/06-create-subnet.png)

**Entering subnet CIDR `/26`:**

![Subnet CIDR Entry](./assets/07-subnet-cidr.png)

**All 4 subnets created:**

![Subnets List](./assets/08-subnets-list.png)

---

### Step 4 — Create Route Tables

A **Route Table** tells subnets where to send network traffic.

> **Note:** When a VPC is created, AWS auto-creates a **default route table**. We create 2 — one for public, one for private.

#### Public Route Table (`dsobs-public-route-table`)
- Route: `0.0.0.0/0` → Internet Gateway (`dsobs-ig`)
- Associate: `dsobs-public-subnet-ap-south-1a`, `dsobs-public-subnet-ap-south-1b`

#### Private Route Table (`dsobs-private-route-table`)
- Route: `0.0.0.0/0` → NAT Gateway (created in Step 5)
- Associate: `dsobs-private-subnet-ap-south-1a`, `dsobs-private-subnet-ap-south-1b`

**Create private route table:**

![Create Route Table](./assets/10-create-rt-private.png)

**Public route table — associating public subnets:**

![Public Route Table](./assets/12-rt-public.png)

**Adding IGW route to public route table:**

![Public RT Edit Routes](./assets/13-rt-public-igw.png)

**Private route table — subnet associations:**

![Private RT Subnet Associations](./assets/11-rt-private-subnets.png)

**Adding NAT route to private route table:**

![Private RT Edit Routes](./assets/14-rt-private-nat.png)

---

### Step 5 — Create NAT Gateway

A **NAT Gateway** (Network Address Translation) allows instances in **private subnets** to reach the internet for outbound traffic (e.g. installing software packages) — but blocks inbound connections from internet.

- Place NAT Gateway in a **public subnet** (it needs internet access via IGW).
- Then point private route table `0.0.0.0/0` → NAT Gateway.

**Create NAT Gateway (placed in public subnet):**

![Create NAT Gateway](./assets/09-create-nat.png)

---

### Step 6 — Access EC2 in Private Subnet

Private EC2 instances have no public IP. Two ways to access them:

#### Option A — Bastion Server (Jump Host)

1. Launch a small EC2 in the **public subnet** (Bastion host).
2. SSH into Bastion first.
3. From Bastion, SSH into private EC2.

```
Your Laptop → SSH → Bastion (public subnet) → SSH → Private EC2
```

#### Option B — AWS VPC Endpoint

Use AWS PrivateLink / VPC Endpoint to access AWS services from private subnets without going through internet.

**Architecture diagram:**

![Full VPC Architecture](./assets/15-full-architecture.png)

---

## Network ACL (NACL)

A **Network ACL** is a stateless firewall at the **subnet level**.

- Default NACL: allows all inbound and outbound traffic (Rule 100 Allow, `*` Deny).
- Rules are evaluated in **number order** (lowest first).
- Unlike Security Groups (stateful), NACL is **stateless** — you must explicitly allow both inbound and outbound.

**NACL list (dsobs-default-nacl covering all 4 subnets):**

![NACL List](./assets/16-nacl-list.png)

**Inbound rules:**

![NACL Inbound](./assets/17-nacl-inbound.png)

**Outbound rules:**

![NACL Outbound](./assets/18-nacl-outbound.png)

**Subnet associations (all 4 subnets):**

![NACL Subnets](./assets/19-nacl-subnets.png)

---

## Summary — Resources Created

| Resource | Name | Notes |
|----------|------|-------|
| VPC | `dsobs-vpc` | `192.168.0.0/24`, `ap-south-1` |
| Internet Gateway | `dsobs-ig` | Attached to dsobs-vpc |
| Public Subnet 1a | `dsobs-public-subnet-ap-south-1a` | `192.168.0.0/26` |
| Public Subnet 1b | `dsobs-public-subnet-ap-south-1b` | `192.168.0.64/26` |
| Private Subnet 1a | `dsobs-private-subnet-ap-south-1a` | `192.168.0.128/26` |
| Private Subnet 1b | `dsobs-private-subnet-ap-south-1b` | `192.168.0.192/26` |
| NAT Gateway | `dsobs-common-nat-gateway` | In public subnet |
| Public Route Table | `dsobs-public-route-table` | `0.0.0.0/0` → IGW |
| Private Route Table | `dsobs-private-route-table` | `0.0.0.0/0` → NAT |
| Network ACL | `dsobs-default-nacl` | Covers all 4 subnets |

---

## Review Notes

- **VPC ≠ global** — you create a separate VPC per region. One for each project.
- **CIDR must be unique** per VPC if you plan VPC Peering between them.
- **Public subnet** = has route to IGW. **Private subnet** = has route to NAT only.
- **IGW** = 2-way internet (in + out). **NAT** = outbound only (for private subnets).
- **NACL** = subnet-level, stateless. **Security Group** = instance-level, stateful (covered in EC2 chapter).
- Spreading subnets across **2+ AZs** gives you high availability — if one AZ goes down, other AZ subnet still serves traffic.
