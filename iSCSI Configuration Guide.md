# iSCSI Target and Initiator Configuration Guide

## 1. Check Network and Block Devices on Target Server (`msg-mds`)

### Verify IP Address Configuration

```bash
# Check the network interface and IP address on the target server
ip -br a
```

```text
lo               UNKNOWN        127.0.0.1/8 ::1/128
ens33            UP             192.168.110.130/24 fe80::20c:29ff:fe01:af4/64
```

### Verify Available Disks

```bash
# List block devices before/after attaching the secondary storage disk (/dev/sdb)
lsblk
```

```text
NAME        MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda           8:0    0   50G  0 disk
├─sda1        8:1    0    1G  0 part /boot
└─sda2        8:2    0   49G  0 part
  ├─cs-root 253:0    0 45.1G  0 lvm  /
  └─cs-swap 253:1    0  3.9G  0 lvm  [SWAP]
sr0          11:0    1 14.9G  0 rom  /run/media/hpcsa/CentOS-Stream-9-BaseOS-x86_64
```

> **Note:** Ensure the additional block device `/dev/sdb` (30.0 GiB) is attached to the target VM before proceeding with `targetcli` configuration.

---

## 2. Install `targetcli` on Target Server (`msg-mds`)

```bash
# Install the iSCSI target administration utility
sudo yum install targetcli -y
```

```text
Last metadata expiration check: 0:23:13 ago on Sunday 13 December 2026 07:19:22 PM.
Dependencies resolved.
```

---

## 3. Configure iSCSI Target, Backstore, and LUN (`msg-mds`)

### Launch `targetcli` Interactive Shell

```bash
sudo targetcli
```

```text
targetcli shell version 2.1.57
Copyright 2011-2013 by Datera, Inc and others.
For help on commands, type 'help'.
/>
```

### Create Block Backstore, IQN Target, and LUN

```bash
# 1. Create a block storage object using /dev/sdb
/backstores/block create disk_sdb /dev/sdb

# 2. Create the iSCSI target IQN (automatically creates TPG 1 and default portal 0.0.0.0:3260)
/iscsi create iqn.2026-12.lab.hpcsa:storage.target1

# 3. Map the block backstore as a LUN under TPG 1
/iscsi/iqn.2026-12.lab.hpcsa:storage.target1/tpg1/luns create /backstores/block/disk_sdb

# 4. Verify the target hierarchy
ls
```

```text
/> /backstores/block create disk_sdb /dev/sdb
Created block storage object disk_sdb using /dev/sdb.
/> /iscsi create iqn.2026-12.lab.hpcsa:storage.target1
Created target iqn.2026-12.lab.hpcsa:storage.target1.
Created TPG 1.
Global pref auto_add_default_portal=true
Created default portal listening on all IPs (0.0.0.0), port 3260.
/> /iscsi/iqn.2026-12.lab.hpcsa:storage.target1/tpg1/luns create /backstores/block/disk_sdb
Created LUN 0.
/> ls
o- / ..................................................................... [...]
  o- backstores .......................................................... [...]
  | o- block .............................................. [Storage Objects: 1]
  | | o- disk_sdb ................... [/dev/sdb (30.0GiB) write-thru activated]
  | |   o- alua ............................................... [ALUA Groups: 1]
  | |     o- default_tg_pt_gp ................... [ALUA state: Active/optimized]
  | o- fileio ............................................. [Storage Objects: 0]
  | o- pscsi .............................................. [Storage Objects: 0]
  | o- ramdisk ............................................ [Storage Objects: 0]
  o- iscsi ........................................................ [Targets: 1]
  | o- iqn.2026-12.lab.hpcsa:storage.target1 ......................... [TPGs: 1]
  |   o- tpg1 ......................................... [no-gen-acls, no-auth]
  |     o- acls ...................................................... [ACLs: 0]
  |     o- luns ...................................................... [LUNs: 1]
  |     | o- lun0 ................. [block/disk_sdb (/dev/sdb) (default_tg_pt_gp)]
  |     o- portals ................................................ [Portals: 1]
  |       o- 0.0.0.0:3260 ................................................. [OK]
  o- loopback ..................................................... [Targets: 0]
```

---

## 4. Install Initiator Utilities and Discover Target on Client (`oss1`)

### Install `iscsi-initiator-utils`

```bash
# Install the iSCSI initiator package on the client node (oss1)
sudo yum install iscsi-initiator-utils -y
```

### Discover the iSCSI Target

```bash
# Perform SendTargets discovery against the target server IP
sudo iscsiadm -m discovery -t st -p 192.168.110.130
```

```text
192.168.110.130:3260,1 iqn.2026-12.lab.hpcsa:storage.target1
```

> **Note:** Check the client's initiator IQN in `/etc/iscsi/initiatorname.iscsi` (e.g., `iqn.1994-05.com.redhat:f03bad4be0bb`) so it can be added to the target ACL.

---

## 5. Configure Node ACL and Save Configuration on Target (`msg-mds`)

```bash
# Add the client initiator IQN to the target ACLs inside targetcli
/iscsi/iqn.2026-12.lab.hpcsa:storage.target1/tpg1/acls create iqn.1994-05.com.redhat:f03bad4be0bb

# Save the targetcli configuration to disk
saveconfig
```

```text
/> /iscsi/iqn.2026-12.lab.hpcsa:storage.target1/tpg1/acls create iqn.1994-05.com.redhat:f03bad4be0bb
Created Node ACL for iqn.1994-05.com.redhat:f03bad4be0bb
Created mapped LUN 0.
/> saveconfig
Last 10 configs saved in /etc/target/backup/.
Configuration saved to /etc/target/saveconfig.json
```

---

## 6. Log In to the iSCSI Target on Client (`oss1`)

```bash
# Log in to the discovered iSCSI target node
sudo iscsiadm -m node -T iqn.2026-12.lab.hpcsa:storage.target1 -p 192.168.110.130 --login
```

```text
Login to [iface: default, target: iqn.2026-12.lab.hpcsa:storage.target1, portal: 192.168.110.130,3260] successful.
```

---

## 7. Next Steps on Client (`oss1`)

1. **Verify Block Device:** Run `lsblk` to confirm the new iSCSI disk (e.g., `/dev/sdb`, 30G) appears on `oss1`.
2. **Partition the Disk:** Use `fdisk` or `parted` (e.g., `sudo fdisk /dev/sdb`) to create a partition on the iSCSI block device.
3. **Format the Partition:** Create a filesystem on the new partition (e.g., `sudo mkfs.xfs /dev/sdb1` or `sudo mkfs.ext4 /dev/sdb1`).
4. **Verify Layout:** Run `lsblk` (and mount the partition) to verify the partition and filesystem layout.
