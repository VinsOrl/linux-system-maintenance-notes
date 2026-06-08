# Week 8 — Redis, Python+Redis Session Management, VSCode on Linux
**Date: April 21**

Reference: https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-redis-on-ubuntu

---

## 1. What is Redis?

**Redis** = **Re**mote **Di**ctionary **S**erver

Redis is an in-memory key-value store. It's extremely fast because all data lives in RAM (not on disk like a traditional database).

### Common Use Cases

| Use Case | How Redis Helps |
|---|---|
| **Session storage** | Store user login sessions (faster than MySQL) |
| **Caching** | Cache database query results to reduce load |
| **Rate limiting** | Track how many requests a user makes per minute |
| **Pub/Sub messaging** | Real-time notifications between services |
| **Leaderboards** | Sorted sets for ranking systems |

### Redis vs MySQL

| Feature | Redis | MySQL |
|---|---|---|
| Speed | Very fast (in-memory) | Slower (disk-based) |
| Data persistence | Optional (can write to disk) | Always persistent |
| Data structure | Key-value, lists, sets, hashes | Tables with rows/columns |
| Best for | Temporary/fast data | Permanent structured data |

---

## 2. Installing Redis

```bash
sudo apt update
sudo apt install redis-server

# Verify version
redis-server --version
# Redis server v=7.0.15 ...

# Check if it's running
sudo systemctl status redis.service
```

**Status output:**
```
● redis-server.service - Advanced key-value store
     Active: active (running) since Tue 2026-04-21 09:34:03 CST
     Status: "Ready to accept connections"
     Main PID: 3759 (redis-server)
```

---

## 3. Configuring Redis

Redis config file: `/etc/redis/redis.conf`

```bash
sudo vim /etc/redis/redis.conf
```

### Key Configuration Options

**Supervised mode (for systemd):**
Find the `supervised` line and change it:
```
# Before:
supervised no

# After:
supervised systemd
```
This tells Redis to work properly with systemd's service management.

**Vim search tip (from class):**
- Press `/` in Normal mode → type the word → press Enter → it jumps to the first match
- Press `n` to find the next occurrence

After editing:
```bash
sudo systemctl restart redis.service
sudo systemctl status redis.service
```

### Verify Redis Port

```bash
sudo netstat -tunlp | grep redis
# tcp   0   0 127.0.0.1:6379   0.0.0.0:*   LISTEN   3759/redis-server 1
```

Redis listens on port **6379** (default).

**Change to listen on all interfaces (if needed for remote access):**
In `redis.conf`, find `bind` and change:
```
bind 127.0.0.1    →    bind 0.0.0.0
```

After restart:
```bash
sudo netstat -tunlp | grep redis
# tcp   0   0 0.0.0.0:6379   0.0.0.0:*   LISTEN   4011/redis-server 0
```

---

## 4. Redis + MariaDB Running Together

The lecture verified both services were running simultaneously:

```bash
sudo netstat -tunlp | grep 3306     # MariaDB
# tcp   0   0 0.0.0.0:3306   LISTEN   1335/mariadbd

sudo netstat -tunlp | grep redis    # Redis
# tcp   0   0 0.0.0.0:6379   LISTEN   4011/redis-server
```

---

## 5. Python + Redis — Session Management Demo

Reference: https://hackmd.io/@LSX-0123/S1xB9JFHJx

### Setup with uv

```bash
uv init test-redis --python=3.12
cd test-redis
uv sync

# Activate virtual environment
source .venv/bin/activate

# Install Redis Python library
uv pip install redis
# Output: + redis==7.4.0 ✓

# Install MySQL connector
uv pip install mysql-connector-python
```

### Demo: `app_session.py` — Storing Sessions in Redis

The lecture showed a script that:
1. Creates a user in MySQL
2. Generates a session ID
3. Stores the session in Redis (with expiry)

```python
import redis
import mysql.connector
import uuid

# Connect to Redis
r = redis.Redis(host='127.0.0.1', port=6379, decode_responses=True)

# Connect to MySQL
conn = mysql.connector.connect(
    host="127.0.0.1",
    user="root",
    password="12345678",
    database="app_db"
)
cursor = conn.cursor()

# Simulate a user logging in
user_id = "user_123"

# Create a session ID (UUID = universally unique identifier)
session_id = str(uuid.uuid4())

# Store session in Redis (expires in 3600 seconds = 1 hour)
r.setex(f"session:{session_id}", 3600, user_id)

print(f"建立 Session ID: {session_id}")
print(f"用戶者 ID: {user_id}")
```

**Output from class:**
```
建立 Session ID: 58aaf225-fe20-41c7-aba0-a765b1ff6d56
用戶者 ID: user_123
```

### Database Setup for Demo

The demo also showed a user table in MariaDB with 11 users:
```
MariaDB [app_db]> select * from users;
+----+---------+--------------------+
| id | name    | email              |
+----+---------+--------------------+
|  1 | Alice   | alice@example.com  |
|  2 | Bob     | bob@example.com    |
|  3 | Charlie | charlie@example.com|
|... | ...     | ...                |
| 11 | Kathy   | kathy@example.com  |
+----+---------+--------------------+
```

### Why Use Redis for Sessions Instead of MySQL?

1. **Speed**: Redis reads/writes in microseconds; MySQL takes milliseconds
2. **Automatic expiry**: Redis `setex` auto-deletes keys after timeout — perfect for session expiry. MySQL needs a cleanup cron job.
3. **Less load**: Session lookups are very frequent; keeping them in Redis reduces MySQL query load

---

## 6. Installing VSCode on Ubuntu

Reference: https://code.visualstudio.com/docs/setup/linux

```bash
# Step 1: Add Microsoft GPG key
sudo apt-get install wget gpg && \
wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > microsoft.gpg && \
sudo install -D -o root -g root -m 644 microsoft.gpg /usr/share/keyrings/microsoft.gpg && \
rm -f microsoft.gpg

# Step 2: Add VSCode repository
sudo vim /etc/apt/sources.list.d/vscode.sources
# Add: deb [arch=amd64,signed-by=/usr/share/keyrings/microsoft.gpg] https://packages.microsoft.com/repos/code stable main

# Step 3: Install VSCode
sudo apt install apt-transport-https && \
sudo apt update && \
sudo apt install code       # or code-insiders for the beta version

# Step 4: Install Python extension support
sudo apt install python3-pip
```

---

## 7. AnythingLLM — Running a Local AI on Linux

Reference: https://docs.anythingllm.com/installation-desktop/linux

The lecture briefly mentioned **AnythingLLM** — a desktop app that lets you run open-source LLMs (like LLaMA, Mistral, etc.) locally on your own machine. No internet required, no data sent to third parties.

Steps:
1. Download the AppImage from the docs link
2. `chmod +x` to make it executable
3. Run it

This is useful for privacy-sensitive applications where you can't send data to OpenAI or Anthropic.

---

## 8. Summary Table

| Command | Purpose |
|---|---|
| `sudo apt install redis-server` | Install Redis |
| `redis-server --version` | Check Redis version |
| `sudo systemctl status redis` | Check Redis status |
| `sudo vim /etc/redis/redis.conf` | Configure Redis |
| `sudo systemctl restart redis` | Restart Redis to apply config |
| `sudo netstat -tunlp \| grep redis` | Check Redis port |
| `uv pip install redis` | Install Redis Python library |
| `r = redis.Redis(host='127.0.0.1')` | Connect to Redis in Python |
| `r.setex(key, seconds, value)` | Store a key with expiry in Redis |
| `sudo apt install code` | Install VSCode |
