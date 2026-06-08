# Week 5 — LAMP Stack: Apache, MariaDB/MySQL Setup
**Date: March 24**

Reference: https://oneuptime.com/blog/post/2026-01-15-install-lamp-stack-ubuntu/view

---

## 1. What is a LAMP Stack?

LAMP stands for:
| Letter | Component | Purpose |
|---|---|---|
| **L** | Linux | Operating system |
| **A** | Apache | Web server (handles HTTP requests) |
| **M** | MySQL/MariaDB | Database (stores data) |
| **P** | PHP | Server-side scripting language |

Together, these four pieces form a complete web application platform. It's the backbone of many websites (WordPress, Drupal, etc.).

---

## 2. Checking If Software is Installed

Before installing, it's good practice to check whether something is already there:

```bash
sudo apt list --installed | grep apache2
```

If output is empty, Apache is not installed. If you see something like `apache2/focal-updates,now 2.4.xx`, it is installed.

> **Note:** The system will show: `WARNING: apt does not have a stable CLI interface. Use with caution in scripts.` This warning is safe to ignore for manual use.

---

## 3. The `dpkg -l` Alternative

```bash
dpkg -l | grep apache2
```

`dpkg` is the lower-level package manager. This is more reliable than `apt list` for scripting.

---

## 4. The `tree` Command — Visualize Directory Structure

```bash
sudo apt install tree
tree /home
```

**Output:**
```
/home
└── user
    ├── Desktop
    ├── Documents
    ├── Downloads
    ├── Music
    ├── Pictures
    ├── Public
    ├── snap
    │   └── snapd-desktop-integration
    │       ├── 343
    │       ├── common
    │       └── current -> 343
    ├── Templates
    └── Videos

15 directories, 0 files
```

`tree` shows the filesystem as an indented tree — much better than `ls -R`.

**Common issue:** You might see a "cache lock" error when installing:
```
Waiting for cache lock: Could not get lock /var/lib/dpkg/lock-frontend.
It is held by process 3786 (unattended-upgr)
```
This means Ubuntu's automatic update daemon is running. **Always run `sudo apt update` before installing** to ensure the package list is fresh and reduce lock conflicts.

---

## 5. MariaDB — MySQL-Compatible Database

**MariaDB** is a drop-in replacement for MySQL, developed after Oracle bought MySQL. It's fully compatible — all MySQL commands work in MariaDB.

### Why MariaDB instead of MySQL?

Ubuntu 24.04's default repos include MariaDB. The lecture used MariaDB 10.11.

### Installing MariaDB

```bash
sudo apt install mariadb-server

# Check if it's running
sudo systemctl status mysql
# or
sudo systemctl status mariadb
```

**Status output:**
```
● mariadb.service - MariaDB 10.11.14 database server
     Active: active (running) since Tue 2026-03-24 10:55:00 CST
     Status: "Taking your SQL requests now..."
```

### Verifying MariaDB Port

```bash
sudo netstat -tunlp | grep 3306
# tcp   0   0 127.0.0.1:3306   0.0.0.0:*   LISTEN   22326/mysqld
```

`127.0.0.1:3306` = MySQL/MariaDB is running and only accepting local connections. To allow remote connections, you need to change the bind address.

---

## 6. Allowing Remote Database Access

By default, MariaDB only listens on `127.0.0.1` (localhost). To allow remote connections:

### Step 1: Edit the bind address

```bash
cd /etc/mysql/mariadb.conf.d
vim 50-server.cnf
```

Find the line:
```
bind-address = 127.0.0.1
```

Comment it out (add `#`):
```
#bind-address = 127.0.0.1
```

Now MariaDB will listen on all interfaces (`0.0.0.0`).

### Step 2: Grant remote access to root user

```bash
mysql -uroot -p
```

Inside MariaDB:
```sql
GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' IDENTIFIED BY '12345678' WITH GRANT OPTION;
FLUSH PRIVILEGES;
```

