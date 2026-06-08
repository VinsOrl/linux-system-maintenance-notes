# Week 2 — ACL, File Permissions & User Management
**Date: March 3**

---

## 1. Automatic Operation and Maintenance Tools (Reference Links)

The lecture introduced tools for automated Linux system management:
- **JumpServer**: https://jumpserver.org/ — an open-source bastion host / jump server for auditing and managing remote SSH sessions
- Student notes reference: https://hackmd.io/@Shain120/HkQjMof7xl

---

## 2. Traditional Linux File Permissions (Review)

Before understanding ACL, you need to understand the default permission system.

Every file/directory has three permission groups:
| Group | Who |
|---|---|
| **Owner** (u) | The user who owns the file |
| **Group** (g) | Members of the file's assigned group |
| **Others** (o) | Everyone else |

Each group gets three permission bits:
| Symbol | Permission | Meaning |
|---|---|---|
| `r` | Read | Can view the file content |
| `w` | Write | Can modify the file |
| `x` | Execute | Can run the file / enter the directory |

**Example:**
```
-rw-r--r-- 1 root root 0 Mar 3 10:44 a.txt
```
- Owner (`root`): read + write
- Group (`root`): read only
- Others: read only

**The problem:** What if you have a directory shared by many people, and one specific user needs a different permission? The basic system can't do that — it only supports owner/group/others. That's exactly why ACL was invented.

---

## 3. What is ACL? (Access Control List)

**ACL = Access Control List**

ACL lets you set permissions for *individual users or groups* beyond the standard owner/group/others. It's the solution to: "I want user `aming` to have read access to this directory, but `aming` is not the owner and not in the group."

### ACL Control Types

- **User ACL:** Set permissions for a specific user (e.g., `user:aming:r--`)
- **Group ACL:** Set permissions for a specific group (e.g., `group:devteam:rwx`)
- **Mask:** The maximum effective permissions for named users/groups. Think of it as a cap — even if you grant rwx to a user, if the mask is `r--`, they only get read.
- **Default ACL:** When applied to a directory, new files/directories created inside it will inherit these ACL rules automatically.

### Key ACL Commands

```bash
# View ACL on a file/directory
getfacl filename

# Set ACL — give user 'aming' read permission on /data
setfacl -m u:aming:r /data

# Set ACL — give group 'devteam' read+write permission
setfacl -m g:devteam:rw /data

# Remove specific user's ACL
setfacl -x u:aming /data

# Remove all ACL entries (back to standard permissions)
setfacl -b /data

# Set default ACL on a directory (new files inherit this)
setfacl -d -m u:aming:r /data
```

> **Think of it like this:** Standard permissions = a building with one keycard level. ACL = a building where you can give specific people access to specific rooms regardless of their department.

---

## 4. File Attributes with `chattr` and `lsattr`

Beyond permissions, Linux also has **file attributes** that can lock files even from `root`. This is useful for protecting critical config files.

### `lsattr` — Display File Attributes

```bash
lsattr filename
# Example output:
# ----i--------e-- a.txt
```

The letters show which attributes are active. `i` means immutable (locked).

### `chattr` — Change File Attributes

```bash
# Lock a file — even root cannot delete or modify it
chattr +i filename

# Unlock the file
chattr -i filename

# Allow only appending (cannot delete or overwrite, only add)
chattr +a filename
```

**Attribute meanings:**
| Flag | Meaning |
|---|---|
| `+i` | **Immutable** — no delete, no rename, no write, no link. Even root is blocked. |
| `+a` | **Append only** — can only add content, not overwrite or delete. Good for log files. |
| `-i` | Remove the immutable flag |

**Demo from class:**
```bash
chattr +i a.txt
rm a.txt
# Error: cannot remove 'a.txt': Operation not permitted

chattr -i a.txt
rm a.txt
# Success — file removed
```

> **Real-world use:** Protect `/etc/passwd` or `/etc/shadow` with `+i` so even a compromised root account can't modify them. Only an admin who knows about `chattr -i` can undo it.

---

## 5. Checking If a User Account Exists

A practical question from the lecture: **"How do you check if a user exists on Linux using a single command? If they exist, show 1; otherwise show 0."**

### Method 1: grep + /etc/passwd + exit code trick

```bash
cat /etc/passwd | grep "benny" > /dev/null && echo 1 || echo 0
```

