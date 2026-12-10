# Bacula Installation & Configuration Guide

## 1. Basic Configuration for `baculasrv` & `client`

Set hostnames and verify IP addresses on both machines:

```bash
# On Bacula Server
uadmin@baculasrv:~$ sudo systemctl set-hostname baculasrv
uadmin@baculasrv:~$ ip -br a
# Baculasrv :-> 192.168.110.100

# On Bacula Client
uadmin@client:~$ sudo systemctl set-hostname client
uadmin@client:~$ ip -br a
# Client :--> 192.168.110.101
```

### Configure `/etc/hosts`

**On Bacula Server (`baculasrv`):**
```bash
uadmin@baculasrv:~$ sudo nano /etc/hosts
```
Add:
```text
127.0.1.1 baculasrv
192.168.110.100 baculasrv
192.168.110.101 client
```

**On Bacula Client (`client`):**
```bash
uadmin@client:~$ sudo nano /etc/hosts
```
Add:
```text
127.0.1.1 client
192.168.110.100 baculasrv
192.168.110.101 client
```

### Verify Connectivity & System Date
```bash
uadmin@baculasrv:~$ ping client
$ date

uadmin@client:~$ ping baculasrv
$ date
```

---

## 2. Installing PostgreSQL & Bacula on `baculasrv`

```bash
uadmin@baculasrv:~$ sudo apt update
uadmin@baculasrv:~$ sudo apt install -y postgresql bacula-server bacula-client bacula-console
```

### Interactive Package Configuration Prompts
Sequence: `-> local only -> yes -> localhost -> ok -> Enter -> password - hpcsa`

1. **Postfix Configuration (General mail configuration type):**
   * Select **`Local only`** -> `<Ok>`
2. **Postfix Configuration (System mail name):**
   * Enter **`baculasrv`** -> `<Ok>`
3. **Configuring `bacula-director-pgsql` (Database setup):**
   * *Configure database for bacula-director-pgsql with dbconfig-common?* -> Select **`<Yes>`**
4. **Configuring `bacula-director-pgsql` (Database host):**
   * *Host name of the PostgreSQL database server:* -> Select **`localhost`** -> `<Ok>`
5. **Configuring `bacula-director-pgsql` (Application password):**
   * *PostgreSQL application password for bacula-director-pgsql:* -> Enter **`hpcsa`** -> `<Ok>`
   * *Password confirmation:* -> Re-enter **`hpcsa`** -> `<Ok>`

---

## 3. Checking Default Passwords & Partitioning Disk

### Check Default Passwords
```bash
ls /etc/bacula/
sudo cat /etc/bacula/common_default_passwords
sudo cp /etc/bacula/common_default_passwords .
```

### Verify Available Disk (`30G` on `/dev/sdb`)
```bash
uadmin@baculasrv:~$ lsblk
```
```text
NAME                      MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
loop0                       7:0    0 63.9M  1 loop /snap/core20/2318
loop1                       7:1    0   74M  1 loop /snap/core22/3177
loop2                       7:2    0 116.7M 1 loop /snap/lxd/41628
loop3                       7:3    0   87M  1 loop /snap/lxd/29351
loop4                       7:4    0 38.8M  1 loop /snap/snapd/21759
sda                         8:0    0   20G  0 disk 
├─sda1                      8:1    0    1M  0 part 
├─sda2                      8:2    0  1.8G  0 part /boot
└─sda3                      8:3    0 18.2G  0 part 
  └─ubuntu--vg-ubuntu--lv 253:0    0   10G  0 lvm  /
sdb                         8:16   0   30G  0 disk 
sr0                        11:0    1 1024M  0 rom  
```

### Partition `/dev/sdb` using `fdisk`
Sequence: `n` -> `p` -> `Enter` -> `Enter` -> `Enter` -> `p` -> `w`

```bash
uadmin@baculasrv:~$ sudo fdisk /dev/sdb
```
```text
Welcome to fdisk (util-linux 2.37.2).
Changes will remain in memory only, until you decide to write them.
Be careful before using the write command.

Device does not contain a recognized partition table.
Created a new DOS disklabel with disk identifier 0x821c8a75.

Command (m for help): n
Partition type
   p   primary (0 primary, 0 extended, 4 free)
   e   extended (container for logical partitions)
Select (default p): p
Partition number (1-4, default 1): 
First sector (2048-62914559, default 2048): 
Last sector, +/-sectors or +/-size{K,M,G,T,P} (2048-62914559, default 62914559): 

Created a new partition 1 of type 'Linux' and of size 30 GiB.

Command (m for help): p
Disk /dev/sdb: 30 GiB, 32212254720 bytes, 62914560 sectors
Disk model: VMware Virtual S
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0x821c8a75

Device     Boot Start      End  Sectors Size Id Type
/dev/sdb1        2048 62914559 62912512  30G 83 Linux

Command (m for help): w
The partition table has been altered.
Calling ioctl() to re-read partition table.
Syncing disks.
```

---

## 4. Formatting, Mounting & Setting Permissions

