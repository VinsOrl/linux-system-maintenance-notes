# Week 1 — Linux Basics & Vim Editor
**Date: Feb 24**

---

## 1. Checking Your Linux System Info

When you first log into a Linux machine, you often want to know *what version you're running* and *what kernel is active*. There are two key commands for this.

### `uname` — Print System Information

```bash
uname -a
```

The `-a` flag means "all" — it prints everything at once: the kernel name, hostname, kernel release, kernel version, machine hardware, and OS.

**Example output from class:**
```
Linux kelvinadmin 7.0.0-15-generic #15-Ubuntu SMP PREEMPT_DYNAMIC Wed Apr 22 16:06:43 UTC 2026 x86_64 GNU/Linux
```

Let's break this down:
| Field | Meaning |
|---|---|
| `Linux` | OS name |
| `kelvinadmin` | hostname (computer's name on the network) |
| `7.0.0-15-generic` | kernel version |
| `x86_64` | 64-bit architecture |
| `GNU/Linux` | OS type |

To get **just the kernel version** (useful in scripts):
```bash
uname -r
# Output: 7.0.0-15-generic
```

---

### `cat /etc/issue` — See Ubuntu Version

```bash
cat /etc/issue
# Output: Ubuntu 26.04 LTS
```

`/etc/issue` is a plain text file that shows the OS name and version. It's displayed before login on the terminal. This is different from `uname` — it tells you the *distribution version* (Ubuntu 26.04), not the kernel version.

**Think of it this way:** `uname -r` is the engine version; `/etc/issue` is the car model.

---

### Where to check the Linux Kernel officially

Reference: [https://www.kernel.org/](https://www.kernel.org/)

This is the official site for Linux kernel source code and release notes. You can compare your kernel version here to see how up-to-date you are.

---

## 2. Vim — The Terminal Text Editor

Vim is a powerful editor that runs entirely inside the terminal — no mouse needed. It's essential for Linux administration because servers often don't have a GUI.

### Vim's Three Modes

Vim has modes, which confuses beginners because typing doesn't do what you expect until you know what mode you're in.

```
                   [ Run vim command ]
                          ↓
                    Normal Mode
              (Main: move cursor/edit text)
             ↙              ↘
     Press a, i, or o    Press : or /
             ↓                  ↓
       Insert Mode         Command-line Mode
    (Main: type text)  (Main: search/replace/save/quit)
       Press Esc              Press Esc
             ↘              ↙
               Back to Normal
```

### Mode Summary

| Mode | How to enter | What you can do |
|---|---|---|
| **Normal** | Default / press `Esc` | Move cursor, delete, copy, paste |
| **Insert** | Press `i`, `a`, or `o` | Type text freely |
| **Command-line** | Press `:` or `/` | Save, quit, search, replace |

### Key Commands

**From Normal Mode:**
- `i` → enter Insert before cursor
- `a` → enter Insert after cursor
- `o` → open new line below and enter Insert

**From Command-line (press `:` first):**
- `:w` → save (write) the file
- `:q` → quit
- `:wq` → save and quit
- `:q!` → force quit without saving

**From Command-line (press `/` first):**
- `/word` → search for "word" forward

### Practical Demo from Class

```bash
vim hi.txt      # open/create file named hi.txt
```
- Press `i` to enter Insert mode
- Type your content (e.g., `111210556`)
- Press `Esc` to return to Normal mode
- Type `:wq` to save and quit

```bash
cat hi.txt
# Output: 111210556
```

> **Pro tip:** If you accidentally press something weird and Vim is in a strange state, just keep pressing `Esc` until you're back in Normal mode. Then use `:q!` to escape without saving.

---

## 3. The `file` Command — Identify File Type

```bash
file hi.txt
# Output: hi.txt: ASCII text
```

```bash
file zip        # (run from /usr/bin/)
# Output: ELF 64-bit LSB pie executable, x86-64 ...
```

The `file` command reads the file's "magic bytes" — the first few bytes that tell the OS what kind of file it is. This is more reliable than just looking at the file extension.

- `ASCII text` = plain text file
- `ELF 64-bit` = a compiled binary executable (a program)

---

## 4. Summary

| Command | Purpose |
|---|---|
| `uname -a` | Show all system info |
| `uname -r` | Show just the kernel version |
| `cat /etc/issue` | Show Ubuntu/distro version |
| `vim filename` | Open file in Vim editor |
| `file filename` | Show what type of file it is |
