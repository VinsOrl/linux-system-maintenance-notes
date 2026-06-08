# Week 14 — Ansible Playbooks: Handlers, Variables & Notify
**Date: June 2**

References:
- https://github.com/stereomp3/note/blob/main/linux/111semester02/14.md#Ansible
- https://github.com/stereomp3/note/blob/main/linux/111semester02/15.md
- https://zhuanlan.zhihu.com/p/108288226

---

## 1. Ansible Playbooks — Introduction

**Ad-hoc commands** (from Week 13) are for quick, one-off tasks. **Playbooks** are the real-world way to use Ansible — they're YAML scripts that define a sequence of tasks to run on one or more servers.

**Think of it this way:**
- Ad-hoc = typing a command in the terminal
- Playbook = writing a shell script that runs many commands in order

### Playbook Structure

```yaml
---
- hosts: server1          # Which group from inventory to target
  remote_user: root       # Which user to run tasks as on the managed server
  tasks:
    - name: Description   # Human-readable task name (shown in output)
      module_name:        # Ansible module to use
        param: value      # Module parameters
```

---

## 2. First Playbook — Apache Setup

This playbook installs Apache2, creates test files, and starts the service.

```yaml
---
- hosts: server1
  remote_user: root
  tasks:
    - name: create new file           # 產生新檔案 (測試用)
      file: name=/tmp/newfile state=touch   # use file module to touch (create)

    - name: create new user           # 產生使用者 (測試用)
      user: name=test2 system=yes shell=/sbin/nologin  # Create a system user

    - name: install package           # 安裝 apache2 套件
      apt: name=apache2 state=present

    - name: copy configuration file
      copy: src=/root/ports.conf dest=/etc/apache2/ports.conf

    - name: start service             # 啟動 apache2 服務
      service: name=apache2 state=restarted
```

### Running the Playbook

```bash
ansible-playbook setup_httpd.yml
```

**Output from class:**
```
PLAY [server1] ***

TASK [Gathering Facts] ***
ok: [web]

TASK [create new file] ***
changed: [web]         ← file was created

TASK [create new user] ***
changed: [web]         ← user was created

TASK [install package] ***
changed: [web]         ← apache2 was installed

TASK [copy configuration file] ***
changed: [web]         ← config file was copied

TASK [start service] ***
changed: [web]         ← apache2 was restarted

PLAY RECAP ***
web : ok=6  changed=5  unreachable=0  failed=0
```

**Verify results:**
```
1. The file /tmp/newfile was created.
2. User test2 was created.
3. The server was installed, configured, and started normally.
```

---

## 3. The `ports.conf` File — Changing Apache Port

`ports.conf` at `/etc/apache2/ports.conf` controls which port Apache listens on.

**Default content:**
```
Listen 80
```

**Modified to port 8088:**
```
Listen 8088

<IfModule ssl_module>
     Listen 443
</IfModule>

<IfModule mod_gnutls.c>
     Listen 443
</IfModule>
```

Save this as `/root/ports.conf` on the controller. When the playbook runs the copy task, it pushes this file to the web server.

---

## 4. Testing the Server

After the playbook runs:
```bash
# Test from controller (silence all output, just return exit code)
curl -s http://web:8088 2>&1 >/dev/null; echo $?
# Output: 0 means success
```

**Exit codes for curl:**
| Exit Code | Meaning |
|---|---|
| `0` | Success — server responded |
| `7` | Failed to connect — server not listening on that port |

**If you get `7`**, the server isn't listening on 8088 yet. Common cause: config was copied but Apache wasn't restarted.

---

## 5. The Problem: Config Changed but Server Not Restarted

This is a very common real-world issue:

```bash
# Update ports.conf to port 8888
vim /root/ports.conf   # Change Listen 80 → Listen 8888

# Run the playbook again
ansible-playbook setup_httpd.yml
```

```bash
# Test - FAILS
curl -s http://web:8888 2>&1 >/dev/null; echo $?
# Output: 7   ← Connection refused!
```

**Why?** The playbook had `service: name=apache2 state=started`. The `started` state only starts the service if it's stopped — if it's already running, it does nothing. The config changed, but Apache didn't reload.

**The wrong fix:** Change `state=started` to `state=restarted`. But then Apache restarts on EVERY playbook run, even when nothing changed. That's unnecessary downtime.

**The right fix:** Use `notify` + `handlers`.

---

## 6. Handlers — Run Tasks Only When Something Changed

A **handler** is a special task that only runs when triggered by a `notify` statement, and only if the task that called it actually made a change.

```yaml
---
- hosts: server1
  remote_user: root
  tasks:
    - name: create new file
      shell: cmd=touch /tmp/newfile1 || /bin/true

    - name: create new user
      user: name=test3 system=yes shell=/sbin/nologin

    - name: install package
      apt: name=apache2 state=present

    - name: copy configuration file
      copy: src=/root/ports.conf dest=/etc/apache2/ports.conf
      notify: restart apache2            # ← Trigger this handler IF the file changed

    - name: start service
      service: name=apache2 state=started   # Only start if stopped

  handlers:
    - name: restart apache2              # ← Handler definition
      service: name=apache2 state=restarted
```