```bash
# Format partition as ext4
sudo mkfs.ext4 /dev/sdb1

# Create backup mount directory
sudo mkdir /backup

# Mount /dev/sdb1 to /backup
sudo mount -t auto /dev/sdb1 /backup

# Verify bacula user
cat /etc/passwd | grep bacula
# bacula:x:114:119:Bacula:/var/lib/bacula:/usr/sbin/nologin

# Verify tape group
cat /etc/group | grep tape
# tape:x:26:bacula

# Set ownership and permissions on /backup
sudo chown bacula:tape /backup
sudo chmod 750 /backup
```

---

## 5. Configuring Bacula Storage Daemon (`/etc/bacula/bacula-sd.conf`)

```bash
sudo nano /etc/bacula/bacula-sd.conf
```

```conf
#
# Default Bacula Storage Daemon Configuration file
#
#  For Bacula release 9.6.7 (10 December 2020) -- ubuntu 22.04
#
# You may need to change the name of your tape drive
#   on the "Archive Device" directive in the Device
#   resource.  If you change the Name and/or the
#   "Media Type" in the Device resource, please ensure
#   that dird.conf has corresponding changes.
#

Storage {                             # definition of myself
  Name = baculasrv-sd
  SDPort = 9103                  # Director's port
  WorkingDirectory = "/var/lib/bacula"
  Pid Directory = "/run/bacula"
  Plugin Directory = "/usr/lib/bacula"
  Maximum Concurrent Jobs = 20
  SDAddress = 0.0.0.0
}

#
# List Directors who are permitted to contact Storage daemon
#
Director {
  Name = baculasrv-dir
  Password = "HolSFj9MiQZttiH1Lvk1kTt7ARpMJMG75"
}

#
# Restricted Director, used by tray-monitor to get the
#   status of the storage daemon
#
Director {
  Name = baculasrv-mon
  Password = "-x2cEzpP5amUaPnG4JpdDjyJPnYXVbFZn"
  Monitor = yes
}

#
# Devices supported by this Storage daemon
# To connect, the Director's bacula-dir.conf must have the
#  same Name and MediaType.
#

# Define a Virtual autochanger
Autochanger {
  Name = FileChgr1
  Device = FileChgr1-Dev1
  Changer Command = ""
  Changer Device = /dev/null
}

Device {
  Name = FileChgr1-Dev1
  Media Type = File1
  Archive Device = /vm-backup
  LabelMedia = yes;                   # lets Bacula label unlabeled media
  Random Access = Yes;
  AutomaticMount = yes;               # when device opened, read it
  RemovableMedia = no;
  AlwaysOpen = no;
  Maximum Concurrent Jobs = 5
}

#Device {
#  Name = FileChgr1-Dev2
#  Media Type = File1
#  Archive Device = /nonexistant/path/to/file/archive/dir
#  LabelMedia = yes;                   # lets Bacula label unlabeled media
#  Random Access = Yes;
#  AutomaticMount = yes;               # when device opened, read it
#  RemovableMedia = no;
#  AlwaysOpen = no;
#  Maximum Concurrent Jobs = 5
#}

# Define a second Virtual autochanger
Autochanger {
  Name = FileChgr2
  Device = FileChgr2-Dev1, FileChgr2-Dev2
  Changer Command = ""
  Changer Device = /dev/null
}

Device {
  Name = FileChgr2-Dev1
  Media Type = File2
  Archive Device = /nonexistant/path/to/file/archive/dir
  LabelMedia = yes;                   # lets Bacula label unlabeled media
  Random Access = Yes;
  AutomaticMount = yes;               # when device opened, read it
  RemovableMedia = no;
  AlwaysOpen = no;
}
```

---

## 6. Configuring Bacula Director (`/etc/bacula/bacula-dir.conf`)

```bash
sudo nano /etc/bacula/bacula-dir.conf
```

```conf
#
# Default Bacula Director Configuration file
#
#  The only thing that MUST be changed is to add one or more
#   file or directory names in the Include directive of the
#   FileSet resource.
#
#  For Bacula release 9.6.7 (10 December 2020) -- ubuntu 22.04
#
#  You might also want to change the default email address
#   from root to your address.  See the "mail" and "operator"
#   directives in the Messages resource.
#

Director {                            # define myself
  Name = baculasrv-dir
  DIRport = 9101                # where we listen for UA connections
  QueryFile = "/etc/bacula/scripts/query.sql"
  WorkingDirectory = "/var/lib/bacula"
  PidDirectory = "/run/bacula"
  Maximum Concurrent Jobs = 20
  Password = "sq7RbChTpqfsRhpZcQoU01gIthdZ-AdR-"         # Console password
  Messages = Daemon
  DirAddress = 0.0.0.0
}

JobDefs {
  Name = "DefaultJob"
  Type = Backup
  Level = Incremental
  Client = client1-fd
  FileSet = "Full Set"
  Schedule = "WeeklyCycle"
  Storage = File1
  Messages = Standard
  Pool = File
  SpoolAttributes = yes
  Priority = 10
  Write Bootstrap = "/var/lib/bacula/%c.bsr"
}
```
````[cite: 1, 2, 3, 4, 5, 6, 7]
