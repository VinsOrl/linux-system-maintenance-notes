# Week 3 — find Command, Apache Install, iptables & sudo su
**Date: March 10**

---

## 1. Using `find` to Locate Files by Owner

**Question from class:** "In Linux, how do you use the `find` command to find files whose owner is 'tom' and move them to /tmp?"

### The `find` Command — Syntax Overview

```bash
find [path_to_search] [condition] [action]
```

### Find by Owner and Move

```bash
find /path/to/search -user tom -exec mv {} /tmp/ \;
```

Breaking this down:
| Part | Meaning |
|---|---|
| `/path/to/search` | Where to start searching (use `/` for entire system) |
| `-user tom` | Only match files where the owner is "tom" |
| `-exec` | Execute a command on each matched file |
| `mv {} /tmp/` | `{}` is a placeholder for the matched file; move it to /tmp |
| `\;` | Ends the `-exec` block (the backslash escapes the semicolon from the shell) |

**Demo from class — setting up the test environment:**
```bash
# Create test files owned by root
mkdir data
cd data
touch a b c d

# Change ownership to tom
chown -R tom.tom data
ls -l data
# -rw-r--r-- 1 tom tom 0 10 11:32 a
# -rw-r--r-- 1 tom tom 0 10 11:32 b
# ...

# Now find all files owned by tom under / and move to /tmp
find / -user tom -exec mv {} /tmp/ \;
```

### Other Useful `find` Flags

```bash
# Find by name
find / -name "*.log"

# Find by file type (f=regular file, d=directory)
find /var -type f -name "*.conf"

# Find files modified in the last 7 days
find /home -mtime -7

# Find files larger than 100MB
find / -size +100M

# Find by permissions
find / -perm 777
```

> **Tip:** Always test `find` with `-print` or just the condition before adding `-exec rm` or `-exec mv` — you don't want to accidentally move the wrong files.

---

## 2. Checking User Existence — Best Approach (Continued from Week 2)

From class demo using `grep` exit code:
```bash
cat /etc/passwd | grep "benny" && echo 1 || echo 0
# Better version (suppress grep output):
cat /etc/passwd | grep "benny" > /dev/null && echo 1 || echo 0
```

The issue with the first version: `grep` outputs the matching line, then `echo 1` fires. Using `> /dev/null` discards grep's output cleanly.

**Also shown in class — using `$?` directly:**
```bash
cat /etc/passwd | grep "benny"
echo $?      # 0 if found, 1 if not
```

---

## 3. Installing & Checking Apache2 Web Server

Apache is one of the most common web servers in the world. The lecture showed how to install it on Ubuntu.

### Installation Steps

```bash
sudo apt update                      # Always update package list first
sudo apt install apache2             # Install Apache
sudo systemctl status apache2        # Check if it's running
```

**Checking the status output:**
```
● apache2.service - The Apache HTTP Server
     Loaded: loaded (/usr/lib/systemd/...)
     Active: active (running)
```

- `active (running)` = the server is up and working

### Testing Apache is Working

```bash
# From another machine or locally:
curl http://192.168.164.139
# If Apache is running, you'll see the HTML of the default page

# Check what port it's listening on:
sudo netstat -tunlp | grep apache2
# tcp   0   0 0.0.0.0:80   0.0.0.0:*   LISTEN   [pid]/apache2
```

When you browse to the server's IP in a browser, you should see the **"Apache2 Ubuntu Default Page"** — this confirms Apache is installed and working.

---

## 4. iptables — Linux Firewall

`iptables` is the command-line firewall tool in Linux. It controls which network traffic is allowed in and out.

### The Three Default Chains

| Chain | Controls |
|---|---|
| `INPUT` | Traffic coming *into* the machine |
| `OUTPUT` | Traffic going *out of* the machine |
| `FORWARD` | Traffic being routed *through* the machine |

### iptables Commands from Class

```bash
# Flush (clear) all rules
sudo iptables -F

# Set default policy for OUTPUT to ACCEPT
sudo iptables -P OUTPUT ACCEPT

# Set default policy for INPUT to ACCEPT
sudo iptables -P INPUT ACCEPT

# Set default policy for FORWARD to ACCEPT
sudo iptables -P FORWARD ACCEPT

# List all current rules
sudo iptables -L
```

**Output of `iptables -L` (after accepting all):**
```
Chain INPUT (policy ACCEPT)
target    prot opt source    destination
ACCEPT    all  --  localhost/8   anywhere

Chain FORWARD (policy ACCEPT)
target    prot opt source    destination

Chain OUTPUT (policy ACCEPT)
target    prot opt source    destination
```

