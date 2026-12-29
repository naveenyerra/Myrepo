# 🐧 Linux Production Troubleshooting — Interview Q&A

> Crisp, interview-ready answers from a **6-year Linux experience** perspective.  
> Covers performance, disk, networking, security, systemd, cron, LVM, and production outages.

---

## 📋 Table of Contents

- [Performance Troubleshooting](#-performance-troubleshooting)
- [Disk Issues](#-disk-issues)
- [Ports, Services & Systemd](#-ports-services--systemd)
- [Monitoring](#-monitoring)
- [Networking](#-networking)
- [Security & Access Control](#-security--access-control)
- [Cron & Automation](#-cron--automation)
- [Disk, LVM & Filesystems](#-disk-lvm--filesystems)
- [SSH & Auditing](#-ssh--auditing)
- [Production Outages](#-production-outages)

---

## 🔥 Performance Troubleshooting

### Q: Server is running slow — CPU, memory, or I/O issue?

Start with `top` or `htop` for a quick overview. Look at:
- **%CPU** column → high CPU means compute-bound
- **%MEM / swap usage** → high swap means memory pressure
- **Load average vs CPU count** → load > CPU count = saturation

Then use `vmstat 1` — the `r` column shows runnable processes (CPU), `si/so` show swap (memory), `bi/bo` show disk I/O. Use `iostat -x 1` to confirm disk bottleneck — look for `%util` near 100% and high `await` (ms).

---

### Q: High CPU utilization — how to troubleshoot?

1. `top` → press `P` to sort by CPU → identify the PID
2. `ps aux --sort=-%cpu | head -10` — snapshot
3. `pidstat -u 1` — track per-process CPU over time
4. `strace -p <PID>` — see system calls being made
5. Check `us` vs `sy` in `top` — user-space vs kernel CPU
6. For Java/.NET: take a thread dump; for C/C++: use `perf top`
7. Check `dmesg` and `/var/log/messages` for kernel-level issues (IRQ storms, etc.)

---

### Q: Process consuming too much memory — debug and fix?

1. `top` → press `M` to sort by memory → get PID
2. `cat /proc/<PID>/status` → check `VmRSS` (physical), `VmSwap`
3. `pmap -x <PID>` → memory map breakdown
4. `/proc/<PID>/smaps` → granular segment detail
5. For C/C++: `valgrind --leak-check=full ./app`
6. Fix: restart the service, tune via `ulimit`/cgroups, or fix the leak in code

---

### Q: How to analyze memory leaks in Linux?

- Watch `free -h` repeatedly — if available memory keeps shrinking without recovery, suspect a leak
- `smem` — shows PSS (proportional set size), more accurate than RSS
- `/proc/<PID>/smaps` — track heap growth over time
- C/C++: `valgrind --leak-check=full ./app`
- Java: `jmap -heap <PID>`, `jstack`, GC logs
- `sar -r 1` — historical memory stats (requires `sysstat`)
- **Key sign:** RSS grows continuously, never shrinks, even under idle load

---

## 💾 Disk Issues

### Q: df and du show different values — why and how to fix?

This happens when a **file is deleted but still held open** by a running process. `du` sees the file as gone (filesystem), but `df` sees the blocks still allocated (kernel).

**Fix:**
```bash
lsof | grep deleted    # find the process holding the open file handle
```
Restart or send `SIGHUP` to that process — space is freed immediately.

---

### Q: File deleted but disk space not freed — fix?

Same root cause — a process still holds the file descriptor open.

```bash
lsof | grep "(deleted)"                  # identify PID and FD number
> /proc/<PID>/fd/<FD>                    # truncate without closing (if restart not possible)
df -h                                    # verify space is freed
```

---

## ⚙️ Ports, Services & Systemd

### Q: Which process is using a specific port?

```bash
ss -tulnp | grep <port>       # fastest, shows PID + process name
lsof -i :<port>               # alternative
netstat -tulnp | grep <port>  # older systems
```

---

### Q: Service not starting — troubleshoot?

1. `systemctl status <service>` — last log lines + exit code
2. `journalctl -u <service> -n 50 --no-pager` — full unit logs
3. Decode exit codes: `1` = generic error, `127` = binary not found
4. Validate config: `nginx -t`, `apachectl configtest`
5. Check permissions on binary, working dir, log files
6. Check port conflicts with `ss -tulnp`
7. Run the binary manually as the service user to reproduce interactively

---

### Q: How to debug a systemd service failure?

1. `systemctl status <service>`
2. `journalctl -u <service> --since "10 minutes ago"`
3. `systemctl cat <service>` — review the unit file
4. Verify `ExecStart` binary exists and is executable
5. Verify `User=`, `WorkingDirectory=`, `EnvironmentFile=` all exist
6. `systemd-analyze verify <unit-file>` — syntax check
7. `strace -f -p <PID>` if it starts but immediately crashes

---

### Q: Analyze logs efficiently for production issues?

```bash
journalctl -u <service> -f                          # follow real-time
journalctl --since "10:00" --until "10:30"          # time-bounded
grep -i "error\|warn\|critical" /var/log/app.log    # keyword filter
tail -f /var/log/syslog | grep <keyword>            # real-time filter
zgrep "error" /var/log/app.log.gz                   # compressed logs
```

In production at scale: centralize with **ELK stack** or **Grafana Loki**.

---

## 📊 Monitoring

### Q: Monitor real-time system performance?

| Tool | Purpose |
|------|---------|
| `top` / `htop` | CPU, memory, process overview |
| `vmstat 1` | CPU, memory, swap, I/O per second |
| `iostat -x 1` | Disk throughput and latency |
| `sar -u 1 10` | CPU utilization history |
| `nethogs` | Per-process network bandwidth |
| `iotop` | Per-process disk I/O |
| `glances` | All-in-one dashboard |

Production: **Prometheus + Grafana**, Datadog, or Zabbix.

---

### Q: Check open file descriptors and fix "too many open files"?

```bash
ulimit -n                          # current limit for the shell
lsof -p <PID> | wc -l             # FD count for a process
cat /proc/<PID>/limits             # actual process limits
```

**Fix:**

`/etc/security/limits.conf`:
```
* soft nofile 65536
* hard nofile 65536
```

For systemd services, add to the unit file:
```ini
LimitNOFILE=65536
```

System-wide: `sysctl -w fs.file-max=500000`

---

## 🌐 Networking

### Q: Troubleshoot network connectivity between two servers?

Layer-by-layer approach:
1. `ping <target>` — ICMP reachability
2. `traceroute <target>` — path and drop point
3. `nc -zv <host> <port>` — test specific port connectivity
4. `iptables -L -n` or `firewall-cmd --list-all` — check firewall
5. `ip route show` / `ip route get <IP>` — routing table
6. `ip addr` / `ip link show` — interface must be UP with correct IP
7. Test from **both ends** — connectivity issues can be one-directional

---

### Q: Check DNS issues in Linux?

```bash
dig <hostname>                    # basic resolution
dig @8.8.8.8 <hostname>           # test against known-good resolver
cat /etc/resolv.conf              # configured DNS servers
cat /etc/nsswitch.conf            # resolution order (files → dns)
systemd-resolve --status          # if using systemd-resolved
getent hosts <hostname>           # test via glibc (respects nsswitch)
systemd-resolve --flush-caches    # flush DNS cache
```

If `dig` and `getent` give different results — it's a local cache/resolver issue.

---

### Q: Capture and analyze network packets?

```bash
tcpdump -i eth0 port 80 -w capture.pcap      # capture to file
tcpdump -i any host <IP> -nn                 # real-time, no DNS resolution
tcpdump -i eth0 -A -s 0 port 443            # show ASCII payload
tcpdump 'tcp[tcpflags] & tcp-rst != 0'      # catch TCP resets
tcpdump -c 100 -i eth0                       # limit to 100 packets
```

Open `.pcap` files in **Wireshark** for GUI analysis.

---

### Q: Troubleshoot slow network performance?

1. `iperf3 -s` on server, `iperf3 -c <server>` on client — raw throughput test
2. `ping <host>` — latency and packet loss
3. `ethtool eth0` — verify speed/duplex (half-duplex = major culprit)
4. `netstat -s | grep retransmit` — TCP retransmissions = congestion or loss
5. `ss -s` — socket summary with retransmit counters
6. `tc qdisc show` — check if traffic shaping/QoS is applied
7. `ethtool -k eth0` — NIC offload settings

---

## 🔒 Security & Access Control

### Q: How to secure a Linux server in production?

- `PermitRootLogin no` in `/etc/ssh/sshd_config`
- `PasswordAuthentication no` — key-based auth only
- Enable firewall: `ufw` or `firewalld` — allow only needed ports
- Keep packages updated: `unattended-upgrades` (Debian) / `dnf-automatic` (RHEL)
- Disable unused services: `systemctl disable <service>`
- Install `fail2ban` — block brute-force SSH attempts
- Enable `auditd` for activity logging
- Review `/etc/sudoers` and `~/.ssh/authorized_keys` regularly
- Principle of least privilege for all users and services

---

### Q: Manage user permissions and access control securely?

```bash
useradd -m -s /bin/bash <user>        # create user
usermod -aG sudo <user>               # add to group
passwd -l <user>                      # lock account
setfacl -m u:<user>:rwx <file>       # fine-grained ACL
getfacl <file>                        # view ACLs
```

- Service accounts must have `/sbin/nologin` shell and no home directory
- Never give blanket `ALL` in sudoers — restrict to specific commands
- Audit stale accounts regularly in `/etc/passwd`

---

### Q: What is SELinux and how to troubleshoot?

SELinux is a **mandatory access control (MAC)** system. Even root is denied if the policy doesn't permit the action.

**Modes:** `enforcing` (blocks + logs) | `permissive` (logs only) | `disabled`

```bash
getenforce                                          # check current mode
ausearch -m avc -ts recent                          # find denials
sealert -a /var/log/audit/audit.log                 # human-readable fix suggestions
setenforce 0                                        # temp switch to permissive (confirm it's SELinux)
restorecon -Rv /path                                # restore correct file context
audit2allow -M mypolicy < /var/log/audit/audit.log  # generate policy module
semodule -i mypolicy.pp                             # apply the policy
```

> ⚠️ Never disable SELinux in production — fix the policy instead.

---

## ⏰ Cron & Automation

### Q: Schedule and manage cron jobs effectively?

```bash
crontab -e                          # edit user crontab
# MIN HOUR DAY MONTH WEEKDAY COMMAND
  0   2   *    *      *    /opt/backup.sh >> /var/log/backup.log 2>&1
```

- Always use **absolute paths** — cron runs with minimal `PATH`
- Redirect output: `>> /var/log/job.log 2>&1`
- System-wide jobs: `/etc/cron.d/` or `/etc/crontab` (include username field)
- Use `anacron` for jobs that must run even if the system was off

---

### Q: Cron job not running — how to debug?

1. `systemctl status cron` (or `crond`) — is cron running?
2. `grep CRON /var/log/syslog` or `journalctl -u cron` — did cron fire the job?
3. `crontab -l` — verify syntax is correct
4. Use absolute paths for all commands and scripts
5. Set `PATH`, `JAVA_HOME`, etc. explicitly in the crontab — cron doesn't inherit your env
6. Check script is executable: `chmod +x /path/to/script.sh`
7. Check `/var/mail/<user>` — cron sends stdout/stderr as mail by default
8. Add `>> /tmp/cronjob.log 2>&1` temporarily to capture all output

---

## 🗄️ Disk, LVM & Filesystems

### Q: Manage disk partitions and LVM?

```bash
lsblk && pvs && vgs && lvs            # view current layout

pvcreate /dev/sdb                     # initialize physical volume
vgcreate myvg /dev/sdb               # create volume group
lvcreate -L 10G -n mylv myvg         # create logical volume
mkfs.ext4 /dev/myvg/mylv             # format
mount /dev/myvg/mylv /mnt/data       # mount
```

---

### Q: Extend a filesystem without downtime?

For LVM + ext4/xfs (online resize — **no unmount needed**):

```bash
lvextend -L +10G /dev/myvg/mylv      # extend the logical volume
resize2fs /dev/myvg/mylv             # resize ext4 filesystem
xfs_growfs /mountpoint               # resize xfs filesystem
```

For cloud VMs: extend the disk → `growpart /dev/sda 1` → resize filesystem.

> ⚠️ XFS can only grow, never shrink. ext4 shrink requires unmount.

---

### Q: Troubleshoot mount issues?

```bash
mount && findmnt                      # what's currently mounted
dmesg | tail                          # kernel messages about mount errors
blkid                                 # verify UUID and filesystem type
mount -a                              # test /etc/fstab without rebooting
fsck /dev/sdX                         # check filesystem (unmount first)
showmount -e <server>                 # NFS: check exports
```

---

### Q: Handle zombie processes?

Zombies are dead processes whose parent hasn't called `wait()`. They hold a PID but consume no real resources.

```bash
ps aux | grep Z                       # identify zombie processes
ps -o ppid= -p <zombie-PID>          # find the parent PID
kill -SIGCHLD <parent-PID>           # signal parent to reap the zombie
```

> ⚠️ `kill -9` does **not** work on zombies — they're already dead. Restart the parent process.

---

## 🔍 SSH & Auditing

### Q: Troubleshoot SSH login issues?

```bash
ssh -vvv user@host                    # verbose — shows exactly where it fails
systemctl status sshd                 # is sshd running?
tail -f /var/log/auth.log             # server-side errors (Debian)
journalctl -u sshd -f                 # server-side errors (RHEL/systemd)
```

**Common causes:**
- `~/.ssh` must be `700`, `authorized_keys` must be `600`, owned by the user
- Check `AllowUsers`, `DenyUsers`, `AllowGroups` in `/etc/ssh/sshd_config`
- Firewall blocking port 22 (or custom port)
- SELinux or PAM blocking the login

---

### Q: Audit system activities in Linux?

```bash
systemctl enable auditd               # enable audit daemon
ausearch -k <key>                     # search by audit rule key
aureport --summary                    # high-level activity report
last                                  # login history
lastb                                 # failed login attempts
who && w                              # who is currently logged in
```

Define rules in `/etc/audit/rules.d/` — e.g., watch sensitive files:
```bash
-w /etc/passwd -p wa -k passwd_changes
-w /etc/sudoers -p wa -k sudoers_changes
```

---

### Q: Automate repetitive tasks in Linux?

- **Shell scripts + cron** — for scheduled, recurring tasks
- **Ansible** — idempotent config management across multiple servers
- **`at` command** — one-time scheduled tasks
- **`inotifywait`** — event-driven automation triggered by file changes
- **Makefile** — task orchestration in projects
- Always: use functions, logging, and error handling in scripts
- Store all scripts in **Git** — version control is non-negotiable

---

### Q: Optimize system performance for high-load applications?

| Layer | Tuning Action |
|-------|--------------|
| **CPU** | Set governor to `performance`; use `taskset`/`numactl` for CPU pinning |
| **Memory** | Lower `vm.swappiness`; tune `vm.dirty_ratio` for write-heavy apps |
| **Disk** | Use `deadline`/`noop` I/O scheduler for SSDs; mount with `noatime` |
| **Network** | Tune `net.core.somaxconn`, `net.ipv4.tcp_tw_reuse`; increase socket buffers |
| **Limits** | Raise `ulimit -n` and `ulimit -u` for the app user |
| **Huge Pages** | Enable for Oracle, Redis, Postgres to reduce TLB pressure |

> 🔑 Always **profile first** with `perf`, `strace`, `iotop` — don't tune blindly.

---

## 🚨 Production Outages

### Q: Handle production outages step by step?

| Step | Action |
|------|--------|
| **1. Assess** | `uptime`, `top`, `df -h`, `free -h` — 30-second health check |
| **2. Check recent changes** | Deployments, config changes, cron jobs that ran recently |
| **3. Check logs** | `journalctl -xe`, app logs — find the **first** error timestamp |
| **4. Isolate the layer** | App? DB? Network? Host OS? |
| **5. Restore service first** | Restart, roll back deployment, or failover |
| **6. Communicate** | Keep stakeholders updated on status + ETA |
| **7. Preserve evidence** | Capture `dmesg`, logs, `ps`, `netstat` **before** restarting |
| **8. Root cause analysis** | Once service is stable, dig deep |
| **9. Post-mortem** | Document: timeline, root cause, impact, prevention |
| **10. Fix it properly** | Don't just restart and forget |

---

## 🛠️ Quick Reference Cheatsheet

```bash
# Performance
top / htop / glances               # real-time overview
vmstat 1                           # CPU + memory + I/O stats
iostat -x 1                        # disk utilization
sar -u 1 10                        # CPU history

# Process
ps aux --sort=-%cpu | head         # top CPU consumers
pmap -x <PID>                      # memory map
lsof -p <PID>                      # open files for process
strace -p <PID>                    # system call trace

# Disk
df -h                              # disk usage
du -sh /*                          # directory sizes
lsof | grep deleted                # files deleted but space not freed
lsblk && pvs && vgs && lvs        # LVM layout

# Network
ss -tulnp                          # listening ports + PIDs
tcpdump -i eth0 port 80            # packet capture
iperf3 -c <server>                 # throughput test
dig <hostname> && dig @8.8.8.8     # DNS resolution

# Logs
journalctl -u <service> -f         # follow service logs
ausearch -m avc -ts recent         # SELinux denials
grep -i error /var/log/app.log     # error filter
```

---

*Maintained for Linux SRE/DevOps interview preparation.*
