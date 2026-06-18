# Chapter 4 — EBS (Elastic Block Store)

## Storage on AWS — The Big Picture

Before EBS, understand the **3 types of storage** on the cloud.

```
                        ┌──────────────┐
                        │   Storage    │
                        └──────┬───────┘
          ┌────────────────────┼────────────────────┐
          ▼                    ▼                     ▼
   DAS (Block)           File Storage          Object Storage
   ┌────────────┐        ┌──────────┐          ┌──────────────┐
   │ Instance   │        │   NFS    │          │   S3         │
   │ Store      │        │   EFS    │          │ (newest)     │
   │ EBS        │        └──────────┘          └──────────────┘
   └────────────┘
```

| Type | What it is | Examples | Shared across many EC2? |
|------|-----------|----------|------------------------|
| **DAS — Direct Attached Storage (Block)** | A raw disk attached directly to **one** machine | Instance Store, **EBS** | ❌ No (1 machine at a time) |
| **File Storage** | A shared file system you mount | NFS, **EFS** | ✅ Yes |
| **Object Storage** | Store files as objects, access over API | **S3** | ✅ Yes |

### Why is it called "Direct Attached"?

A DAS volume can be attached to **only one EC2 instance at a time** — just like plugging a hard disk into a single computer. That is its biggest limitation: **it cannot be shared** with multiple EC2 instances.

> **Exception:** `io2` supports **Multi-Attach** (attach one volume to multiple EC2s). More on this later.

### File Storage

- A shared file system — multiple EC2 instances can **mount the same drive** and read/write together.
- Mostly used for **legacy applications** or **on-premise style** data that expects a normal file system.
- On AWS this is **EFS** (Elastic File System).

### Object Storage (the newest form)

- The **newest** way to store data — there is **nothing to mount or attach**.
- You read/write data through **API calls** (not as a disk).
- **Any number of EC2 instances** can share the same data at the same time.
- On AWS this is **S3**.

---

## Instance Store vs EBS (the two DAS options)

| | Instance Store | EBS |
|---|---------------|-----|
| **Lifetime** | **Ephemeral** — data is **lost** when the instance stops/terminates | **Persistent** — data survives stop/start |
| **Attached to** | Physically part of the host machine | A separate network drive you attach |
| **Availability** | Only comes with **specific instance families** | Any instance |

> **Instance Store** = temporary scratch space. It only exists for **as long as the instance lives**, and is only available on **specific instance families**.

---

## When is EBS Required?

| Scenario | EBS Required? | Why |
|----------|--------------|-----|
| EC2 running a **database** | ✅ Required | Data must persist |
| EC2 running **stateless APIs** | ❌ Not required | No data to keep on disk |
| EC2 **saving logs on disk** | ✅ Required | Logs must survive restarts |

> **Rule of thumb:** If the EC2 must **keep data** even after a restart → you need EBS.

---

## EBS Volume Types

EBS is divided into **SSD** (fast), **HDD**, and **Magnetic**.

```
                    EBS
        ┌────────────┼────────────┐
        ▼            ▼            ▼
      SSD          HDD        Magnetic
   (fast)       (cheap,     (old/legacy)
   ┌──────┐     throughput)
   │ gp2  │
   │ gp3  │
   │ io1  │
   │ io2  │
   └──────┘
```

| Volume Type | Family | Use Case |
|-------------|--------|----------|
| **gp3** | General Purpose SSD | Default for **most web applications** (recommended) |
| **gp2** | General Purpose SSD | Older variant — may show IOPS limits, prefer gp3 |
| **io2** | Provisioned IOPS SSD | **Mission-critical** apps, very heavy writes |
| **io1** | Provisioned IOPS SSD | Older variant of io2 |
| **st1** | Throughput Optimized HDD | Big sequential data (logs, big data) |
| **sc1** | Cold HDD | Infrequently accessed, cheapest HDD |
| **standard** | Magnetic | Legacy |

![Volume type dropdown — gp3, gp2, io1, io2, Cold HDD (sc1), Throughput Optimized HDD (st1), Magnetic](./assets/2.png)

---

## ⭐ gp3 vs io2 (the comparison that matters)

This is the decision you make 90% of the time.

| | **gp3** | **io2** |
|---|---------|---------|
| **Best for** | Most **web applications** | **Mission-critical** apps |
| **Examples** | Blogs, APIs, normal web apps, dev/test | Banking/payment DBs, large production databases, SAP, mission-critical systems with very heavy writes |
| **Durability** | 99.8% – 99.9% | **99.999%** (much higher) |
| **Cost** | Cheap | **Expensive** |
| **IOPS** | **3000 free** (baseline), pay extra to increase | You **provision** IOPS (high IOPS possible) |
| **Throughput** | **125 MiB/s free**, pay extra to increase | **AWS manages it automatically** — you only set IOPS |
| **Multi-Attach** | ❌ Cannot attach to multiple EC2 | ✅ **Can attach to multiple EC2** |

