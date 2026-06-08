# Week 12 — SSH Key Auth, Apache Log Analysis, awk & Ansible Intro
**Date: May 19**

References:
- https://www.atlascloud.ai/zh-TW/blog/guides/best-uncensored-ai-models
- https://hackmd.io/@liu99002/B1UjFST-lg#Ansible

---

## 1. SSH Key-Based Authentication (Password-less Login)

SSH key authentication is more secure than passwords. Instead of a password, you use a **cryptographic key pair**:
- **Private key** — stays on your machine, never shared
- **Public key** — placed on the remote server

Anyone with the private key can log in. No password is ever sent over the network.

### Setup SSH Key Login (Step by Step)

**Step 1: Generate a key pair (on your local machine)**
```bash
ssh-keygen -t rsa -b 4096
# Generating public/private rsa key pair.
# Enter file in which to save the key (/home/user/.ssh/id_rsa): [Enter]
# Enter passphrase (empty for no passphrase): [Enter]
```

This creates:
- `~/.ssh/id_rsa` — private key (keep this safe!)
- `~/.ssh/id_rsa.pub` — public key (safe to share)

**Step 2: Copy your public key to the remote server**
```bash
ssh-copy-id user@192.168.164.139
# This appends your public key to ~/.ssh/authorized_keys on the server
```

Or manually:
```bash
cat ~/.ssh/id_rsa.pub
# Copy the output, then on the server:
mkdir -p ~/.ssh
echo "PASTE_PUBLIC_KEY_HERE" >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

**Step 3: Configure SSH server to allow key auth**
```bash
sudo gedit /etc/ssh/sshd_config
# or
sudo nano /etc/ssh/sshd_config
```

Make sure these lines are set:
```
PubkeyAuthentication yes
AuthorizedKeysFile .ssh/authorized_keys
PermitRootLogin yes      # If you want root key login
```

**Step 4: Restart SSH to apply changes**
```bash
systemctl daemon-reload
systemctl restart ssh
```

**Step 5: Test — log in without a password**
```bash
ssh user@192.168.164.139
# No password prompt! Direct login via key.
```

### How to Set Up Key-Based Login (Setup Guide shown in class)

The class showed this guide for configuring `PermitRootLogin`:
```
1. Open the configuration file:
   sudo nano /etc/ssh/sshd_config

2. Find the line:
   #PermitRootLogin prohibit-password
   or
   PermitRootLogin prohibit-password

3. Change it to:
   PermitRootLogin yes

4. Remove the # at the beginning of the line to uncomment it
```

---

## 2. Disabling Password Authentication (Key-Only Mode)

Once key auth works, disable passwords entirely to prevent brute-force:

```bash
# In /etc/ssh/sshd_config:
PasswordAuthentication no
```

After restart, password-based SSH will be rejected. Only key holders can log in.

---

## 3. Apache Access Log Analysis

Apache writes every request to `/var/log/apache2/access.log`.

### Log Format Explained

```
172.23.112.1 - - [19/May/2026:10:11:59 +0800] "GET / HTTP/1.1" 200 3460 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64)..."
```

| Field | Value | Meaning |
|---|---|---|
| `172.23.112.1` | Client IP |
| `-` | Identity (usually `-`) |
| `-` | Auth user (usually `-`) |
| `[19/May/2026:10:11:59 +0800]` | Timestamp |
| `"GET / HTTP/1.1"` | Request method, path, protocol |
| `200` | HTTP status code |
| `3460` | Response size in bytes |
| `"-"` | Referrer |
| `"Mozilla/5.0..."` | User-Agent (browser/client info) |

### View the Log

```bash
cat /var/log/apache2/access.log
```

**From class:**
```
::1 - - [19/May/2026:10:10:32 +0800] "GET / HTTP/1.1" 200 10926 "-" "curl/8.5.0"
172.23.112.1 - - [19/May/2026:10:11:59 +0800] "GET / HTTP/1.1" 200 3460 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/148.0.0.0"
172.23.112.1 - - [19/May/2026:10:11:59 +0800] "GET /favicon.ico HTTP/1.1" 404 492 "http://172.23.127.163/" "Mozilla/5.0..."
```

Observations:
- `::1` = localhost (IPv6 loopback) — local curl requests
- `172.23.112.1` = a remote client using Chrome
- `404` = file not found (favicon.ico didn't exist)

---

## 4. Log Analysis with `awk`

### Count Requests Per IP

```bash
awk '{count[$1]++} END {for (word in count) print word, count[word]}' /var/log/apache2/access.log
```

How it works:
- `{count[$1]++}` — for each line, use the first field (IP) as the array key and increment
- `END {...}` — after all lines, loop through the array and print each IP with its count

**Output:**
```
::1 5                  ← 5 local requests
172.23.112.1 8         ← 8 requests from remote IP
```

### Extract Last Column (Response Size)

```bash
awk '{print $NF}' /var/log/apache2/access.log
# $NF = last field
```

### Filter by Pattern Then Print Specific Field

```bash
# Show only user-agent field (last field after filtering out curl requests)
awk '/Mozilla/ {print $NF}' /var/log/apache2/access.log
```

### Find Lines Starting with "This" and Print Second Column

```bash
awk '/^This/ {print $2}' testfile
```

---

## 5. Advanced awk — Working with `test1` Data File

```bash
cat test1
# tom,12,4000
# mary,13,5000
# john,14,6000

