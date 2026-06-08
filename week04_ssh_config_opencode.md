# Week 4 — SSH Configuration & OpenCode AI Tool
**Date: March 17**

---

## 1. SSH — Checking Open Ports with `netstat`

Before diving into SSH, you often need to know what ports are open on your machine.

### Install `net-tools` (provides `netstat`)

On newer Ubuntu, `netstat` is not installed by default:
```bash
sudo apt install net-tools
```

### `netstat -tunlp` — View Listening Ports

```bash
sudo netstat -tunlp
```

Flags explained:
| Flag | Meaning |
|---|---|
| `-t` | Show TCP connections |
| `-u` | Show UDP connections |
| `-n` | Show IP addresses as numbers (don't resolve hostnames — faster) |
| `-l` | Only show LISTENING ports |
| `-p` | Show the process name/PID that owns the socket |

**Output from class:**
```
Proto Recv-Q Send-Q Local Address    Foreign Address  State    PID/Program name
tcp        0      0 127.0.0.53:53    0.0.0.0:*        LISTEN   487/systemd-resolvd
tcp        0      0 0.0.0.0:22       0.0.0.0:*        LISTEN   1/init
tcp        0      0 127.0.0.1:631    0.0.0.0:*        LISTEN   1232/cupsd
```

- **Port 22** (0.0.0.0:22) = SSH is listening on all interfaces ✓
- **Port 53** = DNS resolver
- **Port 631** = CUPS print service, only on localhost

> **Key reading tip:** `0.0.0.0:22` means SSH accepts connections from ANY IP. `127.0.0.1:631` means CUPS only accepts connections from the local machine.

---

## 2. SSH — Running Commands Remotely

You don't have to start a full interactive session — you can run a single command over SSH and get the output back:

```bash
ssh -p 2222 user@192.168.164.138 ls /tmp
```

- `-p 2222` = connect to port 2222 (default is 22)
- `ls /tmp` = the command to run on the remote machine

The output is printed locally. The SSH session then closes automatically.

---

## 3. SSH Server Configuration — `/etc/ssh/sshd_config`

The SSH server's behavior is controlled by `/etc/ssh/sshd_config`. This is one of the most important config files in Linux system administration.

```bash
sudo vim /etc/ssh/sshd_config
```

### Important Settings

```
# Allow root to log in via SSH
PermitRootLogin yes

# Allow password authentication (vs key-only)
PasswordAuthentication yes

# Change default port from 22 to something else (security through obscurity)
Port 2222
```

**After changing `sshd_config`, you MUST restart SSH:**
```bash
sudo systemctl restart ssh
# or
sudo service ssh restart
```

**PermitRootLogin options:**
| Value | Behavior |
|---|---|
| `yes` | Root can log in with password or key |
| `no` | Root cannot SSH in at all |
| `prohibit-password` | Root can only log in with SSH keys, not password |
| `without-password` | Same as prohibit-password (older syntax) |

> **Security tip:** Never set `PermitRootLogin yes` on a public-facing server. Use a regular user + sudo, or at most `prohibit-password` (key-only root access).

---

## 4. OpenCode — AI Coding Tool in the Terminal

The lecture introduced **OpenCode** (https://opencode.ai/), an AI-powered terminal tool that can write code, install software, and interact with your system through natural language.

### Installation

```bash
sudo apt update
sudo apt install curl
curl -fsSL https://opencode.ai/install | bash
```

After installation, close the terminal and open a new one (so PATH is updated).

**Demo from class — installation output:**
```
Installing opencode version: 1.2.27
[████████████████████] 100%
Successfully added opencode to $PATH in /home/user/.bashrc

 opencode

OpenCode includes free models, to start:
  cd <project>   # Open directory
  opencode       # Run command
```

### OpenCode Commands

| Command | Purpose |
|---|---|
| `opencode` | Start the AI assistant in the current directory |
| `/connect` | Select an AI model provider (e.g., Anthropic, OpenAI) |
| `/models` | Switch between available AI models |
| `/exit` | Exit OpenCode |

### OpenCode Configuration

The lecture showed setting up a `preferences.md` file so OpenCode remembers your settings between sessions:

**Location:** `~/.config/opencode/skills/preferences.md`

```markdown
- Use Chinese in responses
- sudo password is "user"
- Remember these settings every new session
```

### Assignment from Lecture

> "Use OpenCode to install Apache2, then generate a webpage that displays the current date and time. Once completed, it can be viewed directly in a browser."

Steps:
```bash
# Install git and clone skills
sudo apt install git
git clone https://github.com/anthropics/skills.git

# Create OpenCode skills folder
mkdir -p ~/.config/opencode/skills

# Start OpenCode and let AI handle the rest
cd ~
opencode
# Then type: "Install Apache2 and create a time.php page"
```

### OpenCode + MCP (Browser Automation)

The lecture also showed an MCP (Model Context Protocol) extension that allows OpenCode to control Google Chrome:
- After adding the MCP, you can ask: *"Open www.baidu.com and search for the president of National Kinmen University"*
- OpenCode will actually open the browser and perform the search

Reference video: https://youtu.be/2rcJdFuNbZQ?si=-vasrnJFFgt2e3Sw

---

## 5. The `curl` Command — Making HTTP Requests

`curl` is essential for testing web servers and APIs from the terminal.

### Basic Usage

```bash
# Fetch a webpage (shows HTML)
curl http://192.168.164.139

# Just check the HTTP status code (200 = OK, 404 = Not Found, etc.)
curl -o NUL -s -w "%{http_code}" http://192.168.164.139
```

Breaking down the status code check:
| Flag | Meaning |
|---|---|
| `-o NUL` | Discard the response body (Windows: NUL, Linux: /dev/null) |
| `-s` | Silent mode (no progress bar) |
| `-w "%{http_code}"` | Print the HTTP status code after the request |

**HTTP Status Code Reference:**
| Code | Meaning |
|---|---|
| `200` | OK — everything worked |
| `301/302` | Redirect |
| `400` | Bad Request |
| `401` | Unauthorized |
| `403` | Forbidden |
| `404` | Not Found |
| `500` | Internal Server Error |

**From the demo in class (picture 2 from Week 5):**
```
HTTP 回應狀態碼 (HTTP Response Status Codes)
1. 資訊回應 (100–199) — Informational
2. 成功回應 (200–299) — Success
3. 重新導向訊息 (300–399) — Redirection
4. 用戶端錯誤回應 (400–499) — Client Error
5. 伺服器錯誤回應 (500–599) — Server Error
```

---

## 6. GitHub Copilot Skills Integration

The lecture also referenced the Anthropic skills repository for AI-assisted development:

```bash
sudo apt install git
git clone https://github.com/anthropics/skills.git
```

This provides templates and skill definitions that help AI tools better understand your codebase context.

---

## 7. Summary Table

| Command | Purpose |
|---|---|
| `sudo apt install net-tools` | Install netstat |
| `sudo netstat -tunlp` | Show all listening ports with process info |
| `ssh -p 2222 user@ip command` | Run a command on remote machine via SSH |
| `sudo vim /etc/ssh/sshd_config` | Edit SSH server config |
| `PermitRootLogin yes` | Allow root SSH login (in sshd_config) |
| `sudo systemctl restart ssh` | Apply SSH config changes |
| `curl -s -o /dev/null -w "%{http_code}" URL` | Check HTTP status code |
| `curl -fsSL URL \| bash` | Download and run an install script |