- `*.*` = all databases, all tables
- `'root'@'%'` = user root from any host (`%` is a wildcard)
- `IDENTIFIED BY '12345678'` = set the password to `12345678`
- `WITH GRANT OPTION` = allow root to also grant privileges to others

### Step 3: Restart MariaDB

```bash
sudo systemctl restart mariadb
```

### Step 4: Verify remote listening

```bash
sudo netstat -tunlp | grep 3306
# tcp   0   0 0.0.0.0:3306   0.0.0.0:*   LISTEN   32418/mariadbd
```

Now it shows `0.0.0.0:3306` — accepting from any IP.

### Step 5: Test remote connection

From another machine:
```bash
mysql -h 192.168.164.139 -uroot -p
# Welcome to the MariaDB monitor.
```

**Common connection error:**
```
ERROR 2003 (HY000): Can't connect to MySQL server on '192.168.164.139'
```
This means either:
1. Bind address is still 127.0.0.1 (didn't edit the config)
2. Firewall is blocking port 3306
3. MariaDB wasn't restarted after config change

---

## 7. MariaDB Basic Operations

### Log in to MariaDB

```bash
mysql -uroot -p           # Local login
mysql -h IP -uroot -p     # Remote login
```

Enter password when prompted.

### Basic SQL Commands

```sql
-- Show all databases
show databases;

-- Create a database
create database testdb;

-- Select a database to use
use testdb;

-- Show tables in current database
show tables;

-- Create a table
create table addrbook(name varchar(50) not null, phone char(18));

-- Insert data
insert into addrbook(name, phone) values ("tom", "0912111222");
insert into addrbook(name, phone) values ("mary", "0912111233");
insert into addrbook(name, phone) values ("john", "0912111244");

-- Query all records
select * from addrbook;

-- Query specific field
select phone from addrbook where name="mary";
```

**Output from class:**
```
+------+------------+
| name | phone      |
+------+------------+
| tom  | 0912111222 |
| mary | 0912111233 |
| john | 0912111244 |
+------+------------+
3 rows in set (0.000 sec)
```

---

## 8. Adding an External MariaDB Repository

The lecture also showed installing MariaDB 10.6 from the official MariaDB repository (newer than what Ubuntu provides):

```bash
echo "deb [arch=amd64,arm64,ppc64el,s390x signed-by=/usr/share/keyrings/mariadb.gpg] \
  http://mirror.mariadb.org/repo/10.6/ubuntu/ jammy main" | \
  sudo tee /etc/apt/sources.list.d/mariadb.list

sudo apt update
sudo apt install mariadb-server
```

Reference: https://hackmd.io/@liu99002/HJ5dM-vRR#MariaDB

---

## 9. Apache2 Directory Structure

When Apache is installed, its config files live in `/etc/apache2/`:

```
/etc/apache2/
├── apache2.conf           ← Main config file
├── ports.conf             ← Port configuration
├── sites-available/       ← Virtual host configs (disabled)
├── sites-enabled/         ← Virtual host configs (enabled, symlinked from above)
├── mods-available/        ← Module configs (disabled)
└── mods-enabled/          ← Module configs (enabled, symlinked from above)
```

**Important:** Apache uses symlinks to "enable" configs. When you run `a2ensite` or `a2enmod`, it creates a symlink from `available/` into `enabled/`.

---

## 10. Summary Table

| Command | Purpose |
|---|---|
| `sudo apt install tree` | Install tree |
| `tree /path` | Show directory structure visually |
| `sudo apt install mariadb-server` | Install MariaDB |
| `sudo systemctl status mariadb` | Check MariaDB status |
| `mysql -uroot -p` | Log into MariaDB locally |
| `mysql -h IP -uroot -p` | Log into MariaDB remotely |
| `show databases;` | List all databases |
| `use dbname;` | Switch to a database |
| `show tables;` | List tables in current database |
| `sudo netstat -tunlp \| grep 3306` | Check if MySQL/MariaDB is listening |
| `vim /etc/mysql/mariadb.conf.d/50-server.cnf` | Edit MariaDB bind address |
