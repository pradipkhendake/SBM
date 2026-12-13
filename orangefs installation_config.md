# OrangeFS Lab Installation and Configuration Guide

## 1. Lab Environment Design

### Virtual Machine Architecture

| Hostname | Role | CPU | RAM | Disk | IP Address |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `orangefs-srv` | Metadata + Storage Server | 2 vCPU | 4 GB | 50 GB | `192.168.110.101` |
| `orangefs-client1` | Client Node | 2 vCPU | 2 GB | 20 GB | `192.168.110.102` |
| `orangefs-client2` | Client Node (Optional) | 2 vCPU | 2 GB | 20 GB | `192.168.110.103` |

### VMware Workstation Lab Hardware Settings (Server VM)

* **Virtual Machines Created:**
  * `Minimal installation 1` (Server)
  * `Clone of Minimal installation 1` (Client 1)
  * `Clone of Minimal installation 2` (Client 2)
* **Server VM Hardware Configuration:**
  * **Memory:** `5.7 GB` (`5792 MB`) *(Note: Minimum recommended is 4 GB; host swapping may occur beyond 27.8 GB)*
  * **Processors:** `2`
  * **Hard Disk (SCSI):** `20 GB` (OS Disk)
  * **Hard Disk 2 (SCSI):** `50 GB` (OrangeFS Storage Disk)
  * **CD/DVD (SATA):** Using unknown backend
  * **Network Adapter:** `NAT`
  * **USB Controller:** Present
  * **Display:** Auto detect

---

## 2. Operating System & Network Configuration

### Install Operating System

Install **Ubuntu Server 22.04 LTS** on all virtual machines.

### Configure Static IP Addresses

Edit the Netplan configuration file on each node:

```bash
sudo nano /etc/netplan/00-installer-config.yaml
```

Add the following network configuration *(Note: The example below shows the configuration for `192.168.110.102/24`; adjust the IP address accordingly for each node based on the architecture table)*:

```yaml
network:
  ethernets:
    ens33:
      dhcp4: false
      addresses:
        - 192.168.110.102/24
      routes:
        - to: default
          via: 192.168.110.2
      nameservers:
        addresses:
          - 192.168.72.20
  version: 2
```

Apply the Netplan configuration:

```bash
sudo netplan apply
```

---

## 3. Hostname & Local DNS (`/etc/hosts`) Configuration

### Set System Hostnames

Run the appropriate command on each respective machine:

* **Server (`orangefs-srv`):**
  ```bash
  sudo hostnamectl set-hostname orangefs-srv
  ```

* **Client 1 (`orangefs-client1`):**
  ```bash
  sudo hostnamectl set-hostname orangefs-client1
  ```

* **Client 2 (`orangefs-client2`):**
  ```bash
  sudo hostnamectl set-hostname orangefs-client2
  ```

### Update `/etc/hosts` on All Systems

Open `/etc/hosts` for editing on all nodes:

```bash
sudo nano /etc/hosts
```

Add the host mappings *(Note: The text notes list `192.168.110.100 orangefs-srv`, while the terminal screenshots and design table use `192.168.110.101 orangefs-srv`)*:

```text
# Host mappings from notes
192.168.110.100 orangefs-srv
192.168.110.102 orangefs-client1
192.168.110.103 orangefs-client2
```

Example `/etc/hosts` configuration observed on `orangefs-client2`:

```text
127.0.0.1 localhost
127.0.1.1 orangefs-client2

192.168.110.101 orangefs-srv
192.168.110.102 orangefs-client1
192.168.110.103 orangefs-client2

# The following lines are desirable for IPv6 capable hosts
::1     ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
```

### Verify Connectivity

Test hostname resolution and network reachability:

```bash
ping orangefs-server
```

*(Note: Ensure the hostname pinged matches the alias defined in `/etc/hosts`, e.g., `orangefs-srv` or `orangefs-server`.)*

---

## 4. Install Required Packages

*(Note: The provided document ends at the header for "Step 3: Install Required Packages".)*
