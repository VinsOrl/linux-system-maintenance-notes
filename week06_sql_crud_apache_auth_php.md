# Week 6 — SQL CRUD, Apache Auth, PHP & Virtual Hosts
**Date: March 31**

Reference: https://medium.com/ntu-data-analytics-club/sql-basic-...

---

## 1. SQL CRUD Operations (Full Demo)

CRUD = **C**reate, **R**ead, **U**pdate, **D**elete — the four fundamental database operations.

### Setup — Create Database and Table

```sql
create database testdb;
use testdb;
create table addrbook(name varchar(50) not null, phone char(18));
```

### CREATE — Insert Data

```sql
insert into addrbook(name, phone) values ("tom",  "0912111222");
insert into addrbook(name, phone) values ("mary", "0912111233");
insert into addrbook(name, phone) values ("john", "0912111244");
```

### READ — Query Data

```sql
-- Get all records
select * from addrbook;

-- Get only specific columns
select phone from addrbook where name="mary";

-- Get multiple specific columns
select phone, name from addrbook where name="mary";
```

**Output:**
```
+------+------------+
| name | phone      |
+------+------------+
| tom  | 0912111222 |
| mary | 0912111233 |
| john | 0912111244 |
+------+------------+
```

### UPDATE — Modify Existing Data

```sql
update addrbook set phone="0933123123" where name="john";
```

**Verify:**
```sql
select * from addrbook;
-- john's phone is now 0933123123
```

> **Always use `WHERE`** in UPDATE and DELETE. Without it, you'll change/delete ALL rows.

### DELETE — Remove Data

```sql
delete from addrbook where name="mary";
```

**Verify:**
```sql
select * from addrbook;
-- Only tom and john remain
```

### Full SQL Reference
Reference: https://hackmd.io/@liu99002/HJ5dM-vRR

---

## 2. Apache HTTP Authentication (htpasswd)

Apache has a built-in mechanism to password-protect directories. This is useful for protecting admin pages without a full login system.

### Step 1: Create the Password File

```bash
# -c creates a new file (only use -c for the FIRST user)
sudo htpasswd -c /etc/apache2/.htpasswd mary
# New password: ___
# Re-type new password: ___
# Adding password for user mary

# Add more users WITHOUT -c (don't use -c again — it overwrites the file!)
sudo htpasswd /etc/apache2/.htpasswd mary2
```

**View the password file:**
```bash
cat /etc/apache2/.htpasswd
# mary:$apr1$e3PSqc3f$S.RqYVMhP38ouUrcAtMHQ.
# mary2:$apr1$PGRCOok5$d/GizCwnTGEpGOsCuNfW4/
```

Passwords are stored as hashed values (never plaintext).

> **Important:** Adding a second user with `-c` will **overwrite** the file and delete the first user. Always omit `-c` for additional users.

### Step 2: Create the Protected Directory

```bash
sudo su
cd /var/www/html
mkdir sec
echo "This is a private webpage" > index.html
mv index.html sec/
```

Directory structure:
```
/var/www/html/
└── sec/
    └── index.html
```

### Step 3: Configure Apache to Require Authentication

Edit or create `/etc/apache2/.htaccess` inside the directory, OR configure in the virtual host:

**Inside your Apache config:**
```apache
<Directory /var/www/html/sec>
    AuthType Basic
    AuthName "Restricted Area"
    AuthUserFile /etc/apache2/.htpasswd
    Require valid-user
</Directory>
```

**Result:** When someone navigates to `http://192.168.164.139/sec/`, a login popup appears:
```
登入 (Login)
http://192.168.164.139
使用者名稱 (Username): ___
密碼 (Password): ___
```

Only users in `.htpasswd` can log in.

---

## 3. Apache UserDir Module — Per-User Web Directories

Apache can serve personal web pages from each user's home directory, accessible at `http://server/~username/`.

### Enable the Module

```bash
sudo a2enmod userdir
sudo systemctl restart apache2
```

### Set Up a User's Web Directory

```bash
cd /home/user
mkdir public_html
echo "this is a user's webpage" > public_html/index.html
chmod 755 public_html/
```

Visit: `http://192.168.164.139/~user/`
Output: `this is a user's webpage`

### The UserDir Config File

```bash
cat /etc/apache2/mods-enabled/userdir.conf
```

```apache
UserDir public_html
UserDir disabled root         # Don't allow root's home dir to be served

<Directory /home/*/public_html>
    AllowOverride FileInfo AuthConfig Limit Indexes
    Options MultiViews Indexes SymLinksIfOwnerMatch IncludesNoExec
    <Limit GET POST OPTIONS>
        Require all granted
    </Limit>
    <LimitExcept GET POST OPTIONS>
        Require all denied
    </LimitExcept>
</Directory>
```

---

## 4. Apache Virtual Hosts — Multiple Websites on One Server

Virtual hosting lets one Apache server host multiple websites (e.g., www.a.com and www.b.com) on the same IP.

