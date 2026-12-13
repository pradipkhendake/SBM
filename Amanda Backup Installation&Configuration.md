# Amanda Backup Server & Client Installation and Configuration Guide

## Host Reference

| Hostname | Role | IP Address |
|---|---|---|
| `amanda-srv` | Amanda Server | `192.168.110.102` |
| `lab-pc` | Amanda Client | `192.168.110.129` |

Each command block below is marked with **🖥️ Run on** to show which machine it belongs to.

---

## 1. Amanda Server Setup (`amanda-srv`)

### 1.1 Network & Hostname Verification

Check the server's IP address, verify `/etc/hosts` entries, and test connectivity to the client (`lab-pc`):

**🖥️ Run on: `amanda-srv` (Server)**

```bash
# Show network interfaces and IP addresses in brief format
ip -br a
```

```text
ens34            UP             192.168.110.102/24
```

**🖥️ Run on: `amanda-srv` (Server)**

```bash
# Display the hosts file
sudo cat /etc/hosts
```

```text
127.0.0.1 localhost
127.0.1.1 amanda-srv
192.168.110.102 amanda-srv
192.168.110.129 lab-pc
```

**🖥️ Run on: `amanda-srv` (Server)**

```bash
# Test connectivity to the client (press Ctrl+C to stop)
ping lab-pc
```

### 1.2 Install Amanda Server, Client & `xinetd`

**🖥️ Run on: `amanda-srv` (Server)**

```bash
# Update the package index and install the required packages
sudo apt update
sudo apt install -y amanda-server amanda-client xinetd

# Verify the service, Amanda version, and backup user
sudo systemctl status xinetd
amadmin --version
id backup
```

```text
uid=34(backup) gid=34(backup) groups=34(backup),6(disk),26(tape)
```

### 1.3 Configure `xinetd` for Amanda

Edit `/etc/xinetd.d/amanda`:

**🖥️ Run on: `amanda-srv` (Server)**

```bash
sudo nano /etc/xinetd.d/amanda
```

Add the following configuration to `/etc/xinetd.d/amanda` on `amanda-srv`:

```conf
# default: on
#
# description: Amanda services for Amanda server and client.
#
service amanda
{
        disable         = no
        flags           = IPv4
        socket_type     = stream
        protocol        = tcp
        port            = 10080
        wait            = no
        user            = backup
        group           = disk
        groups          = yes
        server          = /usr/lib/amanda/amandad
        server_args     = -auth=bsdtcp amdump amindexd amidxtaped senddiscover
}
```

Enable, restart, and verify that `xinetd` is listening on TCP port `10080`:

**🖥️ Run on: `amanda-srv` (Server)**

```bash
sudo systemctl enable --now xinetd
sudo systemctl restart xinetd
# confirm it is listening on 10080
sudo ss -ltnp | grep 10080
```

---

## 2. Amanda Client Setup (`lab-pc`)

### 2.1 Configure Hosts & Install Packages

Add host entries on `lab-pc`, test connectivity to `amanda-srv`, and install `amanda-client` and `xinetd`:

**🖥️ Run on: `lab-pc` (Client)**

```bash
# Add the host entries
sudo nano /etc/hosts

# Test connectivity to the server (press Ctrl+C to stop)
ping amanda-srv

# Install the client packages
sudo apt update
sudo apt install -y amanda-client xinetd

# Verify the backup user
id backup
```

### 2.2 Configure `xinetd` on Client

Edit `/etc/xinetd.d/amanda`:

**🖥️ Run on: `lab-pc` (Client)**

```bash
sudo nano /etc/xinetd.d/amanda
```

Add the following configuration to `/etc/xinetd.d/amanda` on `lab-pc`:

```conf
# default: on
#
# description: Amanda services for Amanda server and client.
#
service amanda
{
        disable         = no
        flags           = IPv4
        socket_type     = stream
        protocol        = tcp
        port            = 10080
        wait            = no
        user            = backup
        group           = disk
        groups          = yes
        server          = /usr/lib/amanda/amandad
        server_args     = -auth=bsdtcp amdump amindexd amidxtaped senddiscover
}
```

Enable, restart, and verify `xinetd` on port `10080`:

**🖥️ Run on: `lab-pc` (Client)**

```bash
sudo systemctl enable --now xinetd
sudo systemctl restart xinetd
# confirm it is listening on 10080
sudo ss -ltnp | grep 10080
```

### 2.3 Configure `.amandahosts` on Client

Edit `/var/backups/.amandahosts` on `lab-pc` to authorize `amanda-srv`:

**🖥️ Run on: `lab-pc` (Client)**