How it works:
1. `cat /etc/passwd` — reads the user database file
2. `| grep "benny"` — searches for the username
3. `> /dev/null` — hides the output (we don't want it printed, just want the exit code)
4. `&& echo 1` — if grep found it (exit code 0 = success), print 1
5. `|| echo 0` — if grep didn't find it (exit code 1 = failure), print 0

**Example:**
```bash
cat /etc/passwd | grep "benny" > /dev/null && echo 1 || echo 0
# Output: 1   (benny exists)

cat /etc/passwd | grep "benny33" > /dev/null && echo 1 || echo 0
# Output: 0   (benny33 does not exist)
```

### Method 2: `id` command

```bash
id benny
# Output: uid=1013(benny) gid=1014(benny) groups=1014(benny)

id benny33
# Output: id: 'benny33': no such user
```

### Method 3: `getent passwd`

```bash
getent passwd benny
# Output: benny:x:1013:1014::/home/benny:/bin/sh

getent passwd benny33
# (no output — user doesn't exist)
```

`getent` queries the Name Service Switch (NSS) database, which includes both `/etc/passwd` and LDAP/NIS if configured. More reliable on enterprise systems.

### Understanding `$?` — Exit Code Variable

```bash
cat /etc/passwd | grep "benny"
echo $?     # Output: 0 (success — found)

cat /etc/passwd | grep "benny33"
echo $?     # Output: 1 (failure — not found)
```

`$?` holds the exit code of the last command:
- `0` = success / true
- Non-zero (like `1`) = failure / false

This is how `&&` and `||` work in bash.

---

## 6. The `stat` Command — Detailed File Metadata

```bash
stat a.txt
```

**Output from class:**
```
File: a.txt
Size: 3       Blocks: 8     IO Block: 4096   regular file
Device: 803h/2051d    Inode: 1048614    Links: 1
Access: (0644/-rw-r--r--)  Uid: (0/ root)   Gid: (0/ root)
Access: 2026-03-03 10:44:16.235608201 +0800
Modify: 2025-05-06 11:13:41.045011434 +0800
Change: 2025-05-06 11:13:41.045011434 +0800
Birth:  2025-05-06 10:59:35.386941475 +0800
```

Three important timestamps:
| Timestamp | What changes it |
|---|---|
| **Access (atime)** | Whenever the file is read |
| **Modify (mtime)** | Whenever file *content* is changed |
| **Change (ctime)** | Whenever file *metadata* (permissions, name) changes |

---

## 7. User Management — `sudo su` vs `sudo su -`

This is a common confusion point. Both switch you to root, but the **environment** they load is different.

```bash
sudo su       # Switch to root but KEEP current user's environment
sudo su -     # Switch to root and LOAD root's full environment
```

**Demo:**
```bash
sudo su
echo $PATH
# Output: /sbin:/bin:/usr/sbin:/usr/bin  (limited path)

sudo su -
echo $PATH
# Output: /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/root/bin
```

**Why does this matter?**
- `sudo su` keeps your PATH, home dir, and env vars — root's special tools in `/usr/local/sbin` might not be accessible
- `sudo su -` simulates a full root login — you get root's full PATH and configuration

> **Rule of thumb:** If you need to run root tools or scripts reliably, always use `sudo su -`.

---

## 8. Password Hashing with `openssl passwd`

The lecture also showed how Linux stores passwords as hashes, not plaintext.

```bash
# Generate a hash for the password "123456"
openssl passwd -1 "123456"
# Output: $1$NKUnXRXj$NfsD1A.o1B71hvFD09Ib8/

# Generate with a specific salt (reproducible result)
openssl passwd -1 -salt "abcdefg" "123456"
# Output: $1$abcdefg$a3UbImglR4PCA3x7DvwMX.
```

**What is a salt?** It's a random string added to the password before hashing, so two users with the same password end up with different hashes. This prevents rainbow table attacks.

The format `$1$...$...` means:
- `$1$` = MD5 hashing algorithm
- The middle part = the salt
- The last part = the actual hash

---

## 9. Adding a User to the sudo Group

```bash
sudo usermod -G sudo benny
# Now benny can run sudo commands

id benny
# Output: uid=1013(benny) gid=1014(benny) groups=1014(benny),27(sudo)
```

The `27(sudo)` confirms benny is now in the sudo group.

---

## 10. Summary Table

| Command | Purpose |
|---|---|
| `getfacl file` | View ACL permissions |
| `setfacl -m u:user:rwx file` | Set ACL for a user |
| `lsattr file` | View special file attributes |
| `chattr +i file` | Lock file (immutable, even root can't modify) |
| `chattr -i file` | Unlock file |
| `getent passwd username` | Check if user exists |
| `id username` | Show user's UID/GID/groups |
| `stat file` | Show detailed file metadata/timestamps |
| `sudo su -` | Switch to root with full root environment |
| `openssl passwd -1 "pass"` | Hash a password (MD5) |
| `usermod -G sudo username` | Add user to sudo group |
