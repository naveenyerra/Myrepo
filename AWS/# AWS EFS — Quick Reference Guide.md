# AWS EFS — Quick Reference Guide

---

## What is EFS?

EFS (Elastic File System) is AWS's managed shared file storage. Multiple EC2 instances can mount and use it at the same time. It uses NFS protocol, auto-scales, and you pay only for what you use.

| Feature | EBS | EFS | S3 |
|---|---|---|---|
| Type | Block storage | File storage (NFS) | Object storage |
| Access | Single EC2 | Multiple EC2s simultaneously | Via API |
| Scales | Manual | Automatic | Unlimited |
| Use Case | OS disk, DB | Shared config, app data | Backups, static assets |

---

## Prerequisites

- EFS and EC2 must be in the **same VPC**
- **Mount Target must exist in the same AZ** as your EC2
- Mount Target **Security Group must allow inbound TCP 2049** from EC2
- `nfs-utils` installed on EC2
- `amazon-efs-utils` installed if using mount helper
- VPC **DNS hostnames and DNS resolution** must be enabled

---

## Install amazon-efs-utils

**Amazon Linux:**
```bash
dnf install -y amazon-efs-utils
```

**RHEL — Build from source:**
```bash
dnf install -y git make rpm-build gcc rust cargo openssl-devel nfs-utils stunnel
git clone https://github.com/aws/efs-utils
cd efs-utils
make rpm
dnf install -y build/amazon-efs-utils*rpm
```

**Verify install:**
```bash
mount.efs --version
```

---

## Mount Commands

**Create mount point:**
```bash
mkdir -p /mnt/efs
```

**Mount using mount helper (recommended):**
```bash
mount -t efs fs-xxxxxxxx:/ /mnt/efs
```

**Mount with TLS:**
```bash
mount -t efs -o tls fs-xxxxxxxx:/ /mnt/efs
```

**Mount using native NFS (no efs-utils needed):**
```bash
mount -t nfs4 -o nfsvers=4.1 fs-xxxxxxxx.efs.<region>.amazonaws.com:/ /mnt/efs
```

**Verify mount:**
```bash
df -h | grep efs
mount | grep efs
```

**Unmount:**
```bash
umount /mnt/efs
```

---

## Persistent Mount (survive reboot)

Add to `/etc/fstab`:

**Mount helper:**
```
fs-xxxxxxxx:/ /mnt/efs efs _netdev,tls 0 0
```

**Native NFS:**
```
fs-xxxxxxxx.efs.<region>.amazonaws.com:/ /mnt/efs nfs4 nfsvers=4.1,hard,_netdev 0 0
```

**Test fstab without rebooting:**
```bash
mount -a
```

> Replace `fs-xxxxxxxx` with your actual EFS File System ID from AWS Console.

---

## Common Issues

| Symptom | Cause | Fix |
|---|---|---|
| Mount hangs forever | SG not allowing TCP 2049 | Open port 2049 on mount target SG |
| Connection timed out | No mount target in that AZ | Create mount target in EC2's AZ |
| DNS resolution fails | VPC DNS not enabled | Enable DNS hostnames in VPC |
| Permission denied | POSIX ownership mismatch | `chown` the EFS directory |
| Mount lost after reboot | Missing `_netdev` in fstab | Add `_netdev` flag |
| TLS mount fails | stunnel missing or too old | Update `amazon-efs-utils` |
| `wrong fs type` error | efs-utils not installed | Install `amazon-efs-utils` or use `-t nfs4` |
| Boot hangs after fstab edit | Missing `_netdev` | Boot recovery, fix fstab |

---

## Troubleshooting Commands

**Check if mounted:**
```bash
mount | grep efs
df -h | grep efs
```

**Check port 2049 connectivity:**
```bash
nc -zv <mount-target-ip> 2049
```

**Check DNS resolution:**
```bash
nslookup fs-xxxxxxxx.efs.<region>.amazonaws.com
```

**Check mount helper logs:**
```bash
cat /var/log/amazon/efs/mount.log
tail -f /var/log/amazon/efs/mount.log
```

**Check system logs:**
```bash
journalctl -xe | grep efs
dmesg | grep nfs
```

**Check stunnel running (TLS mounts):**
```bash
ps aux | grep stunnel
```

**Check NFS service:**
```bash
systemctl status nfs-utils
```

**Test fstab:**
```bash
mount -a
```

---

## Troubleshooting Flow

```
Mount hanging?
    └── Check SG — is port 2049 open on mount target?

DNS not resolving?
    └── Check VPC DNS hostnames and resolution are enabled

Permission denied after mount?
    └── chown /mnt/efs to the correct user

Mount lost after reboot?
    └── Add _netdev flag to fstab entry

TLS mount failing?
    └── Check stunnel is running
    └── Check amazon-efs-utils is installed
```

---

## Interview Questions — Basic

**Q: EFS vs EBS?**
EFS is shared file storage — many EC2s at once. EBS is block storage attached to one EC2.

**Q: What port does EFS use?**
TCP port 2049 (NFS).

**Q: What is a Mount Target?**
Network entry point for EFS in each AZ. One per AZ, each with its own IP and DNS name.

**Q: Why does `df -h` show 8 EB for EFS?**
That is EFS's theoretical max size — not actual usage. Check actual usage in EFS console.

**Q: How to persist a mount after reboot?**
Add to `/etc/fstab` with the `_netdev` flag.

---

## Interview Questions — Senior / L3

**Q: How does TLS work with the mount helper?**
Mount helper spawns a `stunnel` process. NFS traffic goes to stunnel locally, which wraps it in TLS and forwards to the mount target. Kernel thinks it is a local NFS server.

**Q: What is an EFS Access Point?**
A named entry point that enforces a specific directory as root and a specific POSIX user/group for all I/O. Used for multi-tenant setups or containers needing isolation.

**Q: What is close-to-open consistency?**
When one instance closes a file, the next instance to open it sees the latest data. Concurrent writes are not immediately visible to other instances. This is why EFS is not suitable for databases.

**Q: How to monitor EFS in production?**
Watch `BurstCreditBalance` (if it hits 0, throughput drops), `PercentIOLimit` (if near 100%, switch to Max I/O), and `ClientConnections` in CloudWatch.

**Q: Can EFS be accessed from on-premises?**
Yes — via Direct Connect or VPN into the VPC. Mount using native NFS client pointing at the mount target IP or DNS.