### What Does "ACCEPT" Policy Mean?

When the default policy is `ACCEPT`, all traffic is allowed unless you add specific blocking rules. This is an "allowlist" style — open by default, block specific things.

The opposite is `DROP` policy — block everything, only allow specific things. That's more secure but requires more configuration.

### Practical Example — Allow only SSH and HTTP

```bash
# Block all incoming traffic by default
sudo iptables -P INPUT DROP

# Allow established connections (so you don't lose your current SSH)
sudo iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

# Allow SSH (port 22)
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT

# Allow HTTP (port 80)
sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT
```

> **Warning:** If you set INPUT to DROP and don't allow SSH first, you'll lock yourself out of the server!

---

## 5. Connecting to a Remote VM via SSH with Key Authentication

The class demo showed connecting to an IBM LinuxONE cloud VM:

```bash
chmod 400 e321.pem               # Secure the key file (owner read-only)
ssh -i e321.pem linux1@148.100.77.106
```

- `-i e321.pem` = use this private key file instead of a password
- `linux1@148.100.77.106` = login as user `linux1` at that IP

**First connection warning:**
```
The authenticity of host '148.100.77.106' can't be established.
ED25519 key fingerprint is SHA256:aZTmQWO2egojaKvxIuCUf09hhJuueT+rlr5uFRKW8S4.
Are you sure you want to continue connecting (yes/no)? yes
```
Type `yes` — this saves the host key to `~/.ssh/known_hosts`. Future connections won't ask again.

---

## 6. `sudo su` vs `sudo su -` (PATH Demonstration)

The class demonstrated the **PATH difference** very clearly:

```bash
# After sudo su (just switch user, keep old environment)
sudo su
echo $PATH
# /sbin:/bin:/usr/sbin:/usr/bin

# After sudo su - (full login shell for root)
sudo su -
echo $PATH
# /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/root/bin
```

**Why it matters:** Some commands only exist in `/usr/local/sbin` or `/root/bin`. If you use plain `sudo su`, those directories aren't in your PATH and the command won't be found.

**Demo from class (CentOS/RHEL style — also applicable):**
```bash
[root@localhost user]# sudo su
echo $PATH
# /sbin:/bin:/usr/sbin:/usr/bin

[root@localhost ~]# sudo su -
echo $PATH
# /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

Notice also: after `sudo su -`, the prompt changes from `[user]#` to `~#` — you're now in root's home directory (`/root`).

---

## 7. Single User Mode — Resetting a Forgotten Root Password

The lecture showed a recovery technique for when you forget the root password. In single user mode, you boot with minimal services and can reset the password directly.

**How to enter single user mode (GRUB):**
1. Restart the machine
2. At the GRUB menu, press `e` to edit the boot entry
3. Find the line starting with `linux` — it contains the kernel parameters
4. Add `rw init=/bin/bash` at the end of that line (or `single`)
5. Press `Ctrl+X` or `F10` to boot

**Once you're in the single-user shell:**
```bash
passwd root     # Change root password
# New password: ___
# Retype new password: ___
# passwd: password updated successfully

# Then reboot
exec /sbin/init
```

> **This is why physical security matters.** Anyone with physical access to a server can reset the root password. Encrypt your disk and use BIOS password to protect against this in real environments.

---

## 8. `.bashrc` and Environment Variables

The class also showed how shell environment variables work and how `.bashrc` is used.

```bash
vim .bashrc
# Add: a=10
# Add: b=5

# After saving, the variables are NOT available yet:
echo $a     # (empty)

# You need to source the file to apply changes:
source .bashrc
echo $a     # Output: 10
echo $b     # (empty — b was only defined in root's .bashrc, not user's)
```

**Key point:** `.bashrc` is loaded when a new bash session starts. Changes to it only take effect in new terminals or after `source .bashrc`.

---

## 9. Summary Table

| Command | Purpose |
|---|---|
| `find /path -user tom -exec mv {} /tmp/ \;` | Find files by owner and move them |
| `sudo apt install apache2` | Install Apache web server |
| `sudo systemctl status apache2` | Check if Apache is running |
| `sudo iptables -F` | Clear all firewall rules |
| `sudo iptables -P INPUT ACCEPT` | Set default policy to accept all incoming |
| `sudo iptables -L` | List all firewall rules |
| `ssh -i key.pem user@ip` | SSH with private key authentication |
| `sudo su` | Switch to root (keep current env) |
| `sudo su -` | Switch to root (load full root env) |
| `source .bashrc` | Reload shell config without restarting terminal |