### Step 1: Create Web Root Directories

```bash
cd /var/www
mkdir www-a-com www-b-com
echo "www.a.com" > www-a-com/index.html
echo "www.b.com" > www-b-com/index.html
```

### Directory Tree

```
/var/www/
├── html/
│   └── sec/
│       └── index.html
├── www-a-com/
│   └── index.html
└── www-b-com/
    └── index.html
```

### Step 2: Configure Virtual Hosts

Create `/etc/apache2/sites-available/vhosts.conf`:

```apache
<VirtualHost *:80>
    ServerName www.a.com
    DocumentRoot /var/www/www-a-com
</VirtualHost>

<VirtualHost *:80>
    ServerName www.b.com
    DocumentRoot /var/www/www-b-com
</VirtualHost>
```

Enable and restart:
```bash
sudo a2ensite vhosts.conf
sudo systemctl restart apache2
```

### Step 3: Simulate DNS with /etc/hosts

Since you don't have a real domain, you can fake it by editing the **hosts file** on the **client machine** (the one you browse from):

```
# On Windows: C:\Windows\System32\drivers\etc\hosts
# On Linux/Mac: /etc/hosts

192.168.164.139   www.a.com
192.168.164.139   www.b.com
```

Now browsing to `a.com` (or `b.com`) in your browser goes to the right server IP, and Apache uses the `ServerName` to decide which virtual host to serve.

**Demo result:**
- Browse to `a.com` → shows "www.a.com"
- Browse to `b.com` → shows "www.b.com"

---

## 5. PHP — Writing a Time Display Page

PHP is the "P" in LAMP. It runs on the server and generates dynamic HTML.

### Enable PHP in Apache

```bash
sudo apt install php libapache2-mod-php
sudo systemctl restart apache2
```

### Verify PHP is Working

Create `/var/www/html/test.php`:
```php
<?php phpinfo(); ?>
```

Browse to `http://server-ip/test.php` — you'll see the PHP info page showing version, loaded extensions, etc. The class demo showed **PHP Version 8.1.34**.

### Assignment: time.php — Display Current Time

```php
<?php
// Set timezone if needed
date_default_timezone_set('Asia/Taipei');
?>
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>伺服器時間 (Server Time)</title>
    <style>
        body {
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            background: #1a1a2e;
            color: white;
            font-family: Arial, sans-serif;
        }
        .time-container {
            text-align: center;
        }
        .time {
            font-size: 5rem;
            font-weight: bold;
        }
        .date {
            font-size: 1.5rem;
            margin-top: 10px;
        }
    </style>
</head>
<body>
    <div class="time-container">
        <h1>伺服器時間</h1>
        <div class="date"><?php echo date('Y 年 m 月 d 日 (l)'); ?></div>
        <div class="time"><?php echo date('H:i:s'); ?></div>
    </div>
</body>
</html>
```

From the class demo screenshot, the output looked like:
```
伺服器時間
2026 年 03 月 31 日 (Tuesday)
11:39:44
```

> **Note:** PHP's `date()` function uses format codes. `Y`=4-digit year, `m`=month, `d`=day, `H`=24hr hour, `i`=minute, `s`=second.

### Connect PHP to MariaDB (testdb.php)

```php
<?php
$conn = new mysqli("127.0.0.1", "root", "12345678", "testdb");

if ($conn->connect_error) {
    die("Connection failed: " . $conn->connect_error);
}

$sql = "SELECT * FROM addrbook";
$result = $conn->query($sql);

while ($row = $result->fetch_assoc()) {
    echo "name: " . $row["name"] . "\tphone: " . $row["phone"] . "<br>";
}

$conn->close();
?>
```

---

## 6. Wireshark — Inspecting HTTP Traffic

The lecture also briefly showed **Wireshark** — a GUI network packet analyzer.

When you run Wireshark and capture traffic on the network interface, you can see HTTP requests being made to the Apache server. This helps you understand what the browser is sending and receiving.

**What you can see in a captured HTTP packet:**
```
GET /file1.html HTTP/1.1
Host: wireshark.grydeske.net
Connection: keep-alive
Cache-Control: no-cache
User-Agent: Mozilla/5.0 (Linux x86_64)...
```

This is useful for debugging API issues and understanding network protocols.

---

## 7. Summary Table

| Command | Purpose |
|---|---|
| `mysql -uroot -p` | Log into MariaDB |
| `select * from table;` | Read all records |
| `insert into table(...) values (...);` | Insert a record |
| `update table set col=val where cond;` | Update a record |
| `delete from table where cond;` | Delete a record |
| `sudo htpasswd -c /path/.htpasswd user` | Create htpasswd file with first user |
| `sudo htpasswd /path/.htpasswd user` | Add another user to htpasswd |
| `sudo a2enmod userdir` | Enable Apache UserDir module |
| `sudo a2ensite sitename.conf` | Enable a virtual host config |
| `sudo systemctl restart apache2` | Apply Apache config changes |
