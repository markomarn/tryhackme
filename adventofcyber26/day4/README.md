# 🎄 Day 04: Linux Fundamentals & Service Triage — The Forgotten Server

## 📋 Overview
* **Room / Challenge:** Advent of Cyber 2026 - Day 4
* **Topic:** Linux CLI Navigation, System Health Enumeration, & Service Inspection
* **Difficulty:** Easy
* **Target System:** `ECTO1-WEB` (Ubuntu 24.04.4 LTS)

---

## 🎯 Learning Objectives
* Navigate the Linux filesystem and inspect directory contents via the terminal.
* Read files and chain command outputs using pipes (`|`) and pagers (`less`).
* Check system identity, uptime, OS release, memory, and disk utilization.
* Audit active `systemd` services and inspect web server directories (`/var/www/`).

---

## 🔍 Walkthrough & Investigation

### 1. System Orientation & Identity Enumeration
During her SOC hardware inventory in the Wareville Data Centre, McSkidy discovered an uncatalogued legacy test server. Logging in via SSH, we established basic situational awareness using core Linux commands:
* **`pwd` & `ls`:** Confirmed we were in `/home/mcskidy` containing a single file (`notes.txt`).
* **`whoami` & `hostname`:** Verified user context (`mcskidy`) on host `ECTO1-WEB`.
* **`uptime -p`:** Revealed the system had been running unattended for over a year (`up 397 days, 16 hours, 51 minutes`).
* **`cat notes.txt`:** Uncovered McSkidy's old development logs from November 2025 detailing an early regex/pattern-matching project named `ECTO1` left running without guardrails.

### 2. System Health & Running Services
Next, we performed a quick health and service check to evaluate resource pressure and active daemons:
* **`lsb_release -a`:** Identified the OS as **Ubuntu 24.04.4 LTS (noble)**.
* **`free -h` & `df -h`:** Checked RAM (`435Mi` total, `153Mi` available) and root disk utilization (`/dev/root` at **88%** usage, `17G` of `20G` used due to missing log rotation).
* **`systemctl status` & `systemctl status apache2`:** Found the overall systemd state marked as `degraded` (1 failed unit) while confirming that `apache2.service` was actively running since November 2025.

### 3. Investigating the Web Root (`/var/www/ecto1`)
Navigating into Apache's web root (`cd /var/www/ecto1`), we inspected the hosted files (`call-ecto1.sh`, `index.html`, and `quotes.txt`). Using a pipe with `less` (`cat call-ecto1.sh | less`), we examined the dual CLI/CGI Bash script and discovered hardcoded secrets left inside the pattern-matching logic.

---

## 🛠️ Essential Commands Reference

| Command | Purpose |
| :--- | :--- |
| `pwd` | Print current working directory |
| `ls -la` | List all directory contents (including hidden files) with permissions and timestamps |
| `whoami` / `hostname` | Display current logged-in user and system network hostname |
| `uptime -p` | Show human-readable system uptime since last boot |
| `cat <file> \| less` | Pipe file contents into a scrollable terminal pager (`q` to quit) |
| `lsb_release -a` | Print Linux distribution and release details |
| `free -h` / `df -h` | Check human-readable RAM and disk space usage |
| `systemctl status <service>` | Inspect runtime status and logs for a `systemd` service |

---

## 💡 Key Takeaways
* **Shadow IT & Forgotten Assets:** Unmonitored test servers left running in data centers become prime targets due to outdated configurations, unrotated logs, and forgotten services.
* **Never Hardcode Secrets in Scripts:** Legacy scripts in web-accessible directories (`/var/www/`) frequently expose credentials or sensitive logic if left unreviewed.
* **Baseline Triage Workflow:** Combining identity (`whoami`, `hostname`), resource checks (`free -h`, `df -h`), and service audits (`systemctl status`) provides a fast, reliable snapshot of any unfamiliar Linux host.
