# Amanda Backup Server & Client Installation and Configuration Guide

## 1. Amanda Server Setup (`amanda-srv`)

### 1.1 Network & Hostname Resolution Verification
Check the network interface IP address and inspect `/etc/hosts` to ensure proper hostname resolution between the server and client.

```bash
ip -br a
```

```text
ens34            UP             192.168.110.102/24
```

```bash
sudo cat /etc/hosts
```

```text
127.0.0.1 localhost
127.0.1.1 amanda-srv
192.168.110.102 amanda-srv
192.168.110.129 lab-pc
```

Test connectivity to the client node (`lab-pc`):

```bash
ping lab-pc
```

### 1.2 Install Amanda Server, Client, and `xinetd`
Update the package index and install the required Amanda packages along with `xinetd`.

```bash
sudo apt update
sudo apt install -y amanda-server amanda-client xinetd
```

Verify the `xinetd` service status, Amanda version, and the `backup` system user groups:

```bash
sudo systemctl status xinetd
amadmin --version
id backup
```

```text
uid=34(backup) gid=34(backup) groups=34(backup),6(disk),26(tape)
```

### 1.3 Configure `xinetd` for Amanda on Server
Edit `/etc/xinetd.d/amanda` to enable the Amanda service over TCP port `10080` using `bsdtcp` authentication:

```bash
sudo nano /etc/xinetd.d/amanda
```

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

Enable, restart, and verify that `xinetd` is actively listening on port `10080`:

```bash
sudo systemctl enable --now xinetd
sudo systemctl restart xinetd

# Confirm it is listening on 10080
sudo ss -ltnp | grep 10080
```

---

## 2. Amanda Client Setup (`lab-pc`)

### 2.1 Host Resolution & Package Installation
Ensure `amanda-srv` is mapped in `/etc/hosts` on `lab-pc`, test connectivity, and install `amanda-client` and `xinetd`.

```bash
sudo nano /etc/hosts
ping amanda-srv
sudo apt update
sudo apt install -y amanda-client xinetd
id backup
```

### 2.2 Configure `xinetd` for Amanda on Client
Create/edit `/etc/xinetd.d/amanda` on `lab-pc`:

```bash
sudo nano /etc/xinetd.d/amanda
```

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

Enable, restart, and verify that `xinetd` is listening on port `10080`:

```bash
sudo systemctl enable --now xinetd
sudo systemctl restart xinetd

# Confirm it is listening on 10080
sudo ss -ltnp | grep 10080
```

### 2.3 Configure Client Authorization (`.amandahosts`)
Authorize `amanda-srv` to connect as the `backup` user for `amdump` operations, then enforce strict permissions (`600`) and ownership (`backup:backup`):

```bash
sudo nano /var/backups/.amandahosts
```

```text
amanda-srv backup amdump
```

```bash
sudo chmod 600 /var/backups/.amandahosts
sudo chown backup:backup /var/backups/.amandahosts
sudo ls -all /var/backups/
```

---

## 3. Virtual Tape (vTape) Storage & `DailySet1` Configuration (`amanda-srv`)

### 3.1 Create Virtual Tape & State Directories
Create the directory hierarchy for virtual tapes (`slot1` through `slot8`), holding disk, and state metadata (`curinfo`, `log`, `index`), then set ownership and permissions:

```bash
sudo mkdir -p /amanda/vtapes /amanda/holding /amanda/state/curinfo \
              /amanda/state/log /amanda/state/index
sudo mkdir -p /amanda/vtapes/slot{1..8}
sudo chown -R backup:backup /amanda
sudo chmod -R 750 /amanda
```

### 3.2 Create `amanda.conf` for `DailySet1`
Create the configuration directory `/etc/amanda/DailySet1` and populate `amanda.conf` as the `backup` user:

```bash
sudo -u backup mkdir -p /etc/amanda/DailySet1

sudo -u backup tee /etc/amanda/DailySet1/amanda.conf <<'EOF'
org "DailySet1"
mailto "root"
dumpuser "backup"

dumpcycle 7 days
runspercycle 7
tapecycle 8 tapes
runtapes 1

tpchanger "chg-disk:/amanda/vtapes"
labelstr "DailySet1-[0-9][0-9]"
autolabel "DailySet1-%%" EMPTY
tapetype "VTAPE"

infofile "/amanda/state/curinfo"
logdir "/amanda/state/log"
indexdir "/amanda/state/index"

define tapetype VTAPE {
    comment "Virtual tape on disk"
    length 1 gbytes
}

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

### 3.3 Configure the Disklist (`disklist`)
Define the client target directory (`lab-pc /reports`) using the `client-tar` dumptype:

```bash
sudo nano /etc/amanda/DailySet1/disklist
```

```conf
lab-pc /reports client-tar
```

---

## 4. Prepare Sample Backup Data & Label Virtual Tapes

### 4.1 Create Sample `/reports` Directory on Client (`lab-pc`)
On `lab-pc`, create `/reports` and copy sample system files into it to serve as backup test data:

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

### 4.2 Verify Configuration Files & Label Virtual Tape Slots (`amanda-srv`)
Confirm the configuration files and vTape slot directories exist on `amanda-srv`:

```bash
sudo ls /etc/amanda/DailySet1
```

```text
amanda.conf  disklist
```

```bash
sudo ls /amanda/vtapes
```

```text
slot1  slot2  slot3  slot4  slot5  slot6  slot7  slot8
```

Label each of the 8 virtual tape slots (`DailySet1-01` through `DailySet1-08`) as the `backup` user and verify `tapelist`:

```bash
for i in 1 2 3 4 5 6 7 8; do
    sudo -u backup amlabel DailySet1 DailySet1-0$i slot $i
done

sudo cat /etc/amanda/DailySet1/tapelist
```

### 4.3 Ensure Proper Permissions on `/tmp/amanda`
Verify and enforce `backup:backup` ownership and `700` permissions on Amanda's temporary runtime directory:

```bash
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

## 5. Run & Verify Backup (`amanda-srv`)

Execute a manual backup run for `DailySet1` as the `backup` user, then check status, reports, backup index records, vTape contents, and logs:

```bash
# Run the backup job
sudo -u backup amdump DailySet1

# Check backup status and generate summary report
sudo -u backup amstatus DailySet1
sudo -u backup amreport DailySet1

# Query backed-up entries in the Amanda database
sudo -u backup amadmin DailySet1 find

# Inspect the written backup data in slot1 and state logs
sudo ls -lh /amanda/vtapes/slot1/
sudo ls /amanda/state/log/
```
