# Week 7 — ngrok, Frontend/Backend Separation & Python UV
**Date: April 14**

---

## 1. ngrok — Exposing Local Servers to the Internet

**ngrok** turns your local machine into a publicly accessible server through a secure tunnel. It's incredibly useful for:
- Showing your local website to someone without deploying
- Testing webhooks (e.g., payment gateway callbacks)
- Remote SSH access without port forwarding

Website: https://ngrok.com/

### How ngrok Works (Concept)

```
Your PC (localhost:80)
        ↕ encrypted tunnel
     ngrok servers
        ↕
  Public URL (https://xxxx.ngrok-free.app)
        ↕
  Anyone on the internet
```

Without ngrok, your router blocks external traffic. ngrok bypasses this by having your machine *initiate* an outbound connection to ngrok's servers — routers always allow outbound connections.

---

## 2. Installing ngrok

```bash
curl -sSL https://ngrok-agent.s3.amazonaws.com/ngrok.asc \
  | sudo tee /etc/apt/trusted.gpg.d/ngrok.asc >/dev/null \
  && echo "deb https://ngrok-agent.s3.amazonaws.com bookworm main" \
  | sudo tee /etc/apt/sources.list.d/ngrok.list \
  && sudo apt update \
  && sudo apt install ngrok

# Verify installation
ngrok --version
```

---

## 3. Setting Up ngrok Auth Token

You need a free ngrok account to get your auth token. Register at https://ngrok.com/

```bash
ngrok config add-authtoken 1eX7roG7bSj0N9bpsu9GMjSnZoW_4NQewnN6tDquxBVZFfHUe
# (use your own token from the ngrok dashboard)
```

**Output:**
```
Authtoken saved to configuration file: /home/user/.config/ngrok/ngrok.yml
```

---

## 4. Exposing HTTP (Port 80) to the Internet

Make sure Apache is running first, then:

```bash
ngrok http 80
```

**ngrok status screen:**
```
Session Status    online
Account           Chih-Heng Ke (Plan: Free)
Version           3.37.6
Region            Japan (jp)
Web Interface     http://127.0.0.1:4040
Forwarding        https://6f4e-118-163-251-186.ngrok-free.app -> http://localhost:80

Connections    ttl  opn  rt1  rt5  p50  p90
               0    0    0.00 0.00 0.00 0.00
```

Now ANYONE can access your Apache server at `https://6f4e-118-163-251-186.ngrok-free.app`.

The class demo showed the Apache default page being accessible from the public URL, and on the local side at `192.168.164.139`, the same files were visible:
```
Index of /
Name          Last modified     Size
test.php      2026-03-31 11:36   21
testdb.php    2026-03-31 11:52  536
time.php      2026-03-31 11:39  1.4K
time2.php     2026-03-31 11:47  2.4K
```

---

## 5. Exposing SSH via ngrok TCP Tunnel

You can also tunnel SSH — useful for accessing machines behind NAT:

```bash
ngrok tcp 22
```

**Output:**
```
Forwarding    tcp://0.tcp.jp.ngrok.io:18015 -> localhost:22
```

Now you can SSH into your machine from anywhere:
```bash
# From another machine anywhere in the world:
ssh -p 18015 user@0.tcp.jp.ngrok.io
```

**Note:** The free plan only allows one concurrent ngrok agent. Running `ngrok tcp 22` while `ngrok http 80` is active will fail with:
```
ERROR: authentication failed: Your account is limited to 1 simultaneous ngrok agent session.
```

Reference: https://dev.to/ctkqiang/yong-ngrok-ssh-shi-xian-gong-wang-yuan-cheng-kong-zhi-dian-nao-42an

---

## 6. Frontend/Backend Separation — PHP + MySQL + HTML

This was a major topic: **modern web architecture** where the frontend and backend communicate through a JSON API, instead of PHP directly rendering HTML.

### Traditional Architecture (Old Way)
```
Browser → PHP renders HTML + fetches data → Returns full HTML page
```

### Modern Separated Architecture
```
Browser → fetches index.html (static)
Browser → JavaScript calls api.php → Returns JSON
Browser → JavaScript populates the page with JSON data
```

### Why Separate?

| Benefit | Explanation |
|---|---|
| **Flexibility** | Can replace frontend with React/Vue/mobile app without changing the backend API |
| **Reduced server load** | Server only sends data (JSON), not full HTML pages |
| **Separation of concerns** | Frontend devs work on UI, backend devs work on data logic — independently |

