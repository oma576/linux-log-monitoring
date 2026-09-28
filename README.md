# Linux Log Monitoring & Integrity Checking

A Linux hardening lab using **rsyslog**, **Tripwire** and **Rootkit Hunter (rkhunter)** to monitor system logs, detect unauthorized file changes and scan for hidden malware. My first attempt failed in two places, so this write-up also documents how I **troubleshot and fixed** it.

| | |
|---|---|
| **Author** | Omar Swoope |
| **Date** | December 2025 |
| **Environment** | Linux VM (course lab, JB Learning virtual lab environment) |
| **Tools** | rsyslog, Tripwire, rkhunter, cron, systemctl |

---

## What went wrong on the first attempt

Two parts of the lab failed:

1. **The Tripwire integrity check** couldn't run.
2. **The rsyslog configuration** changes didn't take effect.

![Initial failure](Screen%20Shot%202025-12-08%20at%2011.49.45%20PM.png)

---

## Part 1: Investigating Linux Logs

**Review the logging configuration:**
```bash
cat /etc/rsyslog.conf
```
![rsyslog.conf](Screen%20Shot%202025-12-08%20at%201.25.26%20PM.png)

**Search the authentication log for failed logins by a nonexistent user:**
```bash
sudo cat /var/log/secure | grep nonexist
```
![Failed login entries in /var/log/secure](Screen%20Shot%202025-12-08%20at%2012.50.37%20PM.png)

**Check the latest general system messages:**
```bash
sudo tail /var/log/messages
```
![Recent entries in /var/log/messages](Screen%20Shot%202025-12-08%20at%2012.56.44%20PM.png)

---

## Part 2: Tripwire (file integrity monitoring)

Tripwire takes a snapshot (database) of important system files, then reports any file that has been added, removed or changed since then.

**First attempt: the check failed**
```bash
sudo tripwire --check
```
![Tripwire check failing](Screen%20Shot%202025-12-08%20at%201.06.57%20PM.png)

![Tripwire error details](Screen%20Shot%202025-12-08%20at%2010.13.51%20PM.png)

---

## Part 3: Rootkit Hunter (malware scanning)

**Review the configuration:**
```bash
cat /etc/rkhunter.conf
```
![rkhunter.conf](Screen%20Shot%202025-12-08%20at%201.22.20%20PM.png)

**Confirm the scan is scheduled to run automatically:**
```bash
sudo crontab -l
```
![Scheduled rkhunter job in crontab](Screen%20Shot%202025-12-08%20at%201.23.22%20PM.png)

**Run a scan:**
```bash
sudo rkhunter --check
```
![rkhunter scan results](Screen%20Shot%202025-12-08%20at%201.23.32%20PM.png)

---

## The fix

**1. Apply the rsyslog changes by restarting the service:**
```bash
sudo systemctl restart rsyslog
systemctl status rsyslog
```
![rsyslog restarted and active](Screen%20Shot%202025-12-08%20at%204.20.51%20PM.png)

**2. Create the Tripwire baseline database:**
```bash
sudo tripwire --init
```
![Tripwire database initialized](Screen%20Shot%202025-12-08%20at%204.21.04%20PM.png)

**3. Run the integrity check again, which now succeeds:**
```bash
sudo tripwire --check
```
![Successful Tripwire integrity check](Screen%20Shot%202025-12-08%20at%204.22.18%20PM.png)

---

## Root cause analysis

| Problem | Root cause | Fix | Verified by |
|---|---|---|---|
| Tripwire check failed | The baseline database was never created, so there was nothing to compare files against | `tripwire --init` | `tripwire --check` completed successfully |
| rsyslog changes had no effect | The service was never restarted, so it kept running the old configuration | `systemctl restart rsyslog` | `systemctl status` showed the service active |

## Lessons learned

- **Integrity tools need a baseline first.** Tripwire can only detect changes against a known-good snapshot, which should be taken on a clean system *before* it goes into use.
- **Config file edits aren't live until the service reloads.** After changing a service's configuration, restart it and confirm with `systemctl status`.
- **Verify, don't assume.** Both failures were only caught by checking the result, not by trusting that a command worked.

## Skills demonstrated

Linux log analysis (`/var/log/secure`, `/var/log/messages`) · rsyslog · file integrity monitoring (Tripwire) · rootkit detection (rkhunter) · cron scheduling · `systemctl` · troubleshooting and root cause analysis