```bash
sudo nano /var/backups/.amandahosts
```

Add the following line:

```text
amanda-srv backup amdump
```

Set proper ownership and permissions:

**🖥️ Run on: `lab-pc` (Client)**

```bash
# Restrict access to the backup user only
sudo chmod 600 /var/backups/.amandahosts
sudo chown backup:backup /var/backups/.amandahosts
sudo ls -all /var/backups/
```

---

## 3. Configure Virtual Tapes & Backup Set (`DailySet1`)

### 3.1 Create Storage Directories on `amanda-srv`

Create the virtual tape slots, holding disk, and state directories, and assign ownership to `backup`:

**🖥️ Run on: `amanda-srv` (Server)**

```bash
sudo mkdir -p /amanda/vtapes /amanda/holding /amanda/state/curinfo \
  /amanda/state/log /amanda/state/index
# Create 8 virtual tape slots
sudo mkdir -p /amanda/vtapes/slot{1..8}
sudo chown -R backup:backup /amanda
sudo chmod -R 750 /amanda
```

### 3.2 Create `amanda.conf`

Create the `DailySet1` configuration directory and write `/etc/amanda/DailySet1/amanda.conf`:

**🖥️ Run on: `amanda-srv` (Server)**

```bash
sudo -u backup mkdir -p /etc/amanda/DailySet1
sudo -u backup tee /etc/amanda/DailySet1/amanda.conf <<'EOF'
org      "DailySet1"
mailto   "root"
dumpuser "backup"

# Backup cycle and tape rotation
dumpcycle 7 days
runspercycle 7
tapecycle 8 tapes
runtapes 1

# Virtual tape changer and labeling
tpchanger "chg-disk:/amanda/vtapes"
labelstr "DailySet1-[0-9][0-9]"
autolabel "DailySet1-%%" EMPTY

# State, log, and index locations
tapetype "VTAPE"
infofile "/amanda/state/curinfo"
logdir   "/amanda/state/log"
indexdir "/amanda/state/index"

define tapetype VTAPE {
    comment "Virtual tape on disk"
    length 1 gbytes
}

# Temporary staging area before writing to vtape
holdingdisk hd1 {
    directory "/amanda/holding"
    use 2 gbytes
    chunksize 1 gbyte
}

define dumptype client-tar {
    comment "Tar dump of a client directory over bsdtcp"
    program "GNUTAR"
    compress client fast
    index yes
    record yes
    auth "bsdtcp"
}
EOF
```

### 3.3 Configure `disklist` on `amanda-srv`

Edit `/etc/amanda/DailySet1/disklist`:

**🖥️ Run on: `amanda-srv` (Server)**

```bash
sudo nano /etc/amanda/DailySet1/disklist
```

Add the client target directory and dumptype:

```conf
# Format: hostname  directory  dumptype
lab-pc /reports client-tar
```

### 3.4 Create Sample Backup Data on `lab-pc`

Create `/reports` on `lab-pc` and populate it with sample system files:

**🖥️ Run on: `lab-pc` (Client)**

```bash
sudo mkdir /reports
sudo cp /etc/fstab /reports
sudo cp /etc/passwd /reports
sudo cp /etc/mtab /reports
sudo cp /etc/hosts /reports
sudo ls /reports
```

```text
fstab  hosts  mtab  passwd
```

### 3.5 Verify Directories & Label Virtual Tapes on `amanda-srv`

Verify configuration files and vtape slot directories:

**🖥️ Run on: `amanda-srv` (Server)**

```bash
sudo ls /etc/amanda/DailySet1
```

```text
amanda.conf  disklist
```

**🖥️ Run on: `amanda-srv` (Server)**

```bash
sudo ls /amanda/vtapes
```

```text
slot1  slot2  slot3  slot4  slot5  slot6  slot7  slot8
```

Label all 8 virtual tape slots using `amlabel`:

**🖥️ Run on: `amanda-srv` (Server)**

```bash
# Labels DailySet1-01 to DailySet1-08 are assigned to slots 1 to 8
for i in 1 2 3 4 5 6 7 8; do
  sudo -u backup amlabel DailySet1 DailySet1-0$i slot $i
done
```

Verify `tapelist` and ensure `/tmp/amanda` permissions are restricted to `backup`:

**🖥️ Run on: `amanda-srv` (Server)**

```bash
sudo cat /etc/amanda/DailySet1/tapelist
sudo chown -R backup:backup /tmp/amanda
sudo chmod -R 700 /tmp/amanda
sudo ls -all /tmp/amanda
```

```text
total 8
drwx------  2 backup backup 4096 Dec 12 20:35 .
drwxrwxrwt 15 root   root   4096 Dec 12 20:23 ..
```