---

### Full Demo: User List Management System

#### Step 1 — Database Setup

```sql
CREATE DATABASE demo_db;
USE demo_db;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    email VARCHAR(50) NOT NULL
);

INSERT INTO users (name, email) VALUES ('張三', 'zhang@example.com'), ('李四', 'li@example.com');
```

#### Step 2 — Backend API (`api.php`)

This file returns JSON data — it does NOT produce any HTML.

```php
<?php
header("Content-Type: application/json");
header("Access-Control-Allow-Origin: *");   // Allow cross-origin requests

$servername = "127.0.0.1";
$username = "root";
$password = "12345678";
$dbname = "demo_db";

$conn = new mysqli($servername, $username, $password, $dbname);

if ($conn->connect_error) {
    die(json_encode(["error" => "Connection failed"]));
}

$sql = "SELECT * FROM users";
$result = $conn->query($sql);

$users = [];
while ($row = $result->fetch_assoc()) {
    $users[] = $row;
}

echo json_encode($users);
$conn->close();
?>
```

**What this returns when you visit `/api.php`:**
```json
[
  {"id": "1", "name": "張三", "email": "zhang@example.com"},
  {"id": "2", "name": "李四", "email": "li@example.com"}
]
```

#### Step 3 — Frontend (`index.html`)

The frontend is pure HTML + JavaScript. It has no PHP.

```html
<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <title>使用者列表 (User List)</title>
    <style>
        body { font-family: sans-serif; padding: 20px; }
        table { width: 100%; border-collapse: collapse; margin-top: 20px; }
        th, td { border: 1px solid #ddd; padding: 10px; text-align: left; }
        th { background-color: #f4f4f4; }
    </style>
</head>
<body>
    <h2>使用者列表</h2>
    <button onclick="loadUsers()">讀取資料 (Load Data)</button>

    <table id="userTable">
        <thead>
            <tr>
                <th>ID</th>
                <th>姓名 (Name)</th>
                <th>Email</th>
            </tr>
        </thead>
        <tbody></tbody>
    </table>

    <script>
        async function loadUsers() {
            try {
                const response = await fetch('api.php');   // Call backend API
                const data = await response.json();        // Parse JSON

                const tbody = document.querySelector('#userTable tbody');
                tbody.innerHTML = '';   // Clear old data

                // Build table rows from JSON data
                data.forEach(user => {
                    const row = `<tr>
                        <td>${user.id}</td>
                        <td>${user.name}</td>
                        <td>${user.email}</td>
                    </tr>`;
                    tbody.innerHTML += row;
                });
            } catch (error) {
                console.error('Fetch failed:', error);
            }
        }
    </script>
</body>
</html>
```

#### The Workflow

```
1. User opens index.html in browser
2. User clicks "Load Data" button
3. JavaScript calls fetch('api.php')
4. api.php queries MySQL and returns JSON
5. JavaScript parses JSON, builds table rows
6. Table updates in real-time without page reload
```

---

## 7. `uv` — Modern Python Package Manager

Near the end of the class, the lecture introduced `uv`, a new ultra-fast Python package/project manager from Astral.

Reference: https://docs.astral.sh/uv/getting-started/installation/

### Installation

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### Why use `uv` instead of `pip`?

- **Much faster** than pip (written in Rust)
- Handles virtual environments automatically
- Manages Python versions too
- Lockfile support for reproducible installs

### Basic Usage

```bash
# Create a new project with Python 3.12
uv init myproject --python=3.12
cd myproject
uv sync               # Create virtual environment and install dependencies

# Activate the virtual environment
source .venv/bin/activate

# Install a package
uv pip install redis

# Install packages from requirements.txt
uv pip install -r requirements.txt
```

---

## 8. Summary Table

| Command | Purpose |
|---|---|
| `sudo apt install ngrok` | Install ngrok |
| `ngrok config add-authtoken TOKEN` | Configure your ngrok account |
| `ngrok http 80` | Expose local port 80 to internet |
| `ngrok tcp 22` | Expose SSH to internet |
| `ngrok --version` | Check ngrok version |
| `curl -LsSf https://astral.sh/uv/install.sh \| sh` | Install uv |
| `uv init project --python=3.12` | Create new Python project |
| `uv sync` | Set up virtual environment |
| `uv pip install package` | Install Python package |