### gp3 — the everyday choice
- Comes with **3000 IOPS** and **125 MiB/s throughput** for **free** (baseline).
- If you need more, you **increase IOPS / throughput separately** and **pay extra**.
- Good enough for almost every normal web application.

### io2 — the mission-critical choice
- Has the **highest durability** and is built for **very heavy write operations** and **mission-critical applications**.
- You **only enter IOPS** — **AWS manages the throughput for you** automatically (unlike gp3 where you tune both).
- More **expensive** than gp3.

### io2 Block Express
- io2 has a high-end mode called **Block Express** that delivers **sub-millisecond latency** and extreme IOPS/throughput.
- ⚠️ **Only a few EC2 instance families support Block Express** — check the family before relying on it.

### Multi-Attach
- **gp3 cannot** be attached to multiple EC2 instances.
- **io2 has the option** to **Multi-Attach** — the same volume can be attached to several EC2 instances in the same AZ. This is the **exception** to the "DAS = one machine only" rule.

> **Quick memory:**
> - Normal web app → **gp3**
> - Mission critical / heavy writes / needs shared volume → **io2**
> - `io2` newer & better than `io1`; `gp3` newer & better than `gp2`.

---

## Creating an EBS Volume — What to Configure

![Create volume — Volume settings: type, size, IOPS, throughput, AZ, snapshot](./assets/1.png)

| # | Setting | Notes |
|---|---------|-------|
| 1 | **Volume type** | gp2 / gp3 / io1 / io2 / HDD |
| 2 | **Size** | In GiB |
| 3 | **IOPS** | Higher IOPS usually means higher throughput |
| 4 | **Throughput** | `Throughput = IOPS + EC2 bandwidth`. For io1/io2 **AWS handles this internally**; in gp3 you can set it |
| 5 | **Availability Zone** | The volume lives in **one AZ** |
| 6 | **Encryption** | Select the default **`aws/ebs` KMS key** from the dropdown |
| 7 | **Multi-Attach** | (Available on io2) |
| 8 | **Tags (must!)** | Always tag your volumes |

![Encryption + KMS key (aws/ebs) + Tags](./assets/3.png)

### Tagging convention (important!)
Use a consistent convention so automation (like backup lifecycle policies) can find your volumes:

```
Name   →  dsobs-prod-db
   or
backup →  true
```

> Tags drive the **automated snapshot lifecycle** later — without the right tag, your volume won't be backed up.

---

## How Much IOPS Should I Pick?

- **Start with 3000 or 4000** on production, then **observe**.
- Run these commands on the EC2 to watch real disk behaviour:

```bash
sudo apt update
sudo apt install sysstat

# then run (refreshes every 2 seconds):
iostat -xz 2
```

### Reading the `iostat` output

| Column | Meaning | What to watch |
|--------|---------|---------------|
| **Device** | e.g. `xvda` — this is your EBS volume | — |
| **r/s** | Reads per second | — |
| **w/s** | Writes per second | — |
| **await** | Average wait time for I/O | If **high** → disk is the bottleneck |
| **%util** | How busy the disk is | If **> ~10ms / consistently high** → disk is getting **fully utilized**, **increase IOPS** |

> If `%util` is high and `await` keeps climbing, the volume is being maxed out — **bump up the IOPS**.

---

## Modifying a Volume

You can change an EBS volume **after** it's created.

![Modify volume — change type, size, IOPS](./assets/4.png)

| Property | Can be changed? |
|----------|----------------|
| **Volume type** (e.g. gp2 → io1) | ✅ Yes |
| **Size** | ✅ Yes (can only grow, not shrink) |
| **IOPS** | ✅ Yes |
| **Availability Zone** | ❌ **No** (cannot be changed) |

> **Note:** IOPS sometimes **depends on the size** you have chosen (bigger volumes can support more IOPS).

---

## Attaching a Volume to EC2

![Attach volume — choose instance and device name](./assets/5.png)

- Specify **which EC2** to attach to.
- ⚠️ The **EBS volume and the EC2 must be in the same Availability Zone**.
- Pick a **Device name**:

```
/dev/sdf
/dev/sdg
/dev/sdh
/dev/sdi
/dev/sdk
/dev/sdj
```

> Newer Linux kernels may rename `/dev/sdf` → `/dev/xvdf` internally — that's normal.

---

## Snapshots

A **snapshot** is a point-in-time backup of an EBS volume (stored in S3 behind the scenes).