**How it works:**
1. If `ports.conf` is copied and the file content is **different** from what's already on the server → Ansible marks the task as "changed"
2. The `notify: restart apache2` fires because of the change
3. At the END of the playbook, the handler runs → Apache restarts
4. If the file content is **already identical** → task is "ok" (no change) → handler does NOT fire → no unnecessary restart

**Demo:**
```bash
# Change to port 6666
vim /root/ports.conf   # Listen 6666

ansible-playbook setup_httpd.yml

# Test
curl -s http://web:6666 2>&1 >/dev/null; echo $?
# Output: 0 ← Success!
```

This time it works because the handler was triggered.

---

## 7. Variables in Playbooks

Instead of hardcoding values, use variables to make playbooks reusable.

### Inline Variable in Command

```yaml
---
- hosts: server1
  remote_user: root
  tasks:
    - name: install new package
      apt: name={{ pkgname }}    # Variable placeholder
```

Run with variable passed on command line:
```bash
ansible-playbook input_param.yml -e "pkgname=vim"
ansible-playbook input_param.yml -e "pkgname=git"
```

### Variables Defined in Playbook (`vars:`)

```yaml
---
- hosts: server1
  vars:
    pkgname1: vsftpd
    pkgname2: joe
  tasks:
    - name: install multiple packages
      apt:
        name:
          - "{{ pkgname1 }}"
          - "{{ pkgname2 }}"
        state: present
```

> **Important:** Variables used as the first element of a value MUST be quoted: `"{{ var }}"`. Without quotes, YAML parser errors occur.

**Wrong (causes YAML error):**
```yaml
apt:
  name:
    - {{ pkgname1 }}   # WRONG — no quotes
```

**Correct:**
```yaml
apt:
  name:
    - "{{ pkgname1 }}"  # CORRECT
```

### Variables from External File (`vars_files:`)

```yaml
---
- hosts: server1
  vars_files:
    - vars_public.yml   # Load variables from this file
  tasks:
    - name: install apps
      apt:
        name: "{{ app1 }}"
        state: present
```

`vars_public.yml`:
```yaml
app1: openssh-server
app2: apache2
```

This separates your variables from your logic — good for reusing playbooks with different configurations.

---

## 8. `register` — Capture Command Output as Variable

```yaml
tasks:
  - name: check apache2 status
    shell: systemctl status apache2
    register: check_httpd          # Save output into variable 'check_httpd'
    ignore_errors: true            # Don't fail if service is stopped

  - name: show the status output
    debug:
      msg: "{{ check_httpd.stdout_lines }}"   # Print captured output
```

- `register: varname` — saves the task's output (stdout, stderr, return code) to a variable
- `check_httpd.stdout` — the raw output string
- `check_httpd.stdout_lines` — the output split into a list of lines (easier to read)
- `ignore_errors: true` — continue even if this task fails (e.g., service is stopped)

---

## 9. Full Production Playbook (`test4.yml`)

```yaml
---
- hosts: server1
  remote_user: root
  tasks:
    - name: create new file
      shell: cmd="touch /tmp/newfile1 || /bin/true"

    - name: create new user
      user: name=test3 system=yes shell=/sbin/nologin

    - name: install package
      apt: name=apache2 state=present

    - name: check apache2 status
      shell: systemctl status apache2
      register: check_httpd
      ignore_errors: true

    - name: show something
      debug:
        msg: "{{ check_httpd.stdout_lines }}"

    - name: copy configuration file
      copy: src=/root/ports.conf dest=/etc/apache2/ports.conf
      notify: restart apache2

    - name: start service
      service: name=apache2 state=started

  handlers:
    - name: restart apache2
      service: name=apache2 state=restarted
```

This combines everything: task execution, status capture, debug output, conditional restart via handler.

---

## 10. Ansible Modules Quick Reference

| Module | Common Usage |
|---|---|
| `file` | Create/delete files and directories |
| `user` | Create/delete system users |
| `apt` | Install/remove packages (Ubuntu/Debian) |
| `yum` / `dnf` | Install/remove packages (RHEL/CentOS) |
| `copy` | Push files from controller to managed node |
| `fetch` | Pull files from managed node to controller |
| `service` | Start/stop/restart services |
| `shell` | Run shell commands (with pipes, variables) |
| `command` | Run simple commands (no shell features) |
| `debug` | Print messages/variables in output |
| `template` | Copy Jinja2 template files with variable substitution |

---

## 11. `debug` Module — Print Variables

```yaml
- name: print something
  debug:
    msg: "The result was: {{ some_variable }}"
```

Useful for troubleshooting playbooks — print variable values at any point.

---

## 12. Summary Table

| Command/Concept | Purpose |
|---|---|
| `ansible-playbook file.yml` | Run a playbook |
| `ansible-playbook file.yml -e "var=val"` | Pass variable at runtime |
| `state=started` | Start service only if stopped |
| `state=restarted` | Always restart service |
| `state=present` | Ensure package is installed |
| `state=absent` | Ensure package is removed |
| `notify: handler_name` | Trigger handler if task changed |
| `handlers:` | Define conditional tasks |
| `vars:` | Define inline variables |
| `vars_files:` | Load variables from external YAML file |
| `register: varname` | Capture task output to variable |
| `ignore_errors: true` | Continue playbook even if task fails |
| `debug: msg: "{{ var }}"` | Print variable value in output |
