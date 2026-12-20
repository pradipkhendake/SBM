# NFS Server & Client Setup (CentOS)

A concise, step-by-step guide to configuring an **NFS (Network File System)** Server and Client on CentOS, including testing `root_squash` vs `no_root_squash`, setting up permanent mounts via `/etc/fstab`, verification commands, and cleanup steps.

## Environment Details

| Role | IP Address | User |
| :--- | :--- | :--- |
| **NFS Server** | `192.168.76.240` | `root` |
| **NFS Client** | `192.168.76.62` | `root` |
| **Subnet** | `192.168.76.0/24` | — |

---

## Part 1: NFS Server Setup (`192.168.76.240`)

### 1. Install NFS Utilities
```bash
dnf install -y nfs-utils
```

### 2. Create Shared Directory, Test File & Permissions
```bash
mkdir -p /hpc1-data
touch /hpc1-data/data.txt
chmod 777 /hpc1-data
```

### 3. Configure `/etc/exports` (Default `root_squash`)
```bash
echo "/hpc1-data 192.168.76.0/24(rw,sync)" > /etc/exports
cat /etc/exports
```

### 4. Start NFS Service & Export Share
```bash
systemctl enable --now nfs-server
exportfs -arv
showmount -e 192.168.76.240
```

### 5. Configure Firewall
```bash
firewall-cmd --permanent --add-service={nfs,mountd,rpc-bind}
firewall-cmd --reload
firewall-cmd --list-services
```

---

## Part 2: NFS Client Setup (`192.168.76.62`)

### 1. Test Connectivity & Install NFS Utilities
```bash
ping -c 2 192.168.76.240
dnf install -y nfs-utils
```

### 2. Verify Server Exports
```bash
showmount -e 192.168.76.240
```

### 3. Create Mount Point & Mount Share
```bash
mkdir -p /nfs-data
mount -t nfs 192.168.76.240:/hpc1-data /nfs-data
df -hT /nfs-data
ls -l /nfs-data
```

---

## Part 3: Test `root_squash` vs `no_root_squash`

### 1. [On Client] Test Default `root_squash` (Owner = `nobody:nobody`)
```bash
cd /nfs-data
touch test_squash.txt
ls -l test_squash.txt
```

### 2. [On Server] Switch to `no_root_squash`
```bash
echo "/hpc1-data 192.168.76.0/24(rw,sync,no_root_squash)" > /etc/exports
exportfs -arv
```

### 3. [On Client] Test `no_root_squash` (Owner = `root:root`)
```bash
touch /nfs-data/test_nosquash.txt
ls -l /nfs-data
```

---

## Part 4: Permanent Mount (`/etc/fstab`) [On Client]

```bash
echo "192.168.76.240:/hpc1-data  /nfs-data  nfs  defaults,_netdev  0 0" >> /etc/fstab
systemctl daemon-reload
cd ~
umount /nfs-data
mount -a
df -hT /nfs-data
```

---

## Part 5: Final Proof Commands

### On Server (`192.168.76.240`)
```bash
cat /etc/exports
exportfs -v
showmount -e 192.168.76.240
systemctl status nfs-server --no-pager
firewall-cmd --list-services
ls -l /hpc1-data
```

### On Client (`192.168.76.62`)
```bash
showmount -e 192.168.76.240
df -hT /nfs-data
mount | grep /nfs-data
cat /etc/fstab
ls -l /nfs-data
```

---

## Part 6: Optional Reset (Keeps `nfs-utils` Installed)

### On Client First (`192.168.76.62`)
```bash
cd ~
umount /nfs-data 2>/dev/null
sed -i '/\/nfs-data/d' /etc/fstab
systemctl daemon-reload
rm -rf /nfs-data
```

### On Server Second (`192.168.76.240`)
```bash
exportfs -ua
> /etc/exports
systemctl disable --now nfs-server
firewall-cmd --permanent --remove-service={nfs,mountd,rpc-bind}
firewall-cmd --reload
rm -rf /hpc1-data
```
