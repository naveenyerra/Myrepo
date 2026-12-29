# 🐧 Linux Admin Tricks & Interesting Commands

> A complete guide to Linux login messages, shell customization, auditing, and productivity tricks for system administrators.

---

## 📋 Table of Contents

1. [Login & Message Files](#1-login--message-files)
2. [Custom Shell Prompt (PS1)](#2-custom-shell-prompt-ps1)
3. [PROMPT_COMMAND – After Every Command](#3-prompt_command--after-every-command)
4. [History Tricks](#4-history-tricks)
5. [Variable Protection with readonly](#5-variable-protection-with-readonly)
6. [trap – Handle Signals & Exit Events](#6-trap--handle-signals--exit-events)
7. [script – Record Terminal Sessions](#7-script--record-terminal-sessions)
8. [wall – Broadcast Messages to All Users](#8-wall--broadcast-messages-to-all-users)
9. [at – Schedule One-Time Commands](#9-at--schedule-one-time-commands)
10. [watch – Repeat Commands Automatically](#10-watch--repeat-commands-automatically)
11. [alias – Shortcuts & Safety Warnings](#11-alias--shortcuts--safety-warnings)
12. [fortune + cowsay – Fun Login Messages](#12-fortune--cowsay--fun-login-messages)
13. [Making Changes Permanent](#13-making-changes-permanent)
14. [Quick Reference Table](#14-quick-reference-table)

---

## 1. Login & Message Files

### 📄 `/etc/issue` – Message Before Login

Displayed on the terminal **before** the username/password prompt. Visible on local TTY logins.

**Steps:**
```bash
# Step 1: Edit the file
sudo vi /etc/issue

# Step 2: Add your message
#############################
Welcome to the Red Hat Server
#############################

# Step 3: Save and exit (:wq)
```

**To show it over SSH as well:**
```bash
# Step 1: Edit SSH config
sudo vi /etc/ssh/sshd_config

# Step 2: Add or update this line
Banner /etc/issue

# Step 3: Restart SSH
sudo systemctl restart sshd
```

---

### 📄 `/etc/motd` – Message After Login (Message of the Day)

Displayed **after** a successful login, before the shell prompt appears.

**Steps:**
```bash
# Step 1: Edit the file
sudo vi /etc/motd

# Step 2: Add your message
================================================
  Reminder: Take DB backup daily!
  Do NOT run rm -rf without double checking!
================================================

# Step 3: Save and exit (:wq)
# No restart needed — works immediately on next login
```

---

### 📄 `/etc/issue.net` – SSH Pre-Login Banner

Similar to `/etc/issue` but specifically used for SSH connections.

**Steps:**
```bash
# Step 1: Add your warning message
sudo vi /etc/issue.net

# Step 2: Add message
!! Unauthorized access is strictly prohibited !!
All sessions are monitored and recorded.

# Step 3: Link it in SSH config
sudo vi /etc/ssh/sshd_config
# Add:
Banner /etc/issue.net

# Step 4: Restart SSH
sudo systemctl restart sshd
```

---

## 2. Custom Shell Prompt (PS1)

`PS1` controls how your shell prompt looks. You can add colors, username, hostname, time, and more.

### 🟢 Colorful Prompt with Username, Hostname, Path

```bash
# Step 1: Open bashrc
sudo vi /etc/bashrc          # For all users
# OR
vi ~/.bashrc                 # For current user only

# Step 2: Add at the bottom
export PS1='\[\e[1;32m\]\u@\h\[\e[0m\]:\[\e[1;34m\]\w\[\e[0m\]\$ '

# Step 3: Apply changes
source /etc/bashrc
```

**Result:**
```
john@prod-server:/var/log$
```

---

### 🕐 Prompt with Timestamp

```bash
export PS1='[\t] \u@\h:\w\$ '
```

**Result:**
```
[14:23:01] root@server:/home$
```

---

### 🔴 Production Warning in Prompt (Red Color)

```bash
export PS1='\[\e[1;31m\][PRODUCTION]\[\e[0m\] \u@\h:\w\$ '
```

**Result:**
```
[PRODUCTION] root@prod-server:/home$
```

---

### 🎨 Color Code Reference

| Color | Code |
|-------|------|
| Red | `\e[1;31m` |
| Green | `\e[1;32m` |
| Yellow | `\e[1;33m` |
| Blue | `\e[1;34m` |
| Magenta | `\e[1;35m` |
| Cyan | `\e[1;36m` |
| Reset | `\e[0m` |

---

## 3. PROMPT_COMMAND – After Every Command

`PROMPT_COMMAND` is a special bash variable. Whatever command you put in it **runs automatically after every command** you execute.

### ⚠️ Production Warning After Every Command (Red)

```bash
# Step 1: Open bashrc
sudo vi /etc/bashrc

# Step 2: Add at the bottom
export PROMPT_COMMAND='echo -e "\e[1;31m⚠️  WARNING: You are in PRODUCTION! Be careful while running any command.\e[0m"'

# Step 3: Apply
source /etc/bashrc
```

**Result:**
```
$ ls
file1  file2  file3
⚠️  WARNING: You are in PRODUCTION! Be careful while running any command.
$
```

---

### ✅ Show Exit Status of Last Command

```bash
export PROMPT_COMMAND='echo "Last command exit status: $?"'
```

**Result:**
```
$ ls /wrongpath
ls: cannot access '/wrongpath': No such file or directory
Last command exit status: 2
$
```

---

### 📝 Log Every Command with Timestamp

```bash
export PROMPT_COMMAND='history 1 | sed "s/^[ ]*[0-9]*[ ]*//" >> /var/log/cmd_audit.log'
```

Every command gets logged to `/var/log/cmd_audit.log` automatically.

---

### 💾 Show Disk Usage After Every Command

```bash
export PROMPT_COMMAND='echo -e "\e[1;33mDisk Usage: $(df -h / | awk '\''NR==2{print $5}'\'' ) used on /\e[0m"'
```

**Result:**
```
$ mkdir test
Disk Usage: 43% used on /
$
```

---

## 4. History Tricks

### 🕐 HISTTIMEFORMAT – Add Timestamps to History

```bash
# Step 1: Add to /etc/bashrc or ~/.bashrc
export HISTTIMEFORMAT="%d/%m/%Y %H:%M:%S "

# Step 2: Apply
source /etc/bashrc

# Step 3: View history with timestamps
history
```

**Result:**
```
  101  12/04/2025 10:22:01  ls -la
  102  12/04/2025 10:22:45  df -h
  103  12/04/2025 10:23:10  systemctl restart nginx
```

---

### 🚫 HISTIGNORE – Hide Sensitive Commands from History

```bash
# Add to /etc/bashrc or ~/.bashrc
export HISTIGNORE="passwd*:su*:ssh*:*token*:*secret*:*password*"
```

Any command matching these patterns will **not** be saved in history — good for security.

---

### 📏 HISTSIZE & HISTFILESIZE – Increase History Limit

```bash
export HISTSIZE=10000         # Number of commands kept in memory
export HISTFILESIZE=20000     # Number of commands kept in the history file
```

---

### 🔁 HISTCONTROL – Avoid Duplicate Entries

```bash
export HISTCONTROL=ignoredups    # Ignore duplicate consecutive commands
# OR
export HISTCONTROL=ignoreboth    # Ignore duplicates + commands starting with space
```

---

## 5. Variable Protection with `readonly`

Prevent critical variables from being accidentally changed or overridden.

```bash
# Step 1: Set a variable as readonly
readonly ENV="production"
readonly DB_HOST="db.prod.internal"

# Step 2: Try to change it — it will fail
ENV="dev"
# Output: bash: ENV: readonly variable
```

**Useful in scripts to lock environment names:**
```bash
#!/bin/bash
readonly ENVIRONMENT="production"
echo "Running on: $ENVIRONMENT"
```

---

## 6. `trap` – Handle Signals & Exit Events

`trap` lets you **catch events** like logout, Ctrl+C, or script exit and run a command in response.

### 📢 Show Message When User Logs Out

```bash
# Add to ~/.bashrc
trap 'echo "⚠️  Session ended by $USER at $(date)" | tee -a /var/log/session_audit.log' EXIT
```

---

### 🛑 Catch Ctrl+C and Warn Instead of Quitting

```bash
trap 'echo "Use the exit command to quit the session!"' INT
```

---

### 🧹 Cleanup Temp Files on Script Exit

```bash
#!/bin/bash
TMPFILE=$(mktemp)
trap 'rm -f $TMPFILE; echo "Cleaned up temp files."' EXIT

echo "Working with $TMPFILE"
# ... rest of script
```

---

## 7. `script` – Record Terminal Sessions

Records **everything** in your terminal — every command typed and every output shown. Great for auditing.

### ▶️ Start Recording

```bash
script /var/log/session_$(whoami)_$(date +%F_%H-%M).log
```

### ⏹️ Stop Recording

```bash
exit
```

### 📂 View the Recording

```bash
cat /var/log/session_john_2025-04-12_14-30.log
```

### 🔄 Auto-Record Every SSH Session (For All Users)

```bash
# Add to /etc/bashrc
if [ -z "$SCRIPT_STARTED" ]; then
    export SCRIPT_STARTED=1
    script -q -f /var/log/sessions/$(whoami)_$(date +%F_%T).log
fi
```

---

## 8. `wall` – Broadcast Messages to All Users

Sends a message instantly to **all logged-in users** on the server.

```bash
# Basic usage
wall "Server will reboot in 10 minutes. Please save your work!"
```

**All logged-in users will see:**
```
Broadcast message from root (pts/0) (Fri Apr 12 14:00:01 2025):

Server will reboot in 10 minutes. Please save your work!
```

```bash
# Send from a file
wall < /etc/maintenance_notice.txt
```

---

## 9. `at` – Schedule One-Time Commands

Schedule a command to run **once** at a specific time in the future.

```bash
# Step 1: Install at (if not present)
sudo yum install at -y
sudo systemctl enable --now atd

# Step 2: Schedule a wall message 10 minutes from now
echo "wall 'Rebooting the server now!'" | at now + 10 minutes

# Step 3: Schedule a reboot at a specific time
echo "reboot" | at 23:00

# Step 4: View scheduled jobs
atq

# Step 5: Cancel a scheduled job (e.g., job number 3)
atrm 3
```

---

## 10. `watch` – Repeat Commands Automatically

Runs a command repeatedly at a set interval and shows the output live.

```bash
# Disk usage — refresh every 2 seconds
watch -n 2 "df -h"

# Who is logged in — refresh every 1 second
watch -n 1 "who"

# Monitor a log file
watch -n 3 "tail -20 /var/log/messages"

# Highlight changes (new data shown in bold)
watch -d -n 2 "netstat -an | grep ESTABLISHED"
```

**Tip:** Press `Ctrl+C` to stop `watch`.

---

## 11. `alias` – Shortcuts & Safety Warnings

Create shortcuts for long commands or add safety warnings to dangerous ones.

```bash
# Step 1: Open bashrc
sudo vi /etc/bashrc

# Step 2: Add aliases
# Safety warnings
alias rm='echo "⚠️  Dangerous! Use trash-put instead, or run /bin/rm to force"'
alias reboot='echo "Are you sure? Run sudo /sbin/reboot to actually reboot"'
alias shutdown='echo "Are you sure? Run sudo /sbin/shutdown to actually shutdown"'

# Shortcuts
alias ll='ls -lah --color=auto'
alias grep='grep --color=auto'
alias h='history'
alias c='clear'
alias ports='netstat -tulanp'
alias myip='curl -s ifconfig.me'
alias df='df -h'
alias du='du -sh'

# Step 3: Apply
source /etc/bashrc
```

**View all aliases:**
```bash
alias
```

**Remove an alias temporarily:**
```bash
unalias rm
```

---

## 12. `fortune` + `cowsay` – Fun Login Messages

Display a random quote with ASCII art on every login. Great for team morale!

### 📦 Installation

```bash
# RHEL / CentOS
sudo yum install fortune cowsay -y

# Ubuntu / Debian
sudo apt install fortune cowsay -y
```

### ⚙️ Setup

```bash
# Add to /etc/motd or /etc/bashrc
fortune | cowsay
```

**Result:**
```
 ______________________________
< Don't break prod on a Friday >
 ------------------------------
        \   ^__^
         \  (oo)\_______
            (__)\       )\/\
                ||----w |
                ||     ||
```

### 🐉 Use Different Characters

```bash
fortune | cowsay -f dragon
fortune | cowsay -f tux        # Linux penguin
fortune | cowsay -f elephant
```

**List all available characters:**
```bash
cowsay -l
```

---

## 13. Making Changes Permanent

| Scope | File to Edit |
|-------|-------------|
| All users (login shells) | `/etc/profile` |
| All users (interactive) | `/etc/bashrc` |
| Current user only | `~/.bashrc` |
| Login shells for current user | `~/.bash_profile` |

### Steps to apply changes:

```bash
# Step 1: Edit the appropriate file
sudo vi /etc/bashrc

# Step 2: Add your configuration at the bottom

# Step 3: Apply immediately without logging out
source /etc/bashrc

# Step 4: Verify
echo $PS1
echo $PROMPT_COMMAND
alias
```

---

## 14. Quick Reference Table

| Feature | File / Command | When It Triggers | Scope |
|---------|---------------|-----------------|-------|
| Pre-login message | `/etc/issue` | Before login on TTY | All users |
| Post-login message | `/etc/motd` | After successful login | All users |
| SSH banner | `/etc/issue.net` | Before SSH login | SSH users |
| Custom prompt | `PS1` | Every prompt display | Per user/global |
| Run after every command | `PROMPT_COMMAND` | After every command | Per user/global |
| History timestamps | `HISTTIMEFORMAT` | In `history` output | Per user/global |
| Hide from history | `HISTIGNORE` | On command entry | Per user/global |
| Lock variables | `readonly` | In scripts/shell | Per session |
| Session recording | `script` | Manual trigger | Per session |
| Broadcast message | `wall` | Immediately to all users | System-wide |
| Schedule command | `at` | At specified future time | System-wide |
| Catch exit/signals | `trap` | On logout or Ctrl+C | Per session |
| Repeat command | `watch` | Every N seconds | Per session |
| Command shortcuts | `alias` | On command entry | Per user/global |
| Fun login message | `fortune \| cowsay` | On login/new shell | Per user/global |

---

## ✅ Best Practices

1. **Always test changes** in a new terminal before closing your current session.
2. **Use `/etc/bashrc`** for system-wide settings (all users).
3. **Use `~/.bashrc`** for personal settings (only your user).
4. **Back up files** before editing: `cp /etc/bashrc /etc/bashrc.bak`
5. **Log sessions** with `script` on production servers for auditing.
6. **Use `readonly`** in scripts to protect critical variables.
7. **Use `trap`** to clean up resources in scripts on exit.

---

*Created for Linux System Administrators | Red Hat / CentOS / Ubuntu Compatible*