![Snapshots list — create volume from snapshot, copy snapshot, actions](./assets/11.png)

### What are snapshots used for?

| Use | Explanation |
|-----|-------------|
| **Take backups** | Point-in-time copy of your volume |
| **Change AZ** | A volume is locked to one AZ — make a snapshot, then create a new volume from it in another AZ |
| **Encrypt an unencrypted volume** | Snapshot it → create a new **encrypted** volume from the snapshot |
| **Copy across regions** | Copy a snapshot to another region, then create a volume there |

### Creating a volume from a snapshot

![Create volume from snapshot](./assets/12.png)

![Create volume from snapshot — fast snapshot restore & volume init rate](./assets/13.png)

> **Important:** A snapshot is a **point-in-time copy of the volume** — the volume itself **cannot be copied** directly across regions, but its **snapshot can**. Copy the snapshot to the new region, then create the volume there.

### Copying a snapshot to another region

![Copy snapshot — destination region, encryption](./assets/14.png)

---

## Automating Backups — Lifecycle Policy (DLM)

Instead of taking snapshots by hand, use **Data Lifecycle Manager** to automate them.

### Step 1 — Target resources & tags

![Lifecycle policy — target resources (Volume) and tags](./assets/6.png)

- Target type: **Volume**.
- **Select the tag** that identifies which volumes to back up:

```
Name   →  dsobs-prod-db
   or
backup →  true
```

> ⚠️ Otherwise it will try to back up **all volumes**.

![Lifecycle policy — backup=true tag, description, IAM role](./assets/7.png)

### Step 2 — IAM role & description
- **IAM role** is required → keep the **Default role**.
- **Description** is required.

![Lifecycle policy — IAM role, tags, policy status](./assets/8.png)

### Step 3 — Schedule details

![Schedule details — frequency, every, retention count](./assets/9.png)

| Setting | Notes |
|---------|-------|
| **Schedule / Frequency** | e.g. Daily, every 12 hours — depends on the application |
| **Retention type** | e.g. keep **Count = 3** snapshots |

### Step 4 — Advanced (Fast Snapshot Restore)

![Advanced settings — fast snapshot restore, cross-region copy, cross-account](./assets/10.png)

- **Fast Snapshot Restore** → true / false.
  - Lets you **create a volume quickly from a snapshot**.
  - Example: if you have a snapshot of **100 GB** and you want the volume **immediately** without waiting for blocks to lazy-load, enable this.

---

## Review Notes

- **DAS (block)** = attached to **one** EC2 at a time → that's why it's "direct attached". **io2 Multi-Attach** is the exception.
- **Instance Store** = ephemeral (lost on stop), only on specific families. **EBS** = persistent.
- **EBS required** when EC2 must keep data (databases, logs). **Not required** for stateless APIs.
- **gp3** = default for most web apps; 3000 IOPS + 125 MiB/s free, pay to increase.
- **io2** = mission-critical, highest durability (99.999%), expensive, you set only IOPS (AWS manages throughput), supports Multi-Attach.
- **io2 Block Express** = sub-millisecond latency, but only on a **few EC2 families**.
- **A volume lives in one AZ** — to move it, snapshot → create new volume in the new AZ.
- **Snapshots** = backup, change AZ, encrypt, copy across regions. The **volume can't be copied**, but its **snapshot can**.
- **AZ cannot be modified** after creation (type, size, IOPS can).
- Use **DLM lifecycle policies** + consistent **tags** to automate backups.
- Watch `iostat -xz 2` → high **%util** / **await** means increase IOPS.

---

# Extra Notes (Real-World)

## After Attaching — Make the Volume Usable (Linux)

Attaching a volume in the AWS console is **not enough**. A fresh EBS volume is a raw, empty disk. You still have to **format it, mount it, and make it survive reboots** before your app/DB can use it.

### Step 1 — Check if the volume already has a file system

⚠️ **Do this first.** It decides whether you format or not. Formatting a volume that already has data will **erase everything**.

```bash
lsblk                      # list all disks, see your new volume (e.g. /dev/xvdf) and its size
sudo file -s /dev/xvdf     # check the file system
```

