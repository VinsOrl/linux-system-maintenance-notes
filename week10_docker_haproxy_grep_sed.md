# Week 10 — Docker, HAProxy Load Balancer, grep & sed
**Date: May 5**

---

## 1. Docker — Containerization

**Docker** packages an application and all its dependencies into a "container" — an isolated, portable unit that runs the same way on any machine.

### Container vs Virtual Machine

| Feature | Container | Virtual Machine |
|---|---|---|
| Size | Small (MBs) | Large (GBs) |
| Startup time | Seconds | Minutes |
| Isolation | Process-level | Full OS |
| Overhead | Very low | High |

### Key Concepts

- **Image**: A template (like a recipe). Read-only.
- **Container**: A running instance of an image (like a cooked dish). You can run many containers from the same image.
- **Hub**: Docker Hub (https://hub.docker.com) — a public registry of pre-built images

---

## 2. Running an Apache (httpd) Container

Docker Hub: https://hub.docker.com/_/httpd

```bash
# Run a single httpd container
sudo docker run -d --name web1 -p 8080:80 httpd:latest
```

Flags:
| Flag | Meaning |
|---|---|
| `-d` | Run in background (detached) |
| `--name web1` | Give the container a name |
| `-p 8080:80` | Map host port 8080 → container port 80 |
| `httpd:latest` | Use the httpd image, latest version |

**Verify:**
```bash
sudo docker ps -a
# CONTAINER ID   IMAGE         COMMAND                  CREATED       STATUS
# bbd378bf6b3b   httpd:latest  "httpd-foreground"       12 min ago    Up 12 min   0.0.0.0:8080->80/tcp   web1
```

**Remove a container:**
```bash
sudo docker rm -f bbd   # (use first few chars of container ID)
```

---

## 3. Root Check + For Loop: Launch 5 Web Containers

This is the key script from the lecture — combining root check, for loop, and Docker:

```bash
#!/usr/bin/bash

if test $UID -eq 0
then
    echo "You are root now"
else
    echo "change to root first"
    exit
fi

for i in {1..5}
do
    docker run -d --name web$i -p 808$i:80 httpd:latest
done
```

This:
1. Checks you're root (refuses to continue if not)
2. Starts containers named web1–web5 on ports 8081–8085

**After running:**
```
CONTAINER ID  IMAGE         PORTS                   NAMES
3fc25d0246aa  httpd:latest  0.0.0.0:8085->80/tcp    web5
2e3e6ad9f2e8  httpd:latest  0.0.0.0:8084->80/tcp    web4
70c016446cad  httpd:latest  0.0.0.0:8083->80/tcp    web3
a958bdd6bdd  httpd:latest  0.0.0.0:8082->80/tcp    web2
10c4d09a86cd  httpd:latest  0.0.0.0:8081->80/tcp    web1
```

---

## 4. Volume Mounting — Give Each Container Custom Content

```bash
#!/usr/bin/bash

if test $UID -eq 0
then
    echo "You are root now"
else
    echo "change to root first"
    exit
fi

for i in {1..5}
do
    mkdir -p /mydata/$i
    cd /mydata/$i
    echo $i > index.html           # Create a unique page showing the container number
    docker run -d --name web$i -p 808$i:80 \
        -v /mydata/$i:/usr/local/apache2/htdocs/ httpd:latest
done
```

The `-v` flag mounts a host directory into the container:
- `/mydata/1` on the host → `/usr/local/apache2/htdocs/` in the container (Apache's web root)

**Result:** Visiting `localhost:8081` shows "1", `localhost:8082` shows "2", etc. Each container serves its own unique page.

**Remove all containers at once:**
```bash
docker rm -f $(docker ps -a -q)
# $(docker ps -a -q) = all container IDs
```

---

## 5. HAProxy — Load Balancer

Reference: https://hub.docker.com/hardened-images/catalog/dhi/haproxy/guides

**HAProxy** (High Availability Proxy) distributes incoming traffic across multiple backend servers. When one server is overloaded, HAProxy routes new requests to a less-busy one.

```
Internet
    ↓
HAProxy (:8080)
    ├── web1 (:8081)
    ├── web2 (:8082)
    ├── web3 (:8083)
    ├── web4 (:8084)
    └── web5 (:8085)
```

### HAProxy Configuration File

```
global
  maxconn 256

defaults
  mode http
  timeout connect 5000ms
  timeout client 50000ms
  timeout server 50000ms

frontend http-in
  bind *:8080
  default_backend servers

backend servers
  server web1 172.23.127.163:8081 check
  server web2 172.23.127.163:8082 check
  server web3 172.23.127.163:8083 check
  server web4 172.23.127.163:8084 check
  server web5 172.23.127.163:8085 check
```

- `frontend` = the face the client sees (port 8080)
- `backend` = the actual servers behind it
- `check` = HAProxy will health-check the servers and stop sending traffic to ones that are down

### Run HAProxy in Docker

```bash
docker run \
  -v /home/user/haproxy.cfg:/usr/local/etc/haproxy/haproxy.cfg:ro \
  -p 8080:8080 \
  haproxy \
  -f /usr/local/etc/haproxy
```

- `-v ...:ro` = mount the config file as read-only
- Traffic to port 8080 is now load-balanced across your 5 containers

---

## 6. `grep` — Searching Text

`grep` searches for patterns in text/files. It's one of the most-used Linux tools.

### Basic Usage

```bash
seq 10 > test.txt      # Create a file with numbers 1-10
grep 5 test.txt
# Output: 5
```

### Grep with Pipe

```bash
cat test.txt | grep 5
# Same as above
```

### Key grep Flags

```bash
# Show 2 lines AFTER the match
cat test.txt | grep -A 2 5
# Output: 5, 6, 7

# Show 2 lines BEFORE the match
cat test.txt | grep -B 2 5
# Output: 3, 4, 5

# Show 2 lines both BEFORE and AFTER
cat test.txt | grep -A 2 -B 2 5
# Output: 3, 4, 5, 6, 7

# Count matching lines
cat test.txt | grep -c aaa
# Output: 2

# Multiple patterns (OR)
cat test.txt | grep -e aaa -e bbb

# Case-insensitive search
cat test.txt | grep -i aaa

# Show line numbers
cat test.txt | grep -i -n aaa
# Output:
# 1:aaaa
# 3:AAAaaa
```

**Demo — new test file:**
```bash
cat test.txt
# aaaa
# bbbbbb
# AAAaaa
# BBBBASDA BBDA

grep aaa test.txt
# aaaa
# AAAaaa      ← because 'AAAaaa' contains 'aaa'

grep -c aaa test.txt
# 2
```

---

## 7. `sed` — Stream Editor

`sed` processes text line by line, performing substitutions, deletions, and insertions.

### Basic Substitution

```bash
sed 's/old/new/' file.txt         # Replace first occurrence per line
sed 's/old/new/g' file.txt        # Replace ALL occurrences per line (g = global)
```

### Demo Setup

```bash
cat test.txt
# HELLO LINUX!
# Linux is a free unix-type opterating system.
# This is a linux testfile!
# Linux test
```

### Delete a Line

```bash
sed "1d" test.txt           # Delete line 1
# Output (without the first line):
# Linux is a free unix-type opterating system.
# This is a linux testfile!
# Linux test

sed "1,3d" test.txt         # Delete lines 1-3 (range)
# Output: Linux test
```

### Delete Specific + Multiple Lines

```bash
sed -e "1d" -e "3d" test.txt    # Delete lines 1 and 3
# Output:
# Linux is a free unix-type opterating system.
# Linux test
```

### Substitution with Range

```bash
# Replace "Linux" with "Microsoft" in lines 1-4
sed '1,4s#Linux#Microsoft#' test
# Output:
# HELLO LINUX!              (LINUX is uppercase, no match)
# Microsoft is a free...    (was "Linux is a free...")
# This is a linux testfile! (lowercase linux, no match - case sensitive by default)
# Microsoft test Linux test (replaced first occurrence of "Linux")
```

Note: `#` is used as delimiter instead of `/` — this is valid when your pattern contains `/`.

### Append a New Line After Matches

```bash
sed "/Linux/a newline" test.txt
# Output:
# HELLO LINUX!
# Linux is a free unix-type opterating system.
# newline                    ← inserted after matching line
# This is a linux testfile!
# Linux test
# newline                    ← inserted after matching line
```

The `a` command in sed = **append** a line after the matched line.

### Delete Blank Lines

```bash
sed '/^$/d' file.txt
```
- `^$` = regex for an empty line (`^` = start of line, `$` = end of line, nothing between = empty)

### Write Changes Back to File with `-i`

```bash
sed -i 's/Linux/Ubuntu/g' test.txt
```

`-i` edits the file **in-place** (the original file is modified). Without `-i`, sed only prints the result and doesn't change the file.

> **Be careful with `-i`!** Always test your sed command without `-i` first, then add it when you're sure it's correct.

### Delete Lines in Range (Even lines)

```bash
sed -e "1~2d" file        # Delete lines 1, 3, 5, 7... (step 2 starting at 1)
```

The `num~step` syntax: start at `num`, delete every `step` lines.

---

## 8. Summary Table

| Command | Purpose |
|---|---|
| `docker run -d --name x -p 8080:80 httpd:latest` | Start httpd container |
| `docker ps -a` | List all containers |
| `docker rm -f $(docker ps -a -q)` | Delete all containers |
| `docker run -v /host:/container ...` | Mount volume into container |
| `grep -A 2 pattern file` | Show 2 lines after match |
| `grep -B 2 pattern file` | Show 2 lines before match |
| `grep -c pattern file` | Count matching lines |
| `grep -i pattern file` | Case-insensitive match |
| `sed 's/old/new/g' file` | Replace all occurrences |
| `sed 'Nd' file` | Delete line N |
| `sed -i 's/old/new/g' file` | Edit file in-place |
| `sed '/^$/d' file` | Delete empty lines |
