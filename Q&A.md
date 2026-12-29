# Linux Admin Interview - Complete Q&A (80 Questions)

> **Role:** RedHat Linux Administrator | **Experience:** 6-9 Years | **Client:** Banking (UK/EMEA)
> **Must-Have:** RHEL, Satellite, Ansible, AWX, Scripting/CI-CD

---

## Table of Contents

| # | Section | Questions |
|---|---------|-----------|
| 1 | [Core Linux System Internals](#1-core-linux-system-internals) | Q1 – Q7 |
| 2 | [Memory Management](#2-memory-management) | Q8 – Q11 |
| 3 | [Kernel Tuning (sysctl)](#3-kernel-tuning-sysctl) | Q12 – Q14 |
| 4 | [Filesystem & Storage](#4-filesystem--storage) | Q15 – Q20 |
| 5 | [Troubleshooting Scenarios](#5-troubleshooting-scenarios) | Q21 – Q26 |
| 6 | [Security & Permissions](#6-security--permissions) | Q27 – Q30 |
| 7 | [Red Hat Satellite](#7-red-hat-satellite) | Q31 – Q38 |
| 8 | [Ansible](#8-ansible) | Q39 – Q45 |
| 9 | [AWX](#9-awx) | Q46 – Q49 |
| 10 | [Scripting](#10-scripting) | Q50 – Q53 |
| 11 | [CI/CD Pipelines](#11-cicd-pipelines) | Q54 – Q55 |
| 12 | [Monitoring & Performance](#12-monitoring--performance) | Q56 – Q57 |
| 13 | [Networking](#13-networking) | Q58 – Q59 |
| 14 | [VMware / Virtualization](#14-vmware--virtualization) | Q60 |
| 15 | [AWS Cloud](#15-aws-cloud) | Q61 |
| 16 | [Resume Deep Dive](#16-resume-deep-dive) | Q62 – Q65 |
| 17 | [Behavioral Questions](#17-behavioral-questions) | Q66 – Q68 |
| 18 | [Quick Fire / Tricky](#18-quick-fire--tricky) | Q69 – Q80 |

---

## 1. Core Linux System Internals

### Q1. Explain the complete Linux boot process.

**Power On → BIOS/UEFI → POST → MBR/GPT → GRUB2 → Kernel → initramfs → systemd (PID 1) → default.target → Login**

| Step | Component | What Happens |
|------|-----------|-------------|
| 1 | **BIOS/UEFI** | Initializes hardware, runs POST, checks boot device order |
| 2 | **MBR/GPT** | MBR (512 bytes: 446 bootloader + 64 partition table + 2 magic number) or GPT (UEFI, uses EFI System Partition `/boot/efi`) |
| 3 | **GRUB2** | Reads `/boot/grub2/grub.cfg`, shows kernel menu, loads kernel + initramfs into RAM |
| 4 | **Kernel** | Decompresses, initializes CPU/memory/drivers, mounts initramfs as temporary root |
| 5 | **initramfs** | Temporary root in RAM, loads storage drivers (LVM, multipath) to mount real root |
| 6 | **systemd (PID 1)** | First userspace process, reads default target |
| 7 | **default.target** | Usually `multi-user.target` (servers), starts services in parallel |
| 8 | **Login** | Prompt via `getty` service |

**Key files:**
- `/etc/default/grub` – edit this (never edit grub.cfg directly)
- `/boot/grub2/grub.cfg` – generated config
- `/boot/vmlinuz-*` – kernel image
- `/boot/initramfs-*` – initial ramdisk

> **UEFI note:** No MBR. GRUB stored as EFI app in `/boot/efi/EFI/redhat/grubx64.efi`

---

### Q2. How do you troubleshoot a server stuck at boot / not booting?

Depends on **where** it's stuck:

**Stuck at GRUB:**
```bash
# Boot from rescue ISO → mount root → chroot
grub2-install /dev/sda
grub2-mkconfig -o /boot/grub2/grub.cfg
```

**Stuck after GRUB (kernel panic / initramfs):**
```bash
# Interrupt GRUB → press 'e' → append rd.break → boot
mount -o remount,rw /sysroot
chroot /sysroot
dracut -f /boot/initramfs-$(uname -r).img $(uname -r)
```

**Stuck at emergency.target:**
- Usually bad `/etc/fstab` entry (wrong UUID, dead NFS mount)
- Fix: comment out bad line or add `nofail` option
- `systemctl daemon-reload && mount -a`

**"Give root password for maintenance":**
- Filesystem check failed → `fsck -y /dev/sdX`
- Check `dmesg` for disk/storage errors

> **Key insight:** 80% of enterprise boot failures = bad `/etc/fstab` entries (NFS mount without `nofail` or `_netdev`)

---

### Q3. How do you reset a forgotten root password?

```bash
# 1. Reboot, interrupt GRUB (press 'e')
# 2. Find line starting with 'linux' or 'linux16'
# 3. Append rd.break at end
# 4. Press Ctrl+X to boot
# 5. At initramfs shell:

mount -o remount,rw /sysroot
chroot /sysroot
passwd root
touch /.autorelabel          # CRITICAL for SELinux!
exit
exit
# Server reboots, SELinux relabels, login with new password
```

> **Why `touch /.autorelabel`?** Changing `/etc/shadow` outside SELinux context gives it wrong security label. Without relabeling, SELinux denies access → locked out again. This is the **#1 mistake** candidates make.

---

### Q4. What is initramfs? When would you rebuild it?

**initramfs** = initial RAM filesystem loaded into RAM during boot. Contains drivers/scripts needed to mount the real root filesystem.

**Why it exists:** Kernel doesn't have all storage drivers built-in. If root is on LVM, multipath, or iSCSI, kernel needs initramfs drivers.

**Rebuild scenarios:**
- After adding new storage drivers (multipath, iSCSI)
- After changing root filesystem type
- After corruption (`dracut` errors in boot log)
- After kernel update (usually automatic)

```bash
dracut -f /boot/initramfs-$(uname -r).img $(uname -r)
lsinitrd /boot/initramfs-$(uname -r).img | grep multipath   # verify module
```

---

### Q5. Explain systemd in depth – units, targets, key commands.

systemd = init system and service manager in RHEL 7+. Replaces SysVinit.

**Unit types:**

| Type | Purpose | Example |
|------|---------|---------|
| `.service` | Daemon/service | `sshd.service` |
| `.target` | Group of units | `multi-user.target` |
| `.mount` | Filesystem mount | `home.mount` |
| `.socket` | Socket activation | `sshd.socket` |
| `.timer` | Scheduled tasks | `backup.timer` |

**Targets vs Runlevels:**

| Runlevel | systemd Target |
|----------|---------------|
| 0 | `poweroff.target` |
| 1 | `rescue.target` |
| 3 | `multi-user.target` |
| 5 | `graphical.target` |
| 6 | `reboot.target` |

**Key commands:**
```bash
systemctl status/start/stop/restart/enable/disable sshd
systemctl list-units --failed
systemctl list-dependencies multi-user.target
systemctl get-default / set-default multi-user.target
systemctl isolate rescue.target            # switch to rescue immediately
systemctl daemon-reload                    # reload unit files after changes
journalctl -u sshd --since "1 hour ago"
journalctl -xe                             # recent errors
```

**Custom service file** (`/etc/systemd/system/myapp.service`):
```ini
[Unit]
Description=My Application
After=network.target
[Service]
Type=simple
ExecStart=/opt/myapp/bin/start.sh
Restart=on-failure
RestartSec=10
User=appuser
LimitNOFILE=65535
[Install]
WantedBy=multi-user.target
```

---

### Q6. Explain /proc filesystem. What critical info can you get?

`/proc` = virtual/pseudo filesystem, window into running kernel. Generated in real-time by kernel, doesn't exist on disk.

```
/proc/cpuinfo           # CPU details, cores, model
/proc/meminfo           # detailed memory breakdown
/proc/loadavg           # load averages (1, 5, 15 min)
/proc/uptime            # system uptime in seconds
/proc/version           # kernel version
/proc/mounts            # currently mounted filesystems
/proc/partitions        # disk partitions
/proc/net/bonding/bond0 # bonding interface status
/proc/sys/              # tunable kernel parameters (sysctl)

Per-process:
/proc/<pid>/status      # process state, memory, threads
/proc/<pid>/cmdline     # command that started process
/proc/<pid>/fd/         # open file descriptors
/proc/<pid>/limits      # resource limits (ulimit)
/proc/<pid>/oom_score   # OOM kill priority
```

---

### Q7. Explain process states. What does D state mean? Zombies?

| State | Symbol | Meaning |
|-------|--------|---------|
| Running | **R** | Executing or in run queue |
| Sleeping (interruptible) | **S** | Waiting, can be signaled |
| Sleeping (uninterruptible) | **D** | Waiting for I/O, **CANNOT be killed** (even kill -9) |
| Zombie | **Z** | Finished, parent hasn't collected exit status |
| Stopped | **T** | Paused by SIGSTOP or debugger |

**D state:** Process stuck waiting for I/O (disk, NFS, SAN). Fix the underlying I/O problem.

**Zombie handling:**
```bash
ps aux | awk '$8=="Z"'                   # find zombies
ps -o ppid= -p <zombie_pid>             # find parent
kill <parent_pid>                        # kill parent to reap
```

Zombies don't use CPU/memory – just PID table entry. Symptom of buggy parent.

---

## 2. Memory Management

### Q8. Explain Linux memory management. Buffer vs Cache.

```bash
free -h
              total   used   free   shared  buff/cache   available
Mem:           16G    4.2G   512M    256M     11.3G       11.0G
```

| Term | Meaning |
|------|---------|
| **Buffers** | Kernel buffer cache for block device I/O metadata (inodes, directory entries) |
| **Cache** | Page cache for file content |
| **Available** | Free + reclaimable cache = **the number that matters** |

> **Server shows 95% memory used but no process consuming much?** It's buffer/cache – completely normal. Check `available` column.

**When to worry:** `available` is very low, swap growing, OOM kills in `/var/log/messages`

```bash
sync
echo 3 > /proc/sys/vm/drop_caches    # clear all cache (emergency only)
```

---

### Q9. What is OOM Killer? How to control it?

When system runs out of RAM + swap, kernel's OOM Killer selects and kills a process.

```bash
cat /proc/<pid>/oom_score              # check score (0-1000, higher = more likely killed)
echo -1000 > /proc/<pid>/oom_score_adj # protect (never kill)
echo 1000 > /proc/<pid>/oom_score_adj  # sacrifice (kill first)

# Detect OOM kills
dmesg | grep -i "oom\|killed"
grep -i "oom" /var/log/messages
journalctl -k | grep -i oom
```

> **Banking context:** Protect database and middleware processes. Let monitoring agents be killed first.

---

### Q10. What is swap? How to tune swappiness?

Swap = disk overflow when RAM is full. **Slow.**

```bash
swapon -s                    # show swap devices
free -h                      # swap usage
vmstat 1 5                   # si/so = swap in/out (should be 0)
```

| Swappiness | Behavior |
|------------|----------|
| `0` | Swap only to avoid OOM |
| `10` | Minimal (good for DB/app servers) |
| `60` | Default |
| `100` | Aggressive |

```bash
sysctl vm.swappiness=10                                      # runtime
echo "vm.swappiness=10" >> /etc/sysctl.d/99-custom.conf      # persistent
sysctl -p /etc/sysctl.d/99-custom.conf
```

**Adding swap:**
```bash
dd if=/dev/zero of=/swapfile bs=1G count=4
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile
echo "/swapfile swap swap defaults 0 0" >> /etc/fstab
```

---

### Q11. What are hugepages? When to configure?

Normal page = 4KB. Hugepages = **2MB** or **1GB**. Reduces TLB misses for memory-intensive apps.

**Use cases:** Oracle DB, SAP HANA, Java large heaps, KVM VMs.

```bash
grep Huge /proc/meminfo                                # check current
sysctl vm.nr_hugepages=1024                            # 1024 x 2MB = 2GB
echo "vm.nr_hugepages=1024" >> /etc/sysctl.conf        # persistent

# Transparent Huge Pages (THP) – disable for Oracle/MongoDB
echo never > /sys/kernel/mm/transparent_hugepage/enabled
echo never > /sys/kernel/mm/transparent_hugepage/defrag
```

> **Persistent THP disable:** Add `transparent_hugepage=never` to `GRUB_CMDLINE_LINUX` in `/etc/default/grub` → `grub2-mkconfig`

---

## 3. Kernel Tuning (sysctl)

### Q12. Key kernel parameters you've tuned in production.

**Network:**
```bash
net.ipv4.ip_forward = 1                      # enable routing
net.ipv4.tcp_max_syn_backlog = 4096           # SYN queue (SYN flood prevention)
net.core.somaxconn = 1024                     # max pending connections
net.ipv4.tcp_keepalive_time = 300             # detect dead connections faster
net.ipv4.tcp_fin_timeout = 15                 # faster TIME_WAIT cleanup
net.ipv4.ip_local_port_range = 1024 65535     # more ephemeral ports
```

**Memory:**
```bash
vm.swappiness = 10                            # minimal swapping
vm.dirty_ratio = 20                           # % RAM dirty pages before forced sync
vm.dirty_background_ratio = 10                # % before background sync
vm.min_free_kbytes = 65536                    # reserve 64MB for kernel
```

**File System:**
```bash
fs.file-max = 655350                          # max open files system-wide
fs.aio-max-nr = 1048576                       # async I/O (Oracle requirement)
```

**Shared Memory (DB servers):**
```bash
kernel.shmmax = 68719476736
kernel.shmall = 4294967296
```

**Security:**
```bash
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.all.rp_filter = 1              # anti-spoofing
kernel.randomize_va_space = 2                # full ASLR
```

**Apply:**
```bash
sysctl -w vm.swappiness=10                    # runtime only
echo "vm.swappiness=10" >> /etc/sysctl.d/99-tuning.conf
sysctl --system                               # load from ALL sysctl.d dirs
```

---

### Q13. Difference between `sysctl -p` and `sysctl --system`?

| Command | Behavior |
|---------|----------|
| `sysctl -p` | Loads ONLY `/etc/sysctl.conf` |
| `sysctl -p /path/file.conf` | Loads specific file |
| `sysctl --system` | Loads from ALL directories in order: `/run/sysctl.d/` → `/etc/sysctl.d/` → `/usr/lib/sysctl.d/` → `/etc/sysctl.conf` |

> **Best practice:** Use `sysctl --system`

---

### Q14. "Too many open files" error. How to fix?

**System-wide:**
```bash
sysctl fs.file-max                   # check
sysctl -w fs.file-max=655350         # increase
cat /proc/sys/fs/file-nr             # allocated / unused / max
```

**Per-user/process:**
```bash
ulimit -n          # soft limit
ulimit -Hn         # hard limit

# /etc/security/limits.conf or /etc/security/limits.d/
appuser   soft   nofile   65535
appuser   hard   nofile   65535

# For systemd services – in unit file:
[Service]
LimitNOFILE=65535

# Verify running process:
cat /proc/<pid>/limits | grep "Max open files"
```

---

## 4. Filesystem & Storage

### Q15. Explain LVM and how to extend a filesystem online.

**LVM layers:** Physical Disk → PV → VG → LV → Filesystem

```bash
# Check free space
vgs                                            # VG free space
pvs                                            # PV sizes

# If VG has no free space, add new disk
pvcreate /dev/sdc1
vgextend vg_data /dev/sdc1

# Extend LV
lvextend -L +10G /dev/vg_data/lv_app          # add 10GB
lvextend -l +100%FREE /dev/vg_data/lv_app      # use all free

# Resize filesystem
xfs_growfs /app                                # XFS (uses mount point)
resize2fs /dev/vg_data/lv_app                  # ext4 (uses device path)

# One-liner (extend + resize):
lvextend -r -L +10G /dev/vg_data/lv_app        # -r auto-resizes FS

# Verify
df -hT /app
```

> **Key:** XFS can ONLY grow, NEVER shrink. ext4 can grow AND shrink (shrink requires unmount).

---

### Q16. What is multipath I/O? Configure and troubleshoot.

Multiple physical paths between server and SAN for **redundancy + performance**.

```bash
yum install device-mapper-multipath -y
mpathconf --enable --with_multipathd y
# Config: /etc/multipath.conf

multipath -ll                   # show maps and path status
multipath -F                    # flush unused maps
multipath -r                    # reload/reconfigure

# Troubleshooting failed paths:
multipath -ll | grep faulty
echo "1" > /sys/block/sdb/device/delete           # remove dead path
echo "- - -" > /sys/class/scsi_host/host0/scan     # rescan
multipath -r                                        # reconfigure
```

---

### Q17. Filesystem 100% but `du` shows space available. Why?

| Cause | Check | Fix |
|-------|-------|-----|
| **Deleted files held open** | `lsof +L1` | Restart the process |
| **Reserved blocks (ext4)** | `tune2fs -l /dev/sdX` | `tune2fs -m 1 /dev/sdX` (reduce from 5% to 1%) |
| **Inode exhaustion** | `df -i` | Find and remove millions of tiny files |

---

### Q18. Hard links vs Soft links.

| Feature | Hard Link | Soft (Symbolic) Link |
|---------|-----------|---------------------|
| Inode | Same as original | Different, points to filename |
| Cross filesystem | No | Yes |
| Link to directory | No | Yes |
| Original deleted | Still works | Broken (dangling) |

```bash
ln file1 hardlink1           # hard link
ln -s file1 softlink1        # soft link
```

---

### Q19. NFS vs CIFS. NFS troubleshooting.

| Feature | NFS | CIFS/SMB |
|---------|-----|----------|
| Protocol | Unix-native | Windows-native |
| Port | 2049 | 445 |
| Best for | Linux-to-Linux | Mixed environments |

```bash
# NFS mount
mount -t nfs server:/export/data /mnt/data
# fstab: server:/share /mnt nfs defaults,_netdev,nofail 0 0

# CIFS mount
mount -t cifs //winserver/share /mnt -o username=user,password=pass,domain=BANK

# NFS troubleshooting
showmount -e server              # check exports
rpcinfo -p server                # check NFS services
umount -f /mnt/nfs               # force unmount
umount -l /mnt/nfs               # lazy unmount
```

> **Critical fstab options:** `_netdev` (wait for network), `nofail` (don't fail boot), `soft` (return error instead of hanging)

---

### Q20. ext4 vs XFS.

| Feature | ext4 | XFS |
|---------|------|-----|
| Default in | RHEL 6 | **RHEL 7+** |
| Max file size | 16 TB | 8 EB |
| Shrink | Yes | **No** |
| Extend cmd | `resize2fs /dev/device` | `xfs_growfs /mountpoint` |
| Repair cmd | `fsck.ext4 -y /dev/sdX` | `xfs_repair /dev/sdX` |

---

## 5. Troubleshooting Scenarios

### Q21. [JD Q2] Server not reachable. Troubleshooting steps.

```
1. Console access (vCenter/iLO/iDRAC) → powered on? stuck at boot?

2. On server (from console):
   ip addr show          → IP configured?
   ip route show         → gateway set?
   ping <gateway>        → gateway reachable?
   systemctl status NetworkManager

3. Firewall:
   firewall-cmd --list-all
   iptables -L -n

4. SSH:
   systemctl status sshd
   ss -tlnp | grep 22

5. From another server:
   ping <target_ip>
   traceroute <target_ip>
   nmap -p 22 <target_ip>

6. Kernel/hardware:
   dmesg | tail -50
   mount | grep "ro,"     → read-only filesystem?

7. Last resort: force reboot (with change management approval)
```

---

### Q22. [JD Q3] Server is in read-only mode. How to fix?

**Identify cause:**
```bash
dmesg | grep -i "error\|readonly\|read-only"
mount | grep "ro,"
```

**For non-root filesystem:**
```bash
umount /data
fsck -y /dev/vg/lv_data
mount /data
```

**For root filesystem (/):**
```bash
# Temporary: mount -o remount,rw /
# Proper fix: reboot into single user mode
# Add 'single' to GRUB kernel line
fsck -y /dev/sda2
mount -o remount,rw /
reboot
```

**If caused by storage/SAN:**
```bash
multipath -ll                          # check paths
echo "- - -" > /sys/class/scsi_host/host0/scan   # rescan
multipath -r
```

---

### Q23. Production server 100% CPU. Diagnosis.

```bash
top -bn1 | head -20                    # snapshot
ps aux --sort=-%cpu | head -10         # top consumers
uptime                                 # load vs cores (nproc)

vmstat 1 5
# us = user (app), sy = system (kernel), wa = I/O wait, id = idle

strace -cp <pid>                       # trace syscalls
renice 19 -p <pid>                     # lower priority (temporary relief)
```

> **Common causes:** Runaway app, log rotation, backup job, bad DB query, fork bomb

---

### Q24. High I/O wait. Investigation steps.

```bash
vmstat 1 5                    # wa > 20% = I/O bottleneck
iostat -x 1 5                # %util > 90% = saturated, high await = slow
iotop -oP                    # real-time I/O by process
pidstat -d 1 5               # per-process I/O

lsof -p <pid>                # what files?
smartctl -a /dev/sda         # disk health
multipath -ll                # SAN path status

ionice -c3 -p <pid>          # set I/O to idle class (temporary relief)
```

---

### Q25. User can't SSH into server.

```bash
ssh -v user@server            # verbose – shows where it fails

1. ping server; nc -zv server 22          # reachable?
2. systemctl status sshd                  # running?
3. ss -tlnp | grep sshd                  # listening?
4. firewall-cmd --list-all | grep ssh     # firewall?
5. grep AllowUsers /etc/ssh/sshd_config   # restrictions?
6. passwd -S <user>                       # locked?
7. chage -l <user>                        # expired?
8. grep <user> /etc/passwd                # shell = /sbin/nologin?
9. getenforce; ausearch -m avc -ts recent # SELinux?
10. tail -50 /var/log/secure              # auth logs
```

---

### Q26. NFS mount hanging.

```bash
mount | grep nfs                         # check mounts (if df hangs, NFS is the cause)
ping nfs-server                          # reachable?
showmount -e nfs-server                  # check exports
rpcinfo -p nfs-server                    # NFS services?

umount -f /mnt/nfs                       # force unmount
umount -l /mnt/nfs                       # lazy unmount

# Remount with safe options:
mount -o soft,timeo=30,retrans=3,_netdev nfs-server:/share /mnt
```

---

## 6. Security & Permissions

### Q27. SELinux – modes, contexts, booleans, troubleshooting.

**Modes:** Enforcing (blocks+logs) | Permissive (logs only) | Disabled

```bash
getenforce                          # check
setenforce 0/1                      # runtime toggle
# Persistent: /etc/selinux/config → SELINUX=enforcing

# Contexts
ls -Z /var/www/html/                # file contexts
ps -eZ | grep httpd                 # process contexts

# Booleans
getsebool -a | grep httpd
setsebool -P httpd_can_network_connect on

# Troubleshooting
ausearch -m avc -ts recent
sealert -a /var/log/audit/audit.log
restorecon -Rv /var/www/html/       # fix file context
semanage port -a -t ssh_port_t -p tcp 2222   # fix port context
```

> **NEVER say "I disable SELinux" in interview.** Always troubleshoot and fix.

---

### Q28. Permissions, SUID, SGID, Sticky Bit, ACLs.

| Bit | Numeric | On File | On Directory |
|-----|---------|---------|-------------|
| **SUID** | 4000 | Runs with owner's permissions | No effect |
| **SGID** | 2000 | Runs with group's permissions | New files inherit group |
| **Sticky** | 1000 | No effect | Only owner can delete their files |

```bash
chmod 4755 file              # SUID
chmod 2755 dir               # SGID
chmod 1777 /tmp              # Sticky
find / -perm -4000 -type f   # find all SUID files (security audit)

# ACLs
getfacl /data/shared
setfacl -m u:john:rwx /data/shared
setfacl -m g:devteam:rx /data/shared
setfacl -m d:g:devteam:rx /data/shared    # default for new files
```

---

### Q29. Linux server hardening checklist.

```
 1. Patch:           yum update -y
 2. Disable services: systemctl disable bluetooth cups avahi-daemon
 3. SSH hardening:   PermitRootLogin no, PasswordAuthentication no, MaxAuthTries 3
 4. Firewall:        firewall-cmd --set-default-zone=drop
 5. SELinux:         setenforce 1 (ALWAYS enforcing)
 6. Password policy: /etc/security/pwquality.conf (minlen=12)
 7. Account lockout: faillock.conf (RHEL 8+)
 8. Disable USB:     blacklist usb-storage
 9. Audit logging:   auditctl -w /etc/passwd -p wa
10. Remove packages: yum remove telnet rsh rlogin
11. Kernel hardening: sysctl (accept_redirects=0, ASLR=2)
12. Banner:          /etc/issue "Authorized access only"
```

---

### Q30. Passwordless SSH across 500 servers.

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -N ""

# Distribute with Ansible:
- authorized_key:
    user: admin
    key: "{{ lookup('file', '/home/admin/.ssh/id_ed25519.pub') }}"
```

> **Banking security:** ed25519 keys, chmod 700/600, restrict with `from="10.0.0.*"`, rotate periodically.

---

## 7. Red Hat Satellite

### Q31. What is Satellite? Architecture and components.

Enterprise lifecycle management tool for RHEL at scale.

| Component | Role |
|-----------|------|
| **Foreman** | Provisioning, host management, web UI |
| **Katello** | Content management (repos, CVs, lifecycle) |
| **Pulp** | Repository storage and sync engine |
| **Candlepin** | Subscription/entitlement management |
| **PostgreSQL** | Database backend |

```
Red Hat CDN → Satellite Server (central) → Capsule Servers (remote) → Clients
```

**Key storage:** `/var/lib/pulp` (repo content), `/var/lib/pgsql` (database)
**Ports:** 443, 5647, 8000, 8140, 9090

---

### Q32. [JD Q5] How repos/package sync with Satellite?

```
Step 1:  Upload subscription manifest (from access.redhat.com)
Step 2:  Enable products and repositories
Step 3:  Sync repos from CDN (manual or sync plan)
Step 4:  Create Content View → add repos
Step 5:  Apply filters (include/exclude packages)
Step 6:  Publish Content View (creates version 1.0)
Step 7:  Promote: Library → Dev → QA → Production
Step 8:  Register clients with activation key
Step 9:  Verify on client
```

**Hammer commands:**
```bash
hammer subscription upload --org "BankOrg" --file manifest.zip
hammer repository-set enable --org "BankOrg" --product "RHEL Server" --name "RHEL 8 BaseOS"
hammer repository synchronize --org "BankOrg" --product "RHEL Server"
hammer content-view create --name "CV-RHEL8" --org "BankOrg"
hammer content-view add-repository --name "CV-RHEL8" --repository "RHEL 8 BaseOS"
hammer content-view publish --name "CV-RHEL8"
hammer content-view version promote --content-view "CV-RHEL8" --from "Library" --to "Dev"
```

**Client verification:**
```bash
subscription-manager register --org="BankOrg" --activationkey="prod-key"
subscription-manager repos --list-enabled
yum repolist
yum check-update
```

---

### Q33. Content Views, Filters, Composite CVs.

**Content View** = filtered, versioned snapshot of repos.

**Lifecycle:** `Library → Dev → QA → Production`

**Filters:**
- **Include** = whitelist (only these packages)
- **Exclude** = blacklist (everything except these)

```bash
# Exclude bad kernel from production:
hammer content-view filter create --content-view "CV-RHEL8" \
  --name "Exclude-Bad-Kernel" --type rpm --inclusion false
hammer content-view filter rule create --content-view-filter "Exclude-Bad-Kernel" \
  --name "kernel" --version "4.18.0-500.el8"
```

**Composite CV:** Combines multiple CVs (e.g., CV-OS + CV-App → Composite-CV)

> **Rollback:** If CV v3.0 broke production, promote v2.0 back. CVs are versioned for this reason.

---

### Q34. Satellite vs Capsule.

| Aspect | Satellite | Capsule |
|--------|-----------|---------|
| Role | Central management | Content proxy at remote sites |
| CDN sync | Yes | Syncs from Satellite |
| CV management | Yes | No (reads from Satellite) |
| If Satellite down? | N/A | **Still serves cached content** |

**When to use Capsule:** Remote DCs, slow WAN, DMZ, load distribution.

---

### Q35. Client registration and troubleshooting.

```bash
# Registration:
rpm -ivh http://satellite.bank.com/pub/katello-ca-consumer-latest.noarch.rpm
subscription-manager register --org="BankOrg" --activationkey="prod-rhel8-key"

# Troubleshooting:
1. ping satellite.bank.com
2. curl -k https://satellite.bank.com:443
3. rpm -qa | grep katello-ca-consumer
4. subscription-manager clean
5. subscription-manager register --force
6. cat /etc/rhsm/rhsm.conf
7. cat /var/log/rhsm/rhsm.log

# On Satellite:
8. hammer host list --search "name=server01"
9. hammer activation-key info --name "key"
10. tail /var/log/foreman/production.log
```

---

### Q36. Satellite backup, restore, maintenance.

```bash
satellite-maintain backup offline /backup/sat-$(date +%F)    # full (stops services)
satellite-maintain backup online /backup/sat-$(date +%F)     # no downtime
satellite-maintain restore /backup/sat-2024-01-15            # restore
satellite-maintain health check                              # health check
satellite-maintain service status                            # all services
foreman-rake katello:delete_orphaned_content                 # cleanup
```

> **Banking:** Full backup before Satellite upgrade. Daily online, weekly offline. Test restore quarterly.

---

### Q37. Errata management. Remote Execution (REX).

```bash
hammer host errata list --host "server01.bank.com"
hammer host errata apply --host "server01" --errata-ids "RHSA-2024:1234"

# REX (replaces deprecated katello-agent):
hammer job-invocation create --job-template "Run Command - SSH Default" \
  --inputs "command=uptime" --search-query "name=server01"
```

> **Banking:** Never apply all errata blindly. Use CV filters → test in Dev/QA → promote to Prod.

---

### Q38. Satellite 5 vs 6. Manifest. LDAP.

- **Sat 5** = Spacewalk-based, EOL
- **Sat 6** = Foreman + Katello + Pulp + Candlepin (open-source stack)

```bash
hammer subscription upload --org "BankOrg" --file manifest.zip
hammer subscription refresh-manifest --org "BankOrg"
```

**Manifest expired?** Clients use cached content. Cannot sync NEW content. Download fresh manifest.

**LDAP:** Satellite → Administer → LDAP Authentication → AD server + base DN → map AD groups to Satellite roles.

---

## 8. Ansible

### Q39. Ansible architecture. How agentless works.

**Agentless:** Uses SSH (Linux) / WinRM (Windows). No daemon on managed nodes.

```
1. Control node connects via SSH
2. Transfers Python modules to /tmp/
3. Executes on target
4. Collects output, removes temp files
5. Returns results
```

**Requirements:** Python + SSH on managed nodes. That's it.

**Config precedence (highest first):**
1. `ANSIBLE_CONFIG` env var
2. `./ansible.cfg` (current dir)
3. `~/.ansible.cfg` (home)
4. `/etc/ansible/ansible.cfg` (global)

---

### Q40. [JD Q1] How to patch servers using Ansible?

**Pre-checks:** Reachable, disk space (>1GB on `/` and `/boot`), record kernel/services, take snapshot

**Patching:**
```yaml
- name: Update all packages
  yum:
    name: '*'
    state: latest
    exclude: "{{ exclude_packages | default(omit) }}"
  register: patch_result

- name: Reboot if needed
  reboot:
    reboot_timeout: 600
  when: patch_result.changed
```

**Post-checks:** Verify kernel, services, no read-only FS, no failed services, remove snapshot

**Rolling updates:**
```yaml
serial: 50                # 50 at a time
max_fail_percentage: 10   # stop if >10% fail
```

---

### Q41. [JD Q4] Create user on multiple servers.

```yaml
- name: Create users
  hosts: all
  become: yes
  tasks:
    - group: name=appgroup gid=5000

    - user:
        name: appuser01
        uid: 5001
        group: appgroup
        shell: /bin/bash
        password: "{{ 'TempPass!' | password_hash('sha512') }}"

    - authorized_key:
        user: appuser01
        key: "{{ lookup('file', '/path/to/key.pub') }}"

    - command: chage -d 0 appuser01    # force password change

    - lineinfile:
        path: /etc/sudoers.d/appuser01
        line: "appuser01 ALL=(ALL) NOPASSWD: ALL"
        create: yes
        validate: 'visudo -cf %s'
```

---

### Q42. Ansible Roles structure.

```
roles/webserver/
  tasks/main.yml       # entry point
  handlers/main.yml    # triggered by notify
  templates/*.j2       # Jinja2 templates
  files/               # static files
  vars/main.yml        # high-priority variables
  defaults/main.yml    # low-priority defaults (user overrides)
  meta/main.yml        # dependencies
```

> **defaults** = lowest precedence (override-friendly). **vars** = higher (stable). **Extra vars (-e)** = highest.

---

### Q43. Ansible Vault.

```bash
ansible-vault create secrets.yml
ansible-vault encrypt secrets.yml
ansible-vault edit secrets.yml
ansible-vault encrypt_string 'SuperSecret' --name 'db_password'

ansible-playbook site.yml --ask-vault-pass
ansible-playbook site.yml --vault-password-file=~/.vault_pass
```

> **Banking:** Never commit vault password to Git. chmod 600. Consider CyberArk/HashiCorp Vault integration.

---

### Q44. Error handling – retries, blocks, ignore_errors.

```yaml
# Ignore errors
- command: /opt/check.sh
  ignore_errors: yes

# Retry
- uri: url=http://localhost:8080/health
  until: result.status == 200
  retries: 10
  delay: 15

# Block / Rescue / Always (try-catch-finally)
- block:
    - yum: name='*' state=latest
  rescue:
    - shell: yum history undo last -y
  always:
    - file: path=/tmp/lock state=absent

# Custom conditions
- shell: /opt/version.sh
  changed_when: false
  failed_when: ver.rc != 0 and ver.rc != 2
```

> **Modules:** `command` (no pipes) vs `shell` (pipes OK) vs `raw` (no Python needed). **Always prefer specific modules** (yum, service, user) for idempotency.

---

### Q45. What is idempotency?

Same result whether run **once or 100 times**.

- **Idempotent:** `yum: name=httpd state=present` → only installs if missing
- **NOT idempotent:** `shell: yum install httpd` → runs every time

> **Banking:** Prevents accidental changes on re-run. Safe, predictable, auditable.

---

## 9. AWX

### Q46. What is AWX? Components.

AWX = open-source upstream for Ansible Automation Platform (formerly Tower). Provides Web UI, REST API, RBAC, scheduling, audit.

| Component | Purpose |
|-----------|---------|
| **Organizations** | Top-level tenant |
| **Inventories** | Hosts (static, smart, dynamic from Satellite/AWS) |
| **Credentials** | SSH keys, vault passwords (AES-256 encrypted) |
| **Projects** | Playbook collections linked to Git |
| **Job Templates** | Inventory + Project + Playbook + Credential |
| **Workflow Templates** | Chain job templates with success/failure paths |
| **Surveys** | Runtime input forms |
| **Schedules** | Cron-like scheduling |

---

### Q47. ServiceNow → AWX → Ansible workflow.

```
1. User raises request in ServiceNow ("Extend /app 10GB on server01")
2. CR approved by CAB
3. ServiceNow calls AWX REST API:
   POST https://awx.bank.com/api/v2/job_templates/15/launch/
   Body: {"extra_vars": {"target_host":"server01","mount":"/app","size":"10G"}}
4. AWX launches Job Template → runs Ansible Playbook via SSH
5. AWX captures stdout, exit status
6. AWX sends callback to ServiceNow (success/failure + output)
7. ServiceNow ticket auto-updated and closed
```

**Key API:**
```
GET  /api/v2/job_templates/            # list
POST /api/v2/job_templates/{id}/launch/ # trigger
GET  /api/v2/jobs/{id}/                # status
GET  /api/v2/jobs/{id}/stdout/         # output
```

---

### Q48. AWX RBAC – Why critical for banking?

| Role | Can Do |
|------|--------|
| Admin | Full CRUD |
| Use | Use in job template |
| Execute | Run jobs |
| Read | View only |

**Banking setup:**
- L1: Execute on monitoring only
- L2: Execute on standard changes
- L3: Execute on all including patching
- Leads: Admin on their org
- Auditors: Read-only everywhere

> Ensures **separation of duties**, **audit trail**, **SOX/PCI-DSS compliance**.

---

### Q49. Job Templates vs Workflow Templates. Troubleshooting.

**Job Template** = single playbook run
**Workflow Template** = chained templates:
```
Pre-check →[success]→ Patch →[success]→ Post-check →[success]→ Notify
                         ↓[failure]
                      Rollback → Notify Failure
```

**Job failure troubleshooting:**
1. Check stdout in AWX UI
2. Check AWX logs: `docker logs awx_task`
3. Increase verbosity to Debug, re-run
4. Test manually: `ansible-playbook playbook.yml -vvv`

---

## 10. Scripting

### Q50. Disk usage alert script.

```bash
#!/bin/bash
set -uo pipefail
THRESHOLD=80
MAILTO="admin@bank.com"

df -Ph | grep -vE '^Filesystem|tmpfs' | awk '{print $5 " " $6}' | while read -r usage mount; do
    pct=${usage%\%}
    if [ "$pct" -ge "$THRESHOLD" ]; then
        echo "WARNING: $mount is ${usage} full on $(hostname)" | \
          mail -s "Disk Alert: $(hostname)" "$MAILTO"
    fi
done
```

---

### Q51. Health check script.

```bash
#!/bin/bash
set -uo pipefail
echo "=== Health Check: $(hostname) - $(date) ==="
echo "Uptime: $(uptime -p)"
echo "Load: $(cat /proc/loadavg | awk '{print $1,$2,$3}') (Cores: $(nproc))"
echo "Memory: $(free -h | awk '/Mem/{print $3"/"$2}')"
echo "Root Disk: $(df -h / | awk 'NR==2{print $5}')"

for svc in sshd crond rsyslog; do
    systemctl is-active --quiet "$svc" && echo "[OK] $svc" || echo "[FAIL] $svc"
done

ZOMBIES=$(ps aux | awk '$8=="Z"' | wc -l)
[ "$ZOMBIES" -gt 0 ] && echo "[WARN] $ZOMBIES zombie processes"
mount | grep "ro," && echo "[CRITICAL] Read-only filesystem!"
```

---

### Q52. `set -euo pipefail`, `$@` vs `$*`, subshell pitfalls.

| Flag | Meaning |
|------|---------|
| `-e` | Exit if any command fails |
| `-u` | Treat unset variables as errors |
| `-o pipefail` | Pipe returns exit code of last FAILED command |

**`$@` vs `$*`:**
- `"$@"` = all args as separate words (use this)
- `"$*"` = all args as single string

**Subshell trap:**
```bash
count=0
cat file | while read line; do ((count++)); done
echo $count    # Still 0! Pipe creates subshell.

# Fix: process substitution
while read line; do ((count++)); done < <(cat file)
```

**Special vars:** `$?` = exit code | `$$` = PID | `$!` = last bg PID | `$#` = arg count

---

### Q53. grep, sed, awk, cut examples.

```bash
# grep
grep -i "error" file              # case insensitive
grep -rn "password" /etc/         # recursive + line numbers
grep -v "INFO" file               # exclude
grep -E "ERROR|FATAL" file        # OR pattern

# sed
sed 's/old/new/g' file            # replace all
sed -i 's/old/new/g' file         # in-place
sed -n '10,20p' file              # print lines 10-20
sed '/^#/d; /^$/d' file           # delete comments + blanks

# awk
awk -F: '{print $1, $3}' /etc/passwd    # custom delimiter
awk '$3>1000 {print $1}' /etc/passwd    # conditional
df -h | awk '{gsub(/%/,""); if($5>80) print $6, $5"%"}'

# cut
cut -d: -f1,3 /etc/passwd         # fields with delimiter
```

---

## 11. CI/CD Pipelines

### Q54. CI/CD for infrastructure automation.

```
Git push → Jenkins → Lint (ansible-lint) → Syntax check → Dry run (--check)
→ Deploy Dev → Test → Manual approval → Deploy Prod
```

```groovy
pipeline {
    agent any
    stages {
        stage('Lint')   { steps { sh 'ansible-lint playbooks/*.yml' } }
        stage('Syntax') { steps { sh 'ansible-playbook patch.yml --syntax-check' } }
        stage('Dev')    { steps { sh 'ansible-playbook patch.yml -i inventory/dev' } }
        stage('Prod')   {
            input { message "Approve production?" }
            steps { sh 'ansible-playbook patch.yml -i inventory/prod' }
        }
    }
}
```

| Term | Meaning |
|------|---------|
| **CI** | Auto test on every commit (lint, syntax) |
| **CD (Delivery)** | Auto deploy to staging, manual approval for prod |
| **CD (Deployment)** | Fully auto including prod (rare in banking) |

---

### Q55. Infrastructure as Code (IaC).

Ansible playbooks in **Git** → **pull requests** with review → **CI pipeline** (lint, test) → **AWX** deployment (RBAC, audit) → **tagged releases** for rollback.

**Banking benefits:** Audit trail, consistency, compliance, rollback, documentation.

---

## 12. Monitoring & Performance

### Q56. Key monitoring tools and metrics.

```bash
top/htop              # real-time CPU/memory per process
vmstat 1 5            # CPU, memory, I/O overview
iostat -x 1 5         # disk I/O detail (%util, await)
sar -u/-r/-b/-n DEV   # historical CPU/memory/IO/network
mpstat -P ALL 1       # per-CPU breakdown
iotop                 # real-time I/O by process
free -h               # memory summary
ss -s                 # socket statistics
```

**vmstat columns:** `r` = run queue | `b` = blocked | `si/so` = swap (should be 0) | `wa` = I/O wait

---

### Q57. Load average – how to interpret.

```bash
uptime    # load average: 2.50, 3.10, 4.00
```

**Rule:** Compare to CPU cores (`nproc`).

| 4-core server | Meaning |
|--------------|---------|
| Load 1.0 | 25% utilized |
| Load 4.0 | 100% (at capacity) |
| Load 8.0 | 200% overloaded |

**Trend:** 1min > 5min > 15min = decreasing (recovering). Opposite = growing problem.
**High load + low CPU?** Check `wa` in vmstat – it's I/O, not CPU.

---

## 13. Networking

### Q58. Networking troubleshooting commands.

```bash
ip addr show                    # interfaces and IPs
ip route show                   # routing table
ss -tlnp                        # TCP listening + process
nc -zv server 22                # test port
ping / traceroute / mtr         # connectivity
nslookup / dig                  # DNS
tcpdump -i eth0 port 22 -nn    # packet capture
firewall-cmd --list-all         # firewall rules
```

---

### Q59. Bonding/teaming.

| Mode | Name | Use Case |
|------|------|----------|
| 0 | round-robin | Requires switch support |
| **1** | **active-backup** | **Most common** – failover |
| 4 | 802.3ad/LACP | Best throughput (requires switch) |

```bash
nmcli connection add type team con-name team0 ifname team0 team.runner activebackup
nmcli connection add type team-slave con-name port1 ifname eth0 master team0
nmcli connection add type team-slave con-name port2 ifname eth1 master team0
teamdctl team0 state
```

---

## 14. VMware / Virtualization

### Q60. VMware concepts for Linux admin.

| Concept | What It Does |
|---------|-------------|
| **HA** | Auto-restarts VMs if ESXi host fails |
| **DRS** | Auto-migrates VMs to balance load |
| **vMotion** | Live migration (no downtime) |
| **Snapshot** | Point-in-time state (rollback before patching) |
| **VxRail** | Dell hyper-converged running vSphere |

```bash
vmware-toolbox-cmd -v                          # VMtools version
echo 1 > /sys/class/block/sda/device/rescan    # after disk expand in VMware
```

> **Snapshot rule:** Take before patching, **delete within 72 hours**. Long-lived snapshots degrade performance.

---

## 15. AWS Cloud

### Q61. EC2, VPC, Security Groups.

| Component | Purpose |
|-----------|---------|
| **EC2** | Virtual servers (AMI = template, key pairs for SSH) |
| **VPC** | Isolated network |
| **Subnets** | Public (internet) + Private (internal) |
| **Security Groups** | Per-instance firewall (stateful, allow only) |
| **NACLs** | Per-subnet firewall (stateless, allow + deny) |
| **NAT Gateway** | Private servers → internet for updates |

---

## 16. Resume Deep Dive

### Q62. How do you handle patching 5000+ servers at scale?

1. **Satellite** – content views with filters, lifecycle promotion (Dev → QA → Prod)
2. **Ansible + AWX** – playbooks with pre/post checks, batched execution (serial: 50)
3. **Change management** – ServiceNow CR, CAB approval
4. **Rollback** – VMware snapshots + previous CV version
5. **Monitoring** – post-patch validation, on-call team

---

### Q63. How did you reduce manual effort by 40%?

Automated top 5 repetitive tasks with Ansible + AWX:
- Daily health checks (scheduled in AWX)
- Filesystem extension (ServiceNow → AWX trigger)
- User management (bulk create/modify)
- Log cleanup (auto compress + delete)

> Impact: 40% of 8-person team's daily time reclaimed for project work.

---

### Q64. Critical P1 incident (STAR method).

**Situation:** 2 AM, production Oracle DB server unresponsive, banking app down.
**Task:** Restore within 30-min SLA as on-call L3.
**Action:** Console access → load 250+ on 16-core → vmstat 95% I/O wait → `multipath -ll` showed failed SAN path → coordinated HBA replacement → tuned queue depth on active path.
**Result:** Restored in 25 min (within SLA). Added proactive multipath monitoring.

---

### Q65. Datacenter migration of 500+ VMs.

- Inventory all VMs, group by tier/priority
- vMotion for live migration, VMware Converter for V2V
- Waves: Dev → QA → Production (weekends)
- Ansible pre/post checks per VM
- **Result:** 500+ VMs, 3 months, zero data loss, <2 hours total unplanned downtime

---

## 17. Behavioral Questions

### Q66. How do you handle unknown problems?

1. Check documentation (man pages, Red Hat KB, internal wiki)
2. Check logs (dmesg, journalctl, /var/log/messages)
3. Consult team (share findings)
4. Open Red Hat support case
5. Document resolution in knowledge base

> **Never say:** "I'll Google it." **Say:** "I'll consult man pages, Red Hat documentation, and our knowledge base."

---

### Q67. Change management in banking.

| Type | Process |
|------|---------|
| **Standard** | Pre-approved, low-risk → follow SOP |
| **Normal** | CR in ServiceNow → CAB review → scheduled window |
| **Emergency** | Verbal approval → retrospective CR |

Every change: pre-implementation plan, rollback plan, impact assessment, stakeholder communication, post-verification.

---

### Q68. Automating a repetitive task (STAR).

**S:** Monthly 3-day disk space check across 5000 servers.
**T:** Automate to free up team.
**A:** Ansible playbook + AWX scheduling + ServiceNow integration for FS extension.
**R:** 3 person-days → zero. 36 person-days/year reclaimed.

---

## 18. Quick Fire / Tricky

### Q69. What happens when you type `ls -l`?

Shell reads input → parses → searches `$PATH` → `fork()` child → `exec()` ls binary → `opendir()` / `readdir()` / `stat()` syscalls → format output → `write()` to stdout → exit → parent `wait()` → prompt.

---

### Q70. `su` vs `su -`

| Command | Behavior |
|---------|----------|
| `su user` | Switch user, **keep** current env |
| `su - user` | Switch user + load **full login env** |

> Always use `su -` for admin tasks.

---

### Q71. Redirection operators.

| Operator | Meaning |
|----------|---------|
| `>` | stdout overwrite |
| `>>` | stdout append |
| `2>` | stderr overwrite |
| `&>` | both to file |
| `2>&1` | stderr → where stdout goes |
| `/dev/null` | discard everything |

---

### Q72. cron vs systemd timer.

| Feature | cron | systemd timer |
|---------|------|--------------|
| Config | crontab -e | .timer + .service |
| Logging | syslog | journalctl |
| Missed runs | Skipped | `Persistent=true` catches up |

---

### Q73. Check which port a process listens on.

```bash
ss -tlnp                     # TCP listening + process
ss -tlnp | grep <process>
lsof -i :<port>
```

---

### Q74. `yum update` vs `yum upgrade`.

| Command | Behavior |
|---------|----------|
| `yum update` | Updates, **keeps** obsolete packages (conservative) |
| `yum upgrade` | Updates + **removes** obsoletes |

> **Banking:** Use `yum update` (no surprise removals). In RHEL 8+ (dnf) they're identical.

---

### Q75. `/boot` is full.

```bash
# RHEL 7:
package-cleanup --oldkernels --count=2
# RHEL 8/9:
dnf remove --oldinstallonly --setopt installonly_limit=2
# Persistent: installonly_limit=2 in /etc/dnf/dnf.conf
```

---

### Q76. journalctl key patterns.

```bash
journalctl -u sshd                         # service logs
journalctl -u sshd --since "1 hour ago"    # time filter
journalctl -xe                             # recent errors
journalctl -k                              # kernel (dmesg)
journalctl -b -1                           # previous boot
journalctl -p err                          # priority filter
journalctl --vacuum-size=500M              # limit size
```

---

### Q77. `restart` vs `reload`.

| Command | Behavior |
|---------|----------|
| `restart` | Stop + start (brief downtime) |
| `reload` | SIGHUP to re-read config (no downtime) |

---

### Q78. `/etc/fstab` format and critical options.

```
<device>  <mount>  <type>  <options>  <dump>  <fsck>
UUID=xxx  /data    xfs     defaults   0       0
```

| Option | Purpose |
|--------|---------|
| `_netdev` | Wait for network (NFS, iSCSI) |
| `nofail` | Don't fail boot if mount fails |
| `noatime` | No access time updates (performance) |
| `noexec` | No binary execution (security for /tmp) |

> **Boot failure trap:** NFS mount without `_netdev` + `nofail` → server won't boot if NFS is down!

---

### Q79. Key numbers to remember.

| Item | Value |
|------|-------|
| MBR max | 2 TB, 4 primary partitions |
| GPT max | 8 ZB, 128 partitions |
| ext4 max file | 16 TB |
| XFS max file | 8 EB |
| XFS shrink | **NOT possible** |
| SSH port | 22 |
| NFS port | 2049 |
| `/etc/passwd` fields | 7 |
| Load 1.0 = | 1 CPU core fully used |
| SUID / SGID / Sticky | 4000 / 2000 / 1000 |
| Default umask | 022 (files: 644, dirs: 755) |

---

### Q80. RED FLAGS – Never say these in interview!

| Never Say | Say Instead |
|-----------|-------------|
| "I disable SELinux" | "I troubleshoot and fix the policy" |
| `chmod 777` | Use specific permissions + ACLs |
| `kill -9` first | Try SIGTERM (15) first |
| "I edit grub.cfg directly" | "I edit `/etc/default/grub` and run `grub2-mkconfig`" |
| "I'll Google it" | "I'll consult man pages, Red Hat KB, documentation" |
| "I patch production directly" | "Always through change management" |
| "I use root for everything" | "sudo with named accounts for audit trail" |
| "No backup before changes" | "Always snapshot + old CV for rollback" |
| "I don't know" *(stop)* | "I haven't worked with X directly, but based on Y..." |

---

> **Good luck with the interview!** 🚀
