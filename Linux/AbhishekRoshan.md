# Linux Administration — Interview Q&A Reference
## Table of Contents

1. [User & Account Management](#1-user--account-management)
2. [File Permissions, Special Bits & ACL](#2-file-permissions-special-bits--acl)
3. [PAM & Authentication](#3-pam--authentication)
4. [Filesystem & Storage (LVM, Swap, fstab)](#4-filesystem--storage-lvm-swap-fstab)
5. [Boot Process & Kernel](#5-boot-process--kernel)
6. [Networking & System Utilities](#6-networking--system-utilities)
7. [Package & File Utilities](#7-package--file-utilities)

---

## 1. User & Account Management

---

### Q1. How do you set a user's password to never expire?

```bash
chage -M -1 <username>
```

**Why this is correct:**  
`chage` manages password aging. The `-M` flag sets the maximum number of days a password remains valid. Setting it to `-1` disables this limit entirely, so the password never expires.

| Flag | Meaning |
|------|---------|
| `-M` | Maximum password validity days |
| `-E` | Account expiration date |
| `-I` | Inactive days after password expires |

---

### Q2. How do you set an account to never expire?

```bash
chage -E -1 <username>
```

**Why this is correct:**  
`-E` controls the account expiration date. A value of `-1` means no expiration date is set — the account stays active indefinitely.

---

### Q3. How do you disable password aging entirely for a user?

```bash
chage -M -1 -E -1 <username>
```

**Why this is correct:**  
Combining `-M -1` (password never expires) and `-E -1` (account never expires) disables all aging controls for that user.

**For global/system-wide defaults (new users only):**

```bash
# Edit /etc/login.defs
PASS_MAX_DAYS  -1
```

> ⚠️ `/etc/login.defs` only affects **newly created** users, not existing ones.

---

### Q4. Which command is used to change password control policies?

```bash
chage
```

**Why this is correct:**  
`chage` (change age) is the dedicated tool for viewing and modifying password aging policies on a per-user basis.

---

### Q5. Why can't `/etc/passwd` and `/etc/shadow` be merged?

**Answer:**

| File | Contains |
|------|----------|
| `/etc/passwd` | Username, UID, GID, home dir, shell — **world-readable** |
| `/etc/shadow` | Encrypted password hashes — **root-only access** |

`/etc/passwd` is shared with applications (e.g., NFS, LDAP lookups) and is readable by all users. Merging the two would expose encrypted password hashes to every user and application, which is a severe security risk.

---

### Q6. What happens if `/etc/shadow` permissions are changed?

**Correct permissions:**

```bash
chmod 000 /etc/shadow      # or 400
chown root:root /etc/shadow
```

If permissions are too open or too restrictive, user authentication breaks with errors like:

```
Authentication failure
Login incorrect
su: Authentication failure
```

**Correct permission on RHEL:**

```
----------. 1 root root /etc/shadow   (000 — PAM reads it via privileged process)
```

> Note: Some distributions use `000`, others `400`. The point is only root or a privileged PAM process should ever read this file.

---

### Q28. What is `/etc/login.defs` used for?

Defines **system-wide defaults** for new user creation and password policies.

```bash
PASS_MAX_DAYS   90        # Max password age
PASS_MIN_DAYS   1         # Minimum days between password changes
PASS_WARN_AGE   7         # Warn user X days before expiry
PASS_MIN_LEN    8         # Minimum password length
CREATE_HOME     yes       # Create home dir on useradd
UID_MIN         1000      # Minimum UID for regular users
UID_MAX         60000     # Maximum UID for regular users
```

**Why this matters in interviews:** Distinguish between `/etc/login.defs` (defaults for new users) vs `chage` (per-user control).

---

### Q29. What happens if `/etc/passwd` is deleted?

Linux cannot map usernames to UIDs → authentication and account lookups break system-wide.

**Recovery steps:**

```bash
# Linux auto-maintains a backup at /etc/passwd-
cp /etc/passwd- /etc/passwd
```

**If system is unbootable (rd.break method):**

```bash
# 1. At GRUB, press 'e', add 'rd.break' to the linux line → Ctrl+X to boot
# 2. Remount sysroot as read-write
mount -o remount,rw /sysroot
chroot /sysroot

# 3. Restore from backup
cp -p /etc/passwd- /etc/passwd

# 4. Fix SELinux context
touch /.autorelabel

# 5. Exit and reboot
exit; exit
```

**Prevention:**

```bash
chattr +i /etc/passwd    # Make immutable — even root can't delete
```

---

### Q30. How do you lock a user account?

```bash
passwd -l <username>     # Lock
passwd -u <username>     # Unlock
```

**How to identify a locked account:**

```bash
grep <username> /etc/shadow
# A '!' or '!!' before the hash = locked
rahul:!!$6$qtN3...:...
```

---

### Q31. How do you prevent a user from getting a shell?

```bash
usermod -s /sbin/nologin <username>
# OR
usermod -s /bin/false <username>
```

| Shell | Behavior |
|-------|----------|
| `/sbin/nologin` | Shows "This account is currently not available" message |
| `/bin/false` | Immediately terminates the session silently |

---

### Q32. Difference between `useradd` and `adduser`

| `useradd` | `adduser` |
|-----------|-----------|
| Low-level native binary | Higher-level interactive wrapper script |
| Requires manual flags | Prompts for info interactively |
| Available on all Linux distros | May not be present on all systems |

```bash
# useradd example
useradd -m -s /bin/bash devuser
echo "Password123" | passwd --stdin devuser
```

---

### Q33. What is `/etc/skel`?

A **template directory** — files inside it are automatically copied to every new user's home directory at creation time.

```bash
# Add a custom .bashrc or welcome file for all new users:
cp custom_bashrc /etc/skel/.bashrc
```

---

### Q35. How do you check a user's last login?

```bash
last -u <username>           # Login history from /var/log/wtmp
lastlog -u <username>        # Last login per user
grep <username> /var/log/secure   # Failed attempts / auth events
```

---

### Q40. Difference between SGID on a File vs SGID on a Directory

| Context | Behavior |
|---------|----------|
| **SGID on a File** | The file executes with the **group privileges** of the file's owning group |
| **SGID on a Directory** | New files/dirs created inside **inherit the parent directory's group** |

---

### Q41. Scenario: Group permissions not inherited in a directory. Why?

**Cause:** SGID is not set on the directory.

```bash
chmod g+s /shared/dir    # Set SGID on directory
ls -ld /shared/dir       # Should show 's' in group execute position: drwxrwsr-x
```

---

### Q42. What is `/etc/nologin`?

A file that, when present, **prevents all non-root users from logging in** — used during maintenance windows.

```bash
# Create with a message
echo "System under maintenance. Try again later." > /etc/nologin

# Remove to restore logins
rm /etc/nologin
```

---

### Q44. Primary Group vs Secondary Group

| Group Type | Purpose |
|------------|---------|
| **Primary** | Default group assigned to new files created by the user |
| **Secondary** | Additional groups granting access to shared resources |

```bash
usermod -aG appgroup devuser1    # Add to secondary group (a = append, G = secondary)
usermod -g newprimary devuser1   # Change primary group (g = primary)
```

---

### Q45. Which file stores group information?

```bash
/etc/group
```

```bash
groupadd developers             # Create group
groupdel developers             # Delete group
usermod -aG developers user1    # Add user to group
getent group developers         # View group info
```

---

### Q46. Difference between `su` and `su -`

| Command | Behavior |
|---------|----------|
| `su username` | Switches user but **keeps the current environment** (PATH, PWD, etc.) |
| `su - username` | Switches user **and loads the full login environment** (fresh shell) |

> Best practice: Always use `su -` to avoid environment pollution.

---

### Q49. What is `/etc/security/limits.conf`?

Sets **resource limits** per user or group, enforced by PAM.

```bash
oracle    soft    nofile    1024      # Soft limit (advisory, user can raise up to hard)
oracle    hard    nofile    65536     # Hard limit (ceiling — cannot exceed)
```

```bash
ulimit -a    # View current limits for the session
```

---

### Q50. How do you check open files?

```bash
lsof                          # All open files system-wide
lsof -u <username>            # Open files by user
lsof +d /mount/point          # Open files on a specific mount
```

---

---

## 2. File Permissions, Special Bits & ACL

---

### Q7. What is an inode?

An **inode (index node)** is a data structure used by the Linux filesystem to store file metadata.

**An inode stores:**

- File permissions (rwx)
- Ownership (UID and GID)
- File size
- Timestamps: atime (access), mtime (modify), ctime (change)
- Number of hard links
- Pointers to data blocks (where actual file data lives)

> **Key point:** The inode does NOT store the filename. The filename is stored in the directory entry.

```bash
ls -i filename    # Show inode number
df -i             # Show inode usage per filesystem
```

---

### Q8. Disk shows free space but file creation fails — why?

Even when `df -h` shows free space, file creation can fail due to:

| Cause | Check |
|-------|-------|
| **Inode exhaustion** | `df -i` |
| Read-only filesystem | `mount | grep ro` |
| Permission / ACL issue | `ls -la`, `getfacl` |
| SELinux restriction | `ausearch -m avc` or `dmesg | grep denied` |
| Filesystem corruption | `dmesg | grep EXT4` or `xfs_repair` |

> **Most common in production:** inode exhaustion from millions of small files (e.g., mail queues, temp files). Fix by removing excessive small files.

---

### Q9. How do you find a file by inode number?

```bash
find / -inum <inode_number>
ls -li                          # List files with their inode numbers
```

---

### Q10. Difference between Hard Link and Soft Link

| | Hard Link | Soft Link (Symlink) |
|-|-----------|---------------------|
| Points to | Same inode directly | A path that points to the original file |
| Cross-filesystem | ❌ No | ✅ Yes |
| Works if original deleted | ✅ Yes (data intact) | ❌ No (dangling link) |
| Can link directories | ❌ No | ✅ Yes |

```bash
ln /file /hardlink          # Hard link
ln -s /source /symlink      # Soft link
```

---

### Q11. Can you create a soft link across partitions?

**Yes.** A symlink stores only the **path**, not the inode number, so it works across different filesystems and partitions.

```bash
ln -s /source/path/file /destination/path/linkname
```

---

### Q12. What is the sticky bit?

A special permission on a **directory** that ensures only the **file owner, directory owner, or root** can delete or rename files inside it — even if others have write permission on the directory.

```bash
chmod +t /tmp              # Set sticky bit
chmod 1777 /shared/dir     # Numeric form

ls -ld /tmp                # Shows 't' at end: drwxrwxrwt
```

| Symbol | Meaning |
|--------|---------|
| `t` | Sticky bit + execute permission set |
| `T` | Sticky bit set, execute permission NOT set |

> **Classic example:** `/tmp` — all users can write, but only the file owner can delete their own files.

---

### Q13. What is SUID and SGID?

| Special Bit | Meaning | Numeric |
|-------------|---------|---------|
| SUID | File runs with the **owner's** privileges | 4 |
| SGID | File runs with the **group's** privileges | 2 |
| Sticky | Only owner can delete in a directory | 1 |

```bash
# ✅ CORRECT COMMANDS:
chmod u+s /file           # Set SUID
chmod g+s /file           # Set SGID    ← correct flag is g+s, NOT +g
chmod +t /directory       # Set Sticky Bit

# Numeric form:
chmod 4755 /file          # SUID
chmod 2755 /file          # SGID
chmod 1777 /directory     # Sticky
```

> ⚠️ **Common mistake:** `chmod +g` does NOT set SGID. The correct command is `chmod g+s`.

**Real-world examples:**

```bash
ls -l /bin/passwd         # Has SUID: -rwsr-xr-x (owned by root)
ls -ld /tmp               # Has sticky: drwxrwxrwt
```

---

### Q14. User can access files but cannot delete them — why?

In Linux, **file deletion is controlled by the parent directory's write permission**, not the file's own permission.

Possible causes:

1. Missing write (`w`) permission on the parent directory
2. Sticky bit set on the directory (and user doesn't own the file)
3. File has an immutable attribute (`+i`)

```bash
lsattr filename           # Check for immutable flag (shows '----i----')
chattr -i filename        # Remove immutable attribute
chattr +i filename        # Add immutable attribute
```

---

### Q14b. What is ACL?

**ACL (Access Control List)** provides fine-grained permissions for specific users/groups beyond the standard owner/group/others model.

**Why needed:** Standard Linux permissions only allow three permission sets. ACL lets you grant different access levels to multiple specific users without changing ownership.

```bash
getfacl filename                        # View ACL
setfacl -m u:rahul:rw testfile          # Grant user 'rahul' read-write
setfacl -x u:username filename          # Remove ACL for a user
setfacl -b filename                     # Remove ALL ACLs from file
```

---

### Q16. Only two users need access to a file — what do you do?

Use **ACL** instead of modifying group membership or ownership.

```bash
setfacl -m u:user1:rw /path/to/file
setfacl -m u:user2:r  /path/to/file
getfacl /path/to/file     # Verify
```

---

### Q17. How do you list only directories using `find`?

```bash
find /path -type d                          # All directories
find / -type d -maxdepth 1 -exec ls -ld {} \;   # Top-level dirs with details
find /path -type d ! -name "backup"         # Exclude directory named "backup"
```

| `-type` value | Meaning |
|---------------|---------|
| `d` | Directory |
| `f` | Regular file |
| `l` | Symbolic link |

---

### Q18. What does permission 4, 2, 1 mean?

| Value | Permission |
|-------|-----------|
| 4 | Read (`r`) |
| 2 | Write (`w`) |
| 1 | Execute (`x`) |

**Example:** `chmod 754` = owner: rwx (7), group: r-x (5), others: r-- (4)

---

### Q19. Scenario: "Permission Denied" but owner is correct — why?

Root causes to check in order:

1. **File permission** — `ls -la file`
2. **Parent directory permission** — `ls -ld /parent/`
3. **ACL** — `getfacl file`
4. **SELinux** — `ls -Z file`, `ausearch -m avc`
5. **Mount options** — `mount | grep /mountpoint`
6. **NFS root squash** — UID mismatch between client and server

```bash
# NFS root squash issue:
# User owns file locally (UID 1001) but NFS server maps it to UID 1002 → denied
id username        # Check UID
showmount -e <server>
```

---

### Q20. How do you delete command history for a user?

```bash
history -c            # Clear history in current session (in-memory)
rm -f ~/.bash_history # Delete the saved history file
```

---

### Q26. What is umask?

**umask** defines the default permissions subtracted when creating new files/directories.

| Object | Starting permissions | Umask (022) | Final permissions |
|--------|---------------------|-------------|-------------------|
| File | 666 | 022 | 644 |
| Directory | 777 | 022 | 755 |

```bash
umask            # View current umask
umask 027        # Set new umask (group no-write, others no-access)
```

---

### Q36. What is the risk with SUID?

> ⚠️ **Original answer was misleading — corrected below.**

SUID causes a file to **run with the file owner's privileges**, not the executing user's privileges. If SUID is set on a file owned by root, **any user who executes it gets root-level privileges for that process** — no password required.

```bash
# Example of risk:
chmod u+s /bin/bash    # ← DANGEROUS: gives anyone a root shell

# Find all SUID files:
find / -perm -4000 -type f 2>/dev/null

# Remove SUID from a file:
chmod u-s /opt/scripts/backup.sh
```

> **Key correction:** There is no password involved. The privilege escalation is automatic based on the file's SUID bit.

---

### Q39. How do you find SUID files?

```bash
find / -perm -4000 -type f 2>/dev/null     # SUID files
find / -perm -2000 -type f 2>/dev/null     # SGID files
find / -perm -6000 -type f 2>/dev/null     # Both SUID and SGID
```

---

---

## 3. PAM & Authentication

---

### Q21. How do you disable root SSH login?

```bash
# Edit /etc/ssh/sshd_config:
PermitRootLogin no

# Restart the service:
systemctl restart sshd
```

---

### Q22. What are sudoers aliases?

Aliases in `/etc/sudoers` are grouping mechanisms to avoid repetition when granting permissions to multiple users and commands.

```bash
# Edit safely with: visudo

User_Alias   ADMINS  = rahul, rohit, rk, yash, abhijeet
Cmnd_Alias   PKG     = /bin/yum, /bin/rpm

ADMINS  ALL=(ALL)  PKG
```

---

### Q43. How do you disable login for a specific user?

```bash
usermod -s /sbin/nologin <username>
usermod -s /bin/false <username>
```

---

### Q51. What is PAM?

**PAM (Pluggable Authentication Modules)** is a Linux framework that centralizes authentication, authorization, password policy enforcement, and session management — without modifying individual applications.

**Applications using PAM:** SSH, console login, sudo, FTP, graphical login (gdm), su

**Key config files:**

```bash
/etc/pam.d/sshd
/etc/pam.d/login
/etc/pam.d/sudo
/etc/pam.d/system-auth
```

---

### Q54. Scenario: A user cannot SSH or log in to the system

**Step-by-step diagnostic:**

```bash
# 1. Check if account is locked
passwd -S <username>
faillock --user <username>        # RHEL 8/9
pam_tally2 -u <username>         # RHEL 6/7

# Reset lock:
faillock --user <username> --reset

# 2. Check password/account expiry
chage -l <username>
chage -M 90 <username>           # Fix expired password
chage -E -1 <username>           # Fix expired account

# 3. Check PAM rules
cat /etc/pam.d/sshd
cat /etc/pam.d/system-auth

# 4. Check SSH config
grep -i "denyusers\|allowusers\|passwordauth" /etc/ssh/sshd_config

# 5. Check user shell
grep <username> /etc/passwd      # nologin or false?

# 6. Check SELinux
ausearch -m avc | grep sshd

# 7. Check resource limits
cat /etc/security/limits.conf

# 8. Check auth log
tail -50 /var/log/secure
```

---

---

## 4. Filesystem & Storage (LVM, Swap, fstab)

---

### Q72. Filesystem Comparison

| Filesystem | Journaling | Best for |
|------------|-----------|---------|
| ext3 | ✅ Yes | Stable, older systems |
| ext4 | ✅ Yes | Large files, general use |
| xfs | ✅ Yes | High performance — **default in RHEL 7+** |

---

### Q73. Difference between `du` and `df`

| Command | Shows |
|---------|-------|
| `df` | Filesystem-level usage (total, used, available per mount) |
| `du` | Disk usage by file or directory |

```bash
df -h                      # Human-readable filesystem usage
du -sh /var/log            # Size of a specific directory
```

---

### Q74. Scenario: `df` shows free space but `du` shows full

**Cause:** A file was deleted while still held open by a running process. The disk blocks are not released until the process closes the file handle.

```bash
lsof | grep -i deleted     # Find deleted-but-open files
lsof +L1                   # Show files with link count < 1 (deleted but open)

# Fix: restart the offending service, OR truncate:
> /proc/<PID>/fd/<FD>
```

---

### Q75. What is LVM?

```
Physical Disk → PV (Physical Volume) → VG (Volume Group) → LV (Logical Volume) → Mount Point
```

---

### Q76. Where is LVM metadata stored?

```bash
/etc/lvm/backup/
```

---

### Q77. How do you create a filesystem from scratch?

```bash
# 1. Add disk and rescan
echo "- - -" > /sys/class/scsi_host/host0/scan

# 2. Create Physical Volume
pvcreate /dev/sdb

# 3. Create Volume Group
vgcreate myvg /dev/sdb

# 4. Create Logical Volume
lvcreate -L 10G -n mylv myvg

# 5. Format
mkfs.xfs /dev/myvg/mylv
# OR
mkfs.ext4 /dev/myvg/mylv

# 6. Add fstab entry and mount
echo '/dev/myvg/mylv /mnt/data xfs defaults 0 0' >> /etc/fstab
mount -a
```

---

### Q78. Explain `/etc/fstab` entry

```bash
/dev/mapper/rhel-root   /          xfs     defaults        0  0
#  Device              MountPt     FSType  Options       dump fsck
```

| Field | Meaning |
|-------|---------|
| 1st `0` | `dump` — 0 = do not back up |
| 2nd `0` | `fsck` — 0 = do not check filesystem at boot |

---

### Q79. Scenario: Server not booting due to bad fstab entry

```bash
# Boot into rescue mode → edit /etc/fstab
# Comment out the bad entry:
#/dev/sdb1  /data  xfs  defaults  0 0

# Reboot
```

---

### Q80. How do you extend a filesystem online?

```bash
# Extend the LV
lvextend -L +10G /dev/vg/lv

# Grow the filesystem (online, no unmount needed):
xfs_growfs /mountpoint          # For XFS
resize2fs /dev/vg/lv            # For ext4
```

---

### Q81. ❌ CORRECTED — Can you shrink an XFS filesystem?

> ⚠️ **Original answer ("yes") is WRONG.**

**XFS does NOT support shrinking.** It can only be grown (`xfs_growfs`). Attempting to shrink an XFS filesystem is not possible with standard tools.

**If you need to reduce space:**

1. Back up data from the XFS filesystem
2. Unmount and destroy it
3. Recreate the LV at the smaller size
4. Reformat as XFS and restore data

---

### Q82. Can you reduce an ext4 filesystem?

**Yes — but it must be done offline (unmounted).**

```bash
# 1. Unmount
umount /dev/sda2

# 2. Check filesystem integrity
e2fsck -f /dev/sda2

# 3. Resize filesystem to new (smaller) size
resize2fs /dev/sda2 20G

# 4. Reduce the LV (must be ≤ new filesystem size)
lvreduce -L 20G /dev/mapper/vgname-lvname

# 5. Remount and verify
mount /dev/mapper/vgname-lvname /mountpoint
df -h
```

> ⚠️ **Cannot be done online.** Filesystem must be unmounted first.

---

### Q83. What is swap? How do you create it?

Swap is **disk-backed virtual memory** used when RAM is exhausted.

```bash
# Create swap on an LV:
lvcreate -L 4G -n swap myvg
mkswap /dev/myvg/swap
swapon /dev/myvg/swap
swapon --show

# Add to fstab for persistence:
echo '/dev/myvg/swap none swap sw 0 0' >> /etc/fstab

# To expand existing swap:
swapoff /dev/myvg/swap
lvextend -L +2G /dev/myvg/swap
mkswap /dev/myvg/swap
swapon /dev/myvg/swap
```

> Can a server run without swap? **Yes** — especially on modern systems with sufficient RAM.

---

### Q84. You cannot unmount a filesystem — why and how to fix?

**Causes:** Open files or processes using that mount.

```bash
lsof +d /mountpoint        # Files open on that mount
fuser -m /mountpoint       # Processes using that mount

# Force unmount (lazy unmount — use with caution):
umount -l /mountpoint
```

---

### Q85. What is a read-only filesystem? How to fix it?

A filesystem mounted with the `ro` option (often due to errors).

```bash
# Fix:
umount /mountpoint
fsck /dev/sdXn             # Check and repair
mount /mountpoint          # Remount (rw by default if fstab says so)

# Emergency remount as rw (temporary):
mount -o remount,rw /mountpoint
```

---

### Q87. Why do we use UUID in `/etc/fstab`?

Device names like `/dev/sda1` can **change** after:

- Adding a new disk
- Attaching SAN LUNs
- Disk order changes on reboot
- VMware virtual disk re-numbering

UUIDs are **unique, persistent identifiers** that don't change regardless of device naming.

```bash
blkid                      # Show UUID for all block devices
blkid /dev/sdb1            # UUID for a specific device
```

---

### Q88. How do you find a UUID?

```bash
blkid
```

---

### Q89. What is a bind mount?

Mounting a directory to an additional location **without copying data** — both paths point to the same filesystem location.

```bash
mount --bind /test1 /test2
```

---

---

## 5. Boot Process & Kernel

---

### Q55. What is the Linux boot process?

```
Power On → BIOS/UEFI → Bootloader (GRUB2) → Kernel Initialization → initramfs → init/systemd → Login
```

---

### Q56. What is a bootloader? Which is used in RHEL 7/8/9?

A bootloader loads the Linux kernel into memory and hands over control.

**RHEL 7/8/9 uses: GRUB2**

---

### Q57. How do you regenerate GRUB config?

```bash
grub2-mkconfig -o /boot/grub2/grub.cfg        # BIOS systems
grub2-mkconfig -o /boot/efi/EFI/redhat/grub.cfg   # UEFI systems
```

---

### Q58. What is a kernel panic? What causes it?

The kernel encounters a fatal error it cannot recover from.

**Common causes:**

- Corrupted initramfs
- Missing storage/disk driver
- Wrong root UUID in GRUB
- Hardware failure

**Fix corrupted initramfs:**

```bash
dracut -f                  # Rebuild initramfs for current kernel
dracut -f /boot/initramfs-$(uname -r).img $(uname -r)   # Explicit
```

---

### Q59. Runlevel to systemd target mapping

| Runlevel | systemd Target | Description |
|----------|---------------|-------------|
| 0 | `poweroff.target` | Shutdown |
| 1 | `rescue.target` | Single-user / rescue |
| 3 | `multi-user.target` | Multi-user, no GUI |
| 5 | `graphical.target` | Multi-user with GUI |
| 6 | `reboot.target` | Reboot |

---

### Q60. Scenario: Server rebooting continuously

```bash
# Boot into rescue mode
# Fix default target:
systemctl set-default multi-user.target
```

---

### Q61. What is the kernel?

The **core of the OS** — manages:

- CPU scheduling
- Memory management
- Device drivers
- System calls interface

---

### Q62. Scenario: New kernel installed but old one boots

```bash
grubby --default-kernel                              # Check current default
grubby --set-default /boot/vmlinuz-<new-version>    # Set new kernel as default
```

---

### Q63/64. How to check boot logs

```bash
journalctl -b          # Current boot logs
journalctl -b -1       # Previous boot logs
journalctl -b -2       # Two boots ago
```

---

### Q65. How to find out who rebooted the server?

```bash
last reboot                                      # Reboot history
last -x | grep reboot

journalctl -xe | grep -E "shutdown|reboot"

grep 'COMMAND=/sbin/reboot\|COMMAND=/sbin/shutdown' /var/log/secure

# If auditd is enabled:
ausearch -x reboot
ausearch -x shutdown
```

---

### Q68. How do you blacklist a kernel module?

```bash
# Create blacklist file:
echo "blacklist usb_storage" > /etc/modprobe.d/blacklist-usb.conf

# For stronger blocking (prevents auto-load):
echo "install usb_storage /bin/false" >> /etc/modprobe.d/blacklist-usb.conf

# Rebuild initramfs so it takes effect at boot:
dracut -f

# Verify after reboot:
lsmod | grep usb_storage
```

---

### Q69. Scenario: Disk not detected after reboot

```bash
dmesg | grep -i scsi      # Check kernel messages

# Rescan SCSI bus:
echo "- - -" > /sys/class/scsi_host/host0/scan
```

---

### Q70. How do you check system architecture?

```bash
uname -m       # e.g., x86_64
arch           # Same result
```

---

### Q71. When should you regenerate initramfs?

After:

- Kernel update
- Storage driver change
- LVM configuration change
- Adding a new disk controller

```bash
dracut -f
```

---

---

## 6. Networking & System Utilities

---

### Q90. How do you check the kernel routing table?

```bash
ip route list          # Modern (preferred)
route -n               # Legacy
netstat -rnv           # Legacy with verbose
```

---

### Q91. How do you list open ports?

```bash
netstat -tunlp         # TCP/UDP listening ports with process
ss -tunlp              # Modern replacement for netstat
```

---

### Q93. What is rsync?

An **incremental file synchronization tool** — only transfers changed blocks.

```bash
rsync -avz /src/ /dest/            # Local sync
rsync -avz /src/ user@host:/dest/  # Remote sync over SSH
```

| Flag | Meaning |
|------|---------|
| `-a` | Archive mode (preserves permissions, timestamps, symlinks) |
| `-v` | Verbose |
| `-z` | Compress during transfer |

---

---

## 7. Package & File Utilities

---

### Q92. How do you check which package owns a command?

```bash
rpm -qf /path/to/command

# Example:
rpm -qf /bin/bash
```

---

### Q94. How do you extract a single file from a tar archive?

```bash
tar -xvf archive.tar filename
tar -xvf archive.tar.gz path/to/specific/file

# List contents first:
tar -tvf archive.tar
```

---

---

## Quick Reference — Key Files

| File | Purpose |
|------|---------|
| `/etc/passwd` | User account info (world-readable) |
| `/etc/shadow` | Encrypted passwords (root-only) |
| `/etc/group` | Group membership |
| `/etc/login.defs` | System-wide defaults for new users |
| `/etc/skel` | Template files for new users |
| `/etc/pam.d/` | PAM authentication config |
| `/etc/ssh/sshd_config` | SSH daemon configuration |
| `/etc/fstab` | Filesystem mount table |
| `/etc/sudoers` | sudo access rules (edit with `visudo`) |
| `/etc/security/limits.conf` | Resource limits per user/group |
| `/etc/nologin` | Blocks non-root logins when present |
| `/etc/lvm/backup/` | LVM metadata backups |
| `/var/log/secure` | Authentication and sudo logs |

---

*Last reviewed: 2025 | RHEL 7/8/9 focused*
