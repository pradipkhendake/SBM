# Ceph Storage Cluster Installation & Configuration Lab

This guide provides a step-by-step walkthrough to deploy an educational Ceph storage cluster using `cephadm` on Ubuntu Server 24.04 LTS. While not production-grade, this setup demonstrates core Ceph architecture and its three primary storage interfaces: **Object Storage (RGW/S3)**, **Block Storage (RBD)**, and **File Storage (CephFS)**.

---

## Architecture & Prerequisites

### Lab Topology
| Hostname | IP Address | Roles |
| :--- | :--- | :--- |
| `ceph1` | `192.168.100.101` | MON, MGR, OSD, MDS |
| `ceph2` | `192.168.100.102` | OSD, MDS |
| `ceph3` | `192.168.100.103` | OSD, RGW |
| `client1` | `192.168.100.200` | Client Node (S3, RBD, CephFS) |

### Hardware & OS Specifications
* **Operating System:** Ubuntu Server 24.04 LTS (all nodes)
* **Ceph Nodes (`ceph1`–`ceph3`):**
  * **CPU:** 2 vCPU
  * **RAM:** 4 GB
  * **Disk 1 (OS):** 20 GB
  * **Disk 2 (OSD):** 30 GB (unformatted raw block device `/dev/sdb`)
  * **Network:** NAT or Bridged

---

## Phase 1: Base System Preparation

### Step 1: Install OS & Configure Hostnames
Install Ubuntu Server 24.04 LTS on all four VMs, then set the respective hostnames:

```bash
# On ceph1
sudo hostnamectl set-hostname ceph1

# On ceph2
sudo hostnamectl set-hostname ceph2

# On ceph3
sudo hostnamectl set-hostname ceph3

# On client1
sudo hostnamectl set-hostname client1
```

### Step 2: Configure `/etc/hosts` & SSH
Append the cluster host entries to `/etc/hosts` on **all four systems**:

```bash
cat <<EOF ## ### && (`cephadm`) (expect **`ceph1`**, +x -- --- --mon-ip --remote-name --silent -a -c -s -y /etc/hosts /usr/local/bin/ 192.168.100.101 192.168.100.102 192.168.100.103 192.168.100.200 2 2: 3: 4: 5: Add Bootstrap Ceph Cluster Docker EOF FSID Hosts IP Install OSDs On Phase Provisioning SSH Step Verify `HEALTH_WARN` ``` ```bash `ceph1` `ceph1`'s `ceph2` `ceph3`: `cephadm` `curl` `openssh-server` access across added): additional address: all and apt are as binary: bootstrap ceph ceph1 ceph2 ceph3 cephadm chmod client1 cluster configured connectivity container copy curl detail docker.io download ensure extract from fsid get-pub-key grep health [https://download.ceph.com/rpm-reef/el9/noarch/cephadm](https://download.ceph.com/rpm-reef/el9/noarch/cephadm) initial initialize install installed is it key ls mv nodes nodes: openssh-server passwordless ping public root runtime shell status sudo tee the to until update using with |> ceph.pub
ssh-copy-id -f -i ceph.pub root@ceph2
ssh-copy-id -f -i ceph.pub root@ceph3
```

Register `ceph2` and `ceph3` with the Ceph orchestrator:

```bash
sudo cephadm shell -- ceph orch host add ceph2 192.168.100.102
sudo cephadm shell -- ceph orch host add ceph3 192.168.100.103

# Verify host list
sudo cephadm shell -- ceph orch host ls
```

### Step 6: Add OSD Storage Devices
Verify the secondary 30 GB disk (`/dev/sdb`) is visible on `ceph1`, `ceph2`, and `ceph3` using `lsblk`, then deploy the OSDs from **`ceph1`**:

```bash
sudo cephadm shell -- ceph orch daemon add osd ceph1:/dev/sdb
sudo cephadm shell -- ceph orch daemon add osd ceph2:/dev/sdb
sudo cephadm shell -- ceph orch daemon add osd ceph3:/dev/sdb

# Verify all 3 OSDs are up and in
sudo cephadm shell -- ceph osd tree
```

### Step 7: Adjust Replication & Verify Health
Create a test pool and adjust its replica size for this small lab environment, then confirm the cluster reaches `HEALTH_OK`:

```bash
sudo cephadm shell -- ceph osd pool create labpool
sudo cephadm shell -- ceph osd pool set labpool size 2

# Check cluster summary
sudo cephadm shell -- ceph -s
```

---

## Phase 3: Object Storage (RGW / S3)

### Step 8: Deploy RADOS Gateway (RGW)
On **`ceph1`**, deploy the RGW daemon onto `ceph3`:

```bash
sudo cephadm shell -- ceph orch apply rgw default --placement="1 ceph3"

# Verify RGW service is running on ceph3
sudo cephadm shell -- ceph orch ps
```

### Step 9: Create an S3 User
On **`ceph1`**, generate S3 credentials for a test user and save the `access_key` and `secret_key` from the JSON output:

```bash
sudo cephadm shell -- radosgw-admin user create \
  --uid=testuser \
  --display-name="Test User"
```

### Step 10: Configure S3 Client & Test Bucket Operations
On **`client1`**, install the AWS CLI and configure it using the generated keys:

```bash
sudo apt update
sudo apt install -y awscli

aws configure
# Enter your Access Key, Secret Key, Default region (leave blank), and output format (json)
```

Create a bucket, upload a test object, and list bucket contents targeting `ceph3` (`192.168.100.103`):

```bash
AWS_S3_ADDRESSING_STYLE="path" aws --endpoint-url [http://192.168.100.103](http://192.168.100.103) s3api create-bucket --bucket cephbucket

echo "hello" > file.txt
aws --endpoint-url [http://192.168.100.103](http://192.168.100.103) s3 cp file.txt s3://cephbucket
aws --endpoint-url [http://192.168.100.103](http://192.168.100.103) s3 ls s3://cephbucket
```

---

## Phase 4: Block Storage (RBD)

### Step 11: Create RBD Pool & Block Image
On **`ceph1`**, initialize a pool for RADOS Block Devices and create a 1 GB block image (`vm_disk`):

```bash
sudo cephadm shell -- ceph osd pool create rbdpool
sudo cephadm shell -- rbd pool init rbdpool

sudo cephadm shell -- rbd create vm_disk --size 1024 --pool rbdpool

# Verify image creation
sudo cephadm shell -- rbd ls rbdpool
```

### Step 12: Map, Format & Mount RBD on Client
From **`ceph1`**, copy the Ceph configuration and admin keyring to **`client1`**:

```bash
sudo scp /etc/ceph/ceph.conf /etc/ceph/ceph.client.admin.keyring root@client1:/etc/ceph/
```

On **`client1`**, install `ceph-common`, map the block device, format it with `ext4`, and mount it:

```bash
sudo apt update
sudo apt install -y ceph-common

sudo rbd map rbdpool/vm_disk
lsblk  # Should display /dev/rbd0

sudo mkfs.ext4 /dev/rbd0
sudo mkdir -p /ceph-data
sudo mount -t auto /dev/rbd0 /ceph-data

# Test write access
sudo touch /ceph-data/testfile
```

---

## Phase 5: File Storage (CephFS)

### Step 13: Create CephFS Pools, Filesystem & MDS
On **`ceph1`**, create the data and metadata pools, initialize `cephfs`, and deploy Metadata Servers (MDS) across `ceph1` and `ceph2`:

```bash
sudo cephadm shell -- ceph osd pool create cephfs_data
sudo cephadm shell -- ceph osd pool create cephfs_metadata
sudo cephadm shell -- ceph fs new cephfs cephfs_metadata cephfs_data

sudo cephadm shell -- ceph orch apply mds cephfs --placement="2 ceph1 ceph2"

# Verify filesystem status
sudo cephadm shell -- ceph fs status
```

### Step 14: Create CephFS Client User
On **`ceph1`**, create a dedicated client user (`client.cephfs`) and note the generated secret key:

```bash
sudo cephadm shell -- ceph auth get-or-create client.cephfs \
  mon 'allow r' \
  mds 'allow rw' \
  osd 'allow rw pool=cephfs_data'
```

### Step 15: Mount CephFS on Client
On **`client1`**, create a mount directory and mount the CephFS share using the monitor IP and secret key generated in Step 14:

```bash
sudo mkdir -p /cephfs-data

sudo mount -t ceph 192.168.100.101:6789:/ /cephfs-data \
  -o name=cephfs,secret=<YOUR_CEPHFS_SECRET_KEY>

# Verify mount and test file creation
df -h
sudo touch /cephfs-data/labtest.txt
```

---

## Phase 6: Ceph Dashboard Access

### Step 16: Retrieve Initial Credentials & Login
On **`ceph1`**, retrieve the auto-generated dashboard password from the bootstrap log:

```bash
sudo grep -i "password" /var/log/ceph/cephadm.log
```

1. Open a browser and navigate to `https://192.168.100.101:8443/` (accept the self-signed certificate warning).
2. Log in with username `admin` and the password retrieved from the log.
3. Update the password when prompted (e.g., `hpcsa123`) and log in again.

---

## Demonstration Scenarios & Quick Reference

### Demonstration Scenarios
* **Object Storage (S3):**
  ```bash
  aws --endpoint-url [http://192.168.100.103](http://192.168.100.103) s3 cp backup.tar s3://cephbucket
  aws --endpoint-url [http://192.168.100.103](http://192.168.100.103) s3 ls s3://cephbucket
  ```
* **Block Storage (RBD):**
  ```bash
  sudo dd if=/dev/zero of=/ceph-data/test.img bs=1M count=100
  ```
* **File Storage (CephFS):**
  ```bash
  echo "CEPH LAB" | sudo tee /cephfs-data/shared.txt
  # Mount /cephfs-data on a second client to verify concurrent file read/write access
  ```

### Useful Monitoring Commands
Run these inside `sudo cephadm shell` on `ceph1`:
```bash
ceph -s               # Overall cluster status
ceph health detail    # Detailed health diagnostics
ceph osd tree         # OSD hierarchy and status
ceph osd pool ls      # List all storage pools
ceph fs status        # CephFS and MDS status
ceph orch ps          # List all orchestrator-managed daemons
```
`````[cite: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12]