How to read `file -s`:
- Output is just `/dev/xvdf: data` → **empty disk, no file system → safe to format.**
- Output shows `ext4` / `xfs` info → **already has a file system → DO NOT format** (you'd wipe the data). Skip to mounting.

### Step 2 — Create an ext4 file system (only if empty)

```bash
sudo mkfs -t ext4 /dev/xvdf
```

### Step 3 — Create the mount folder and give permission

We make a `/data` folder in root and give permission so the **database can write** to it.

```bash
sudo mkdir /data
sudo chown ec2-user:ec2-user /data    # let the app/DB user write
# (for a DB, you'd set the owner to the DB user, e.g. postgres or mysql)
```

### Step 4 — Mount the volume to /data

```bash
sudo mount /dev/xvdf /data
df -h                                  # confirm /data now shows the new volume
```

### Step 5 — Make it mount automatically on every reboot

A plain `mount` is **lost after reboot**. To make it permanent we add it to `/etc/fstab` using the volume's **UUID** (more reliable than the device name, which can change).

```bash
sudo blkid                             # copy the UUID of /dev/xvdf
sudo nano /etc/fstab
```

Add this line at the bottom (paste your real UUID):

```
UUID=xxxx-xxxx   /data   ext4   defaults,nofail   0   2
```

Then test the fstab entry **without rebooting** (catches mistakes that would otherwise break boot):

```bash
sudo mount -a                          # if no error, fstab is correct
```

> `nofail` = if the disk is missing, the server still boots instead of getting stuck.

---

## Expanding a Volume (after you increase its size in the console)

Increasing the size in the AWS console **only grows the disk**, not the file system on top of it. The OS still sees the old size until you **grow the file system**.

### Case 1 — A data volume (file system is directly on the disk)

```bash
lsblk                          # confirm the disk now shows the new bigger size
sudo resize2fs /dev/xvdf       # grow the ext4 file system to fill the disk
df -h                          # confirm /data is now bigger
```
> For an **xfs** file system use `sudo xfs_growfs /data` instead.

### Case 2 — The ROOT volume (this is the special one!)

The root volume is different because it has a **partition** (e.g. `/dev/xvda1`) sitting on the disk (`/dev/xvda`). So you must **grow the partition first**, then grow the file system.

```bash
lsblk                          # you'll see disk xvda is big, but partition xvda1 is still small
sudo growpart /dev/xvda 1      # grow partition 1 to fill the disk (note the SPACE before 1)
sudo resize2fs /dev/xvda1      # then grow the ext4 file system
```
> On Amazon Linux 2 the root is usually **xfs**, so the last step is `sudo xfs_growfs -d /` instead of `resize2fs`.

> **Easy way to remember:**
> - **Data volume** → just `resize2fs` (one step).
> - **Root volume** → `growpart` **then** `resize2fs`/`xfs_growfs` (two steps, because of the partition).

---

## Important Real-World Gotchas

### 1. Snapshots are incremental
The **first** snapshot copies the whole volume. Every snapshot after that only stores the **blocks that changed**. This means snapshots are cheap to take often — but deleting an "old" snapshot may **not** free much space, because newer snapshots still depend on those blocks.

### 2. Instance Store is FAST, not just "bad"
Instance store is **local NVMe** physically on the host — actually **faster** (higher IOPS, lower latency) than EBS. It's only "bad" because it's **temporary**. Real uses: caches, temp/scratch files, and clustered databases (Cassandra) that handle their own replication.

### 3. Delete-on-termination gotcha (root vs data)
- The **root volume** is set to **delete on termination by default** → it disappears when you terminate the EC2.
- **Data volumes** are **not** deleted by default → if you forget them, you keep **paying for orphaned volumes**.

### 4. You pay for what you PROVISION, not what you use
A 100 GB volume costs the same whether it's empty or full. On **gp3**, extra IOPS and extra throughput (above the free 3000 / 125 MiB/s) are **billed separately**.

### 5. Multi-Attach (io2) is not magic
Attaching one io2 volume to many EC2s needs a **cluster-aware file system** (a normal ext4/xfs will get corrupted if two machines write at once). It's **io1/io2 only**, **same AZ**, and max **16 instances**.

### 6. Elastic Volumes have a cooldown
You can resize / change type / change IOPS **live with no downtime** — but after a change you must **wait ~6 hours** before modifying the same volume again. Plan changes accordingly.

### 7. The real performance ceilings
| Volume | Free baseline | Max |
|--------|--------------|-----|
| gp3 | 3000 IOPS / 125 MiB/s | 16,000 IOPS / 1,000 MiB/s |
| io2 Block Express | (you provision) | 256,000 IOPS / 4,000 MiB/s / 64 TiB |

---

## Two Corrections to the Basics

- **Throughput is NOT "IOPS + EC2 bandwidth."** The real relationship is:
  `Throughput (MB/s) ≈ IOPS × I/O block size`, and it is then **capped by the EC2 instance's own EBS bandwidth limit**. (Small instances throttle big volumes.)
- **gp2 performance = 3 IOPS per GB.** On gp2, **size IS speed** — a small volume is automatically slow. That's the whole reason **gp3 exists**: it lets you set IOPS independently of size.
