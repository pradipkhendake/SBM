```markdown
# CEPH Storage Cluster Installation

This lab environment uses 3 VMs, 4 GB RAM each, and 50 GB disk per VM, to build a small educational Ceph lab that demonstrates:

- **Ceph MON (Monitor):** Maintains cluster state maps (monitor map, OSD map, MDS map, and CRUSH map) and ensures quorum across monitors.
- **Ceph MGR (Manager):** Tracks runtime metrics, orchestrates cluster services via `cephadm`, and exposes dashboards/monitoring modules.
- **Ceph OSD (Object Storage Daemons):** Stores actual object data on local disks, handles data replication/recovery, and reports disk status to MONs and MGRs.
- **Ceph Object Storage (RGW/S3):** Provides an S3-compatible and Swift-compatible object storage interface using RADOS Gateway.
- **Ceph Block Storage (RBD):** Provides thin-provisioned, snapshottable block devices mapped to VMs or Linux hosts.
- **Ceph File Storage (CephFS):** Provides a POSIX-compliant shared filesystem layered on top of Ceph storage pools.

This lab will not be production-grade, but it is sufficient to demonstrate Ceph architecture and functionality.

## Lab Architecture

The cluster consists of three storage/control nodes (`ceph1`, `ceph2`, `ceph3`) and one client machine (`client1`) used for testing block, file, or object access.

| Server | IP Address | Role |
| :--- | :--- | :--- |
| `ceph1` | `192.168.100.101` | MON, MGR, OSD |
| `ceph2` | `192.168.100.102` | OSD |
| `ceph3` | `192.168.100.103` | OSD, RGW |

### Client VM

| Server | IP |
| :--- | :--- |
| `client1` | `192.168.100.200` |

## Hardware Requirements

Each Ceph node requires a dedicated OS disk plus a secondary raw disk so Ceph can provision an OSD cleanly without interfering with the root filesystem.

For each Ceph node:

### VM Settings

- **CPU:** 2 vCPU
- **RAM:** 4 GB
- **Disk 1:** 20 GB OS
- **Disk 2:** 30 GB OSD
- **Network:** NAT or Bridged

### Operating System

Recommended:
- Ubuntu Server 24.04 LTS

Ceph packages are easier to deploy on Ubuntu.

## Step 1: Install Ubuntu on All Nodes

Install Ubuntu Server on each VM so all nodes have a clean base OS, network connectivity, and administrative access before configuring hostnames and SSH.

Install Ubuntu Server on:
- `ceph1`
- `ceph2`
- `ceph3`
- `client1`

## Step 2: Configure Hostnames

Unique hostnames allow `cephadm` and SSH commands to identify each node clearly across the cluster.

```bash
# ceph1
hostnamectl set-hostname ceph1

# ceph2
hostnamectl set-hostname ceph2

# ceph3
hostnamectl set-hostname ceph3

# client1
hostnamectl set-hostname client1
```

## Step 3: Configure `/etc/hosts`

Populating `/etc/hosts` on every machine provides reliable local hostname resolution when an internal DNS server is not configured.

Add on ALL systems:

```text
192.168.100.101 ceph1
192.168.100.102 ceph2
192.168.100.103 ceph3
192.168.100.200 client1
```

Test connectivity between nodes to confirm routing and name resolution work properly:

```bash
ping ceph1
ping ceph2
ping ceph3
```

Install `openssh-server` on all the systems so SSH daemon access is available, and configure passwordless SSH for all machines so `cephadm` can manage remote nodes without interactive prompts.

## Step 4: Install `cephadm`

`cephadm` is the deployment and management CLI tool used to bootstrap and orchestrate containerized Ceph daemons.

On `ceph1`:

```bash
apt update
apt install curl -y
```

Download `cephadm`, make it executable, and move it into `/usr/local/bin/` so it can be run from anywhere:

```bash
curl --silent --remote-name \
[https://download.ceph.com/rpm-reef/el9/noarch/cephadm](https://download.ceph.com/rpm-reef/el9/noarch/cephadm)
chmod +x cephadm
mv cephadm /usr/local/bin/
```

## Step 5: Bootstrap Ceph Cluster

Bootstrapping initializes the first Monitor (`MON`) and Manager (`MGR`) on `ceph1` and creates the cluster FSID (unique cluster ID).

On `ceph1`:

```bash
sudo apt install docker.io
cephadm bootstrap --mon-ip 192.168.110.100
```

Verify the cluster FSID and inspect initial cluster and health status:

```bash
sudo cephadm ls | grep fsid
sudo cephadm shell --fsid <cluster fsid> ceph -s
sudo cephadm shell --fsid <cluster fsid> ceph health detail
```

Expected:
`HEALTH_WARN` (expected before OSDs are added and pools are configured).

Use the following command to enter an interactive Ceph shell:

```bash
sudo cephadm shell --fsid <cluster fsid>
```

## Step 6: Add Hosts

To expand the cluster beyond `ceph1`, export Ceph's SSH public key, copy it to the additional nodes, and register those hosts with the Ceph orchestrator.

Generate SSH key:

```bash
ceph cephadm get-pub-key > ceph.pub
exit
```

Copy to nodes:

```bash
ssh-copy-id -f -i /etc/ceph/ceph.pub root@ceph2
ssh-copy-id -f -i /etc/ceph/ceph.pub root@ceph3
```

Add hosts:

```bash
cephadm shell
ceph orch host add ceph2 192.168.110.101
cephadm shell
ceph orch host add ceph3 192.168.110.102
```

Verify that all added hosts appear in the orchestrator host list:

```bash
cephadm shell -- ceph orch host ls
```

OR:

```bash
ceph orch host ls
```

## Step 7: Add OSD Storage

OSD daemons require raw, unformatted block devices (such as `/dev/sdb`) so Ceph can manage disk layout and storage allocation directly.

Verify disks on all three nodes:

```bash
lsblk
```

You will see `sdb` 30 GB.

Assume `/dev/sdb` on all nodes.

Deploy OSDs on only `ceph1` (orchestrating OSD creation across `ceph1`, `ceph2`, and `ceph3`):

```bash
cephadm shell
ceph orch daemon add osd ceph1:/dev/sdb
cephadm shell
ceph orch daemon add osd ceph2:/dev/sdb
cephadm shell
ceph orch daemon add osd ceph3:/dev/sdb
```

Check the OSD hierarchy and status:

```bash
cephadm shell
ceph osd tree
```

Expected:
3 OSDs

## Step 8: Reduce Replication for Small Lab

Default Ceph requires 3 replicas (`size = 3`), which can cause placement group issues or tight space usage in small test clusters; setting `size` to `2` adapts the test pool to lab constraints.

Create test pool:

```bash
cephadm shell
ceph osd pool create labpool
```

Set replication:

```bash
cephadm shell
ceph osd pool set labpool size 2
```

## Step 9: Verify Cluster

Run a final status check to confirm daemons are running and the cluster has reached a healthy state.

```bash
cephadm shell ceph -s
```

Expected:
- MON: 1
- MGR: 1
- OSD: 3
- HEALTH_OK

```