---

## 4. Run & Verify Backup (`amdump`)

Run the backup job as the `backup` user and inspect the status, report, index, and vtape contents:

**🖥️ Run on: `amanda-srv` (Server)**

```bash
# Run the backup
sudo -u backup amdump DailySet1

# Check the status and report
sudo -u backup amstatus DailySet1
sudo -u backup amreport DailySet1

# List the backups recorded by Amanda
sudo -u backup amadmin DailySet1 find

# Inspect the vtape contents and logs
sudo ls -lh /amanda/vtapes/slot1/
sudo ls /amanda/state/log/
```

---

## 5. Configure Authentication for Data Recovery

### 5.1 Update `.amandahosts` on `amanda-srv`

Edit `/var/backups/.amandahosts` on `amanda-srv` to allow root recovery requests (`amindexd` and `amidxtaped`) from `localhost` and `lab-pc`:

**🖥️ Run on: `amanda-srv` (Server)**

```bash
sudo nano /var/backups/.amandahosts
```

Add the following entries:

```text
localhost backup
localhost root amindexd amidxtaped
lab-pc root amindexd amidxtaped
```

Ensure proper ownership and permissions:

**🖥️ Run on: `amanda-srv` (Server)**

```bash
sudo chown backup:backup /var/backups/.amandahosts
sudo chmod 600 /var/backups/.amandahosts
```

### 5.2 Update `.amandahosts` on `lab-pc`

Edit `/var/backups/.amandahosts` on `lab-pc` to allow index and tape daemon connections from `amanda-srv`:

**🖥️ Run on: `lab-pc` (Client)**

```bash
sudo nano /var/backups/.amandahosts
```

Update the file contents to:

```text
amanda-srv backup amdump
amanda-srv root amindexd amidxtaped
```

---

## 6. Recover Data on Client (`lab-pc`)

### 6.1 Prepare Target Recovery Directory (Optional)

Ensure the target directory exists on `lab-pc` (if deleted or restoring to a new directory):

**🖥️ Run on: `lab-pc` (Client)**

```bash
sudo mkdir -p /reports
ls -la /reports
```

### 6.2 Interactive Recovery with `amrecover`

Launch `amrecover` on `lab-pc` connecting to `amanda-srv`:

**🖥️ Run on: `lab-pc` (Client)**

```bash
# -s: index server, -t: tape server
sudo amrecover DailySet1 -s amanda-srv -t amanda-srv
```

Follow the interactive `amrecover>` session steps. All of them are typed on **`lab-pc` (Client)**:

1. Set the local target directory with **`lcd /reports`**:

   ```text
   amrecover> lcd /reports
   ```

2. Set the dump host with **`sethost lab-pc`**:

   ```text
   amrecover> sethost lab-pc
   200 Dump host set to lab-pc.
   ```

3. Set the disk/directory with **`setdisk /reports`**:

   ```text
   amrecover> setdisk /reports
   200 Disk set to /reports.
   ```

4. Add all files in the backup to the extraction list with **`add *`**:

   ```text
   amrecover> add *
   Added file /passwd
   Added file /mtab
   Added file /hosts
   Added file /fstab
   ```

5. Run **`extract`** and confirm both prompts with **`Y`**:

   ```text
   amrecover> extract

   Extracting files using tape drive chg-disk:/amanda/vtapes on host amanda-srv.
   The following tapes are needed: DailySet1-01

   Extracting files using tape drive chg-disk:/amanda/vtapes on host amanda-srv.
   Load tape DailySet1-01 now
   Continue [?/Y/n/s/d]? Y
   Restoring files into directory /reports
   All existing files in /reports can be deleted
   Continue [?/Y/n]? Y
   ./fstab
   ./hosts
   ./mtab
   ./passwd
   ```

6. Exit `amrecover` with **`quit`**:

   ```text
   amrecover> quit
   200 Good bye.
   ```

### 6.3 Verify Restored Files

Confirm that the files have been restored into `/reports` on `lab-pc`:

**🖥️ Run on: `lab-pc` (Client)**

```bash
ls -la /reports
```

```text
total 24
drwxr-xr-x  2 root root 4096 Dec 13 08:56 .
drwxr-xr-x 25 root root 4096 Dec 12 20:10 ..
-rw-r--r--  1 root root  630 Dec 12 20:10 fstab
-rw-r--r--  1 root root  271 Dec 12 20:11 hosts
-r--r--r--  1 root root 2088 Dec 12 20:11 mtab
-rw-r--r--  1 root root 1961 Dec 12 20:10 passwd
```
