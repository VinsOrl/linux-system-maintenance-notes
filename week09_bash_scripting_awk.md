# Week 9 — Bash Scripting: awk, test, Variables, if/for Loops
**Date: April 28**

---

## 1. Special Shell Variables

Before writing scripts, you need to understand these built-in variables:

| Variable | Meaning | Example |
|---|---|---|
| `$PWD` | Current working directory | `/tmp` |
| `$UID` | Current user's ID number | `1000` (regular user), `0` (root) |
| `$IFS` | Input Field Separator | (space, tab, newline by default) |
| `$0` | Script name itself | `./test1.sh` |
| `$1`, `$2` | Command-line arguments | First arg, second arg |
| `$#` | Number of arguments passed | `2` |
| `$RANDOM` | Random number (0-32767) | `22993` |

**Demo:**
```bash
echo $PWD       # /tmp
echo $UID       # 1000 (or 0 for root)

sudo su
echo $UID       # 0 (now root)
```

---

## 2. `awk` — Text Processing Tool

`awk` processes text line by line, splitting each line into columns. It's like a mini programming language designed for text manipulation.

### Basic Syntax

```bash
awk '{print $1, $3}' file.txt
```
- `$1` = first column (fields separated by whitespace by default)
- `$2` = second column
- `$NF` = last column (NF = number of fields)
- `$0` = the entire line

### Demo from class

```bash
# Create test data
vim a.txt
# Content:
# 1 2 3 4 5
# (one line with 5 space-separated numbers)

awk '{print $1 $3}' a.txt
# Output: 13   (no space between)

awk '{print $1, $3}' a.txt
# Output: 1 3  (comma adds a space)

awk '{print $1, $5}' a.txt
# Output: 1 5
```

### Processing Multiple Files

```bash
cat b.txt
# 1:2:3:4:5

# Default delimiter is space; use -F to change it
awk -F: '{print $1, $5}' b.txt
# Output: 1 5
```

### Real-World: Extract IP Address from `ifconfig`

```bash
ifconfig eth0 | grep inet | grep -v inet6 | awk '{print $2}'
# Output: 172.23.127.163
```

Breaking down:
1. `ifconfig eth0` — show interface info for eth0
2. `| grep inet` — find the line with the IP address
3. `| grep -v inet6` — exclude the IPv6 line (`-v` = invert match)
4. `| awk '{print $2}'` — print the second field (the IP address)

**Demo output:**
```bash
root@DESKTOP-2HKG3QF:/tmp$ ifconfig eth0 | grep inet | grep -v inet6 | awk '{print $2}'
172.23.127.163
```

---

## 3. `$RANDOM` — Generating Random Numbers

```bash
echo $RANDOM
# Output: 2099 (different every time)

# Generate a random hash-like string using md5sum
echo $RANDOM | md5sum
# Output: f4b2950f8f5e465f29675e33d72517ae -

# Get first 8 characters of a random hash (useful for generating tokens)
echo $RANDOM | md5sum | cut -c 1-8
# Output: 40ed17d4
```

---

## 4. `read` — Read User Input in Scripts

```bash
read -p "Enter website name: " website
echo $website
```

**Demo:**
```bash
read -p "輸入網站名稱:" website
# User types: www.nqu.edu.tw

echo $website
# Output: www.nqu.edu.tw
```

The `-p` flag shows a prompt string before waiting for input.

---

## 5. `test` — Condition Testing

`test` evaluates a condition and returns exit code 0 (true) or 1 (false). It's the foundation of all if-statements in bash.

### File Tests

| Flag | Meaning |
|---|---|
| `-e file` | File exists (any type) |
| `-f file` | Is a regular file |
| `-d file` | Is a directory |
| `-r file` | Is readable |
| `-w file` | Is writable |
| `-x file` | Is executable |

**Demo:**
```bash
ls -l 1.jpg
# -rw-r--r-- 1 user user 86229 Mar 25 2025 1.jpg

test -r 1.jpg && test -w 1.jpg
echo $?   # 0 = both readable and writable ✓

test -r 1.jpg && test -x 1.jpg
echo $?   # 1 = not executable ✗

# OR logic: is it readable OR executable?
test -r 1.jpg || test -x 1.jpg
echo $?   # 0 = at least one is true
```

