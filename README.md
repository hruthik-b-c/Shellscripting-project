# 🐚 Shell Script Automation Collection

A collection of important automation shell scripts for common Linux administration tasks, including a menu-driven project that combines multiple automation workflows using functions and case statements.

---

## 📋 Table of Contents

- [Scripts Overview](#scripts-overview)
- [Prerequisites](#prerequisites)
- [Usage](#usage)
- [Individual Scripts](#individual-scripts)
- [Menu-Driven Project](#menu-driven-project)
- [Notes](#notes)

---

## Scripts Overview

| # | Script | Description |
|---|--------|-------------|
| 1 | Deploy Application | Deploy to dev/test/production environments using positional parameters |
| 2 | Copy Files | Copy all files from one folder to another |
| 3 | Create User | Auto-create a user if not already present |
| 4 | Check/Install Tool | Check if a tool exists; install it if missing |
| 5 | Delete Tool | Remove a tool if it is installed |
| 6 | Manage Service | Check, start, or stop a system service |
| 7 | Check Website | Ping a website to verify reachability |
| 8 | Check Service Status | Verify if a service is currently running |
| 9 | Disk Usage Alert | Alert when disk usage exceeds 95% |
| 10 | Bulk Add Users | Create multiple users from a `.txt` file |
| 11 | Password Retry | Allow password entry with a 3-attempt limit |
| 12 | Delete Users | Remove all non-default users from the system |
| 13 | Add Users via Loop | Add multiple users interactively using a for loop |

---

## Prerequisites

- Linux-based OS (Ubuntu/Debian recommended)
- Bash shell
- `sudo` privileges for user management, package installation, and service control

---

## Usage

Make any script executable before running:

```bash
chmod +x script_name.sh
```

Then run it:

```bash
./script_name.sh [arguments]
```

---

## Individual Scripts

### 1. Deploy Application
Deploys an application to the specified environment.

```bash
./deploy.sh <environment>
# environment: development | test | production
```

---

### 2. Copy Files Between Folders
Copies all files recursively from a source to a destination directory.

```bash
./copy_files.sh <source_dir> <destination_dir>
```

---

### 3. Create User Automatically
Creates a new user only if they don't already exist.

```bash
./create_user.sh <username> <password>
```

---

### 4. Check / Install a Tool
Checks if a tool is installed; installs it via `apt` if not found.

```bash
./check_install_tool.sh <tool_name>
```

---

### 5. Delete a Tool
Removes a tool if it is currently installed.

```bash
./delete_tool.sh <tool_name>
```

---

### 6. Manage a Service
Checks if a service exists and starts or stops it as needed.

```bash
./manage_service.sh <service_name> <start|stop>
```

---

### 7. Check Website Reachability
Pings a website to check if it is reachable.

```bash
./check_website.sh <website_url>
```

---

### 8. Check If a Service Is Running
Verifies whether a given service is currently active.

```bash
./check_service_status.sh <service_name>
```

---

### 9. Disk Usage Alert
Checks disk usage and prints an alert if it exceeds 95%.

```bash
./disk_usage_alert.sh
```

---

### 10. Bulk Add Users from File
Reads usernames from a `.txt` file (one per line) and creates each user.

```bash
./bulk_add_users.sh
# You will be prompted to enter the filename
```

**Example `users.txt`:**
```
alice
bob
charlie
```

---

### 11. Password Retry (3 Attempts)
Prompts for a password and allows up to 3 attempts before locking out.

```bash
./password_retry.sh
```

---

### 12. Delete All Non-Default Users
Deletes all system users (UID 1000–60000) except the specified default user.

```bash
./delete_users.sh
# You will be prompted to enter the default username to keep
```

---

### 13. Add Users via For Loop
Interactively adds 5 users via a for loop, skipping any that already exist.

```bash
./add_users_loop.sh
```

---

## Menu-Driven Project

A single script that combines multiple automation tasks into an interactive menu using **functions** and a **case statement**.

### Features
- ✅ Create a new user
- ✅ Install a tool via `apt`
- ✅ Backup a directory
- ✅ Check current disk usage

### Run

```bash
./menu_automation.sh
```

### Menu Preview

```
menu driven for shell script tasks
1. Create user
2. Install tools
3. Backup a directory
4. Check disk usage

enter the choice:
```

---

## Notes

- Default password for bulk-created users is `123` — **change this in production**.
- Scripts redirect verbose output to `/dev/null` using `&>/dev/null` to keep the terminal clean.
- Tested on Ubuntu. Package manager commands use `apt`; adjust for other distros (e.g., `yum`, `dnf`).