# Use comma as field separator, print name and salary
awk -F',' '{print $1, $3}' test1
# tom 4000
# mary 5000
# john 6000

# Find lines where name starts with 'tom'
awk -F'[,:]' '/^tom/ {print $1, $2}' test1
# tom 12

# Count occurrences of each salary
awk -F'[,:]' '{count[$3]++} END {for (w in count) print w, count[w]}' test1
# 4000 1
# 5000 2   ← both mary and tim have 5000
# 6000 1
```

---

## 6. Ansible Introduction

The last part of class introduced **Ansible** — a tool for automating configuration management across many servers.

Reference: https://hackmd.io/@liu99002/B1UjFST-lg#Ansible

### The Problem Ansible Solves

Imagine you have 50 servers and need to install Apache on all of them. Without Ansible:
```
ssh server1; sudo apt install apache2
ssh server2; sudo apt install apache2
... (50 times)
```

With Ansible, you write one command and it runs on all 50 simultaneously:
```bash
ansible all -m apt -a "name=apache2 state=present"
```

### Setup: Three Virtual Machines

The class set up three VMs:
| Machine | Role |
|---|---|
| controller | The machine running Ansible commands |
| web | A managed server |
| db | Another managed server |

```bash
# Set hostnames on each machine:
hostnamectl set-hostname controller
hostnamectl set-hostname web
hostnamectl set-hostname db
```

### Verify Connectivity

```bash
# From controller, ping all machines
ping -c 1 controller
ping -c 1 web
ping -c 1 db
```

**From class output:**
```
PING controller (192.168.164.139)...
64 bytes from controller: icmp_seq=1 ttl=64 time=0.313 ms

PING web (192.168.164.135)...
64 bytes from web: icmp_seq=1 ttl=64 time=12.3 ms

PING db (192.168.164.136)...
64 bytes from db: icmp_seq=1 ttl=64 time=2.70 ms
```

### Ansible Requires Password-less SSH

Ansible needs to SSH into managed machines without passwords. Set up key-based auth:

```bash
# From controller:
ssh-keygen           # Generate key pair
ssh root@web         # Test key login
ssh root@db          # Test key login
```

The class demo showed successful password-less login:
```
root@controller:~# ssh root@web hostname
web
root@controller:~# ssh root@db hostname
db
```

### Install Ansible on Ubuntu

Reference: https://www.cherryservers.com/blog/install-ansible-ubuntu-24-04

```bash
sudo apt update
sudo apt install ansible

# Check version
ansible --version
```

### Ansible Inventory File (`/etc/ansible/hosts`)

The inventory file tells Ansible which servers exist and how to group them:

```ini
[server1]
web ansible_host=192.168.164.135

[server2]
db ansible_host=192.168.164.136
```

Or with hostnames (if `/etc/hosts` is configured):
```ini
[server1]
web

[server2]
db
```

---

## 7. `/etc/hosts` — Local DNS Entries

To use hostnames like `web` and `db` instead of IPs, add entries to `/etc/hosts` on the controller:

```bash
vim /etc/hosts
# Add:
# 192.168.164.135   web
# 192.168.164.136   db
# 192.168.164.139   controller
```

Now `ping web` resolves to `192.168.164.135`.

---

## 8. Summary Table

| Command | Purpose |
|---|---|
| `ssh-keygen -t rsa -b 4096` | Generate SSH key pair |
| `ssh-copy-id user@host` | Copy public key to remote server |
| `systemctl restart ssh` | Restart SSH service |
| `PasswordAuthentication no` | (in sshd_config) Disable password login |
| `awk '{count[$1]++} END {...}' file` | Count occurrences by first column |
| `awk '{print $NF}' file` | Print last column |
| `hostnamectl set-hostname name` | Set machine hostname |
| `ansible --version` | Verify Ansible installed |
| `vim /etc/ansible/hosts` | Configure Ansible inventory |