### Numeric Comparison Tests

| Flag | Meaning |
|---|---|
| `-eq` | Equal to |
| `-ne` | Not equal to |
| `-gt` | Greater than |
| `-lt` | Less than |
| `-ge` | Greater than or equal |
| `-le` | Less than or equal |

### File Existence Test (from class)

```bash
# File '8' exists, file '9' doesn't
test -e 8 && echo "file exists" || echo "file does not exist"
# Output: file exists

test -e 9 && echo "file exists" || echo "file does not exist"
# Output: file does not exist
```

---

## 6. Writing Bash Scripts

### Shebang Line

Every bash script starts with:
```bash
#!/usr/bin/bash
```
This tells the OS which interpreter to use. The `#!` is called a "shebang".

### Making a Script Executable

```bash
chmod +x script.sh
./script.sh
```

### If Statement

**Basic structure:**
```bash
if test condition
then
    # commands if true
else
    # commands if false
fi
```

### Demo: Compare Two Numbers

```bash
cat test1.sh
#!/usr/bin/bash

echo "$0"                           # Print script name
echo "total numbers you input: $#"  # Print argument count
n1=$1                               # First argument
echo "the first number: $n1"
n2=$2                               # Second argument
echo "the second number: $n2"

if test $n1 -gt $n2
then
    echo "$n1 is greater than $n2"
else
    echo "$n2 is greater than $n1"
fi
```

**Running it:**
```bash
chmod +x test1.sh
./test1.sh 10 15
# Output:
# ./test1.sh
# total numbers you input: 2
# the first number: 10
# the second number: 15
# 15 is greater than 10

./test1.sh 20 15
# 20 is greater than 15
```

### Check Root UID

```bash
#!/usr/bin/bash

if test $UID -eq 0; then
    echo "You are root now"
else
    echo "change to root first"
fi
```

This is a common guard clause in sysadmin scripts — many operations require root, so you check upfront.

---

## 7. For Loop

```bash
for i in {1..5}
do
    echo $i
done
```

**Output:** 1 2 3 4 5 (each on its own line)

### Loop Over Files in /tmp

```bash
#!/usr/bin/bash

for filename in $(ls /tmp)
do
    echo $filename
done
```

---

## 8. Full Network Info Script

The lecture showed a script that collects all network information for an interface:

```bash
#!/usr/bin/bash

read -p "interface name: " iname

ipv4=$(ifconfig $iname | grep inet | grep -v inet6 | awk '{print $2}')
mask=$(ifconfig $iname | grep inet | grep -v inet6 | awk '{print $4}')
default_route=$(ip route show | grep $iname | grep default | awk '{print $3}')
mac_addr=$(ifconfig $iname | grep ether | awk '{print $2}')

echo "ipv4 addr: $ipv4"
echo "network mask: $mask"
echo "default route: $default_route"
echo "mac address: $mac_addr"
```

**How to run:**
```bash
chmod +x network_info.sh
./network_info.sh
# interface name: eth0
# ipv4 addr: 172.23.127.163
# network mask: 255.255.240.0
# default route: 172.23.112.1
# mac address: 00:15:5d:cc:e3:87
```

Reference: https://blog.xgdn.com/25.html

---

## 9. Here Document (`<<EOF`) — Multi-line Input in Scripts

```bash
cat test3.sh
#!/usr/bin/bash

cat >> aaa <<EOF
test 123
ah
hello
EOF
```

This appends the lines between `<<EOF` and `EOF` into the file `aaa`. The `>>` means append (not overwrite).

**Use case:** Inject config blocks, SQL statements, or multi-line strings into files from within a script.

---

## 10. Summary Table

| Item | Meaning |
|---|---|
| `$1`, `$2` | Script arguments |
| `$#` | Number of arguments |
| `$0` | Script name |
| `$UID` | Current user's ID (0 = root) |
| `$RANDOM` | Random number |
| `awk '{print $2}'` | Print second column |
| `awk -F: '{print $1}'` | Use `:` as delimiter |
| `test -e file` | Test if file exists |
| `test $n1 -gt $n2` | Test if n1 > n2 |
| `read -p "prompt" var` | Read user input |
| `chmod +x script.sh` | Make script executable |
| `./script.sh arg1 arg2` | Run script with arguments |
