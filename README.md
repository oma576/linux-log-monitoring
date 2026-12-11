# Linux Log Monitoring & Integrity Checking

**I set up three security tools on a Linux server: one that records what happens, one that notices when important files are changed, and one that scans for hidden malware. Two of them didn't work the first time, so I tracked down why and fixed them.**

| In everyday terms | Tool |
|---|---|
| A diary that records everything that happens on the computer | **rsyslog** (system logs) |
| A tamper seal: take a "before" photo of important files, then check whether anything changed | **Tripwire** (file integrity monitoring) |
| A scanner that looks for malware designed to hide itself | **rkhunter** (Rootkit Hunter) |
| A timer that runs the scan automatically on a schedule | **cron** (scheduled jobs) |

**What went wrong and why:** Tripwire failed because I never took the "before" photo (the baseline), so it had nothing to compare against. My logging changes didn't apply because the service was still running the old settings until I restarted it. The [root cause analysis](#root-cause-analysis) below covers both.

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

![Initial failure](screenshots/01-initial-failure.png)

---

## Part 1: Investigating Linux Logs

**Review the logging configuration:**
```bash
cat /etc/rsyslog.conf
```
![rsyslog.conf](screenshots/02-rsyslog-conf.png)

**Search the authentication log for failed logins by a nonexistent user:**
```bash
sudo cat /var/log/secure | grep nonexist
```
![Failed login entries in /var/log/secure](screenshots/03-secure-log-failed-logins.png)

**Check the latest general system messages:**
```bash
sudo tail /var/log/messages
```
![Recent entries in /var/log/messages](screenshots/04-messages-log.png)

---

## Part 2: Tripwire (file integrity monitoring)

Tripwire takes a snapshot (database) of important system files, then reports any file that has been added, removed or changed since then.

**First attempt: the check failed**
```bash
sudo tripwire --check
```
![Tripwire check failing](screenshots/05-tripwire-check-failed.png)

![Tripwire error details](screenshots/06-tripwire-error-details.png)

---

## Part 3: Rootkit Hunter (malware scanning)

**Review the configuration:**
```bash
cat /etc/rkhunter.conf
```
![rkhunter.conf](screenshots/07-rkhunter-conf.png)

**Confirm the scan is scheduled to run automatically:**
```bash
sudo crontab -l
```
![Scheduled rkhunter job in crontab](screenshots/08-rkhunter-crontab.png)

**Run a scan:**
```bash
sudo rkhunter --check
```
![rkhunter scan results](screenshots/09-rkhunter-scan.png)

---

## The fix

**1. Apply the rsyslog changes by restarting the service:**
```bash
sudo systemctl restart rsyslog
systemctl status rsyslog
```
![rsyslog restarted and active](screenshots/10-rsyslog-restarted.png)

**2. Create the Tripwire baseline database:**
```bash
sudo tripwire --init
```
![Tripwire database initialized](screenshots/11-tripwire-init.png)

**3. Run the integrity check again, which now succeeds:**
```bash
sudo tripwire --check
```
![Successful Tripwire integrity check](screenshots/12-tripwire-check-success.png)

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

<details>
<summary><b>📖 Key terms, explained simply</b> (click to expand)</summary>

| Term | Plain-English meaning |
|---|---|
| **Log** | A file where the system records events, like logins, errors, and service starts. |
| **`/var/log/secure`** | The log that records login attempts, including failed ones. Failed logins can be a sign someone is guessing passwords. |
| **File integrity monitoring** | Detecting when important files are added, changed, or deleted without permission. |
| **Baseline** | The known-good snapshot of files that later checks compare against. |
| **Rootkit** | Malware built to hide itself (and other malware) from the system's normal tools. |
| **cron / crontab** | Linux's built-in scheduler for running commands automatically on a timetable. |
| **`systemctl`** | The command used to start, stop, restart, and check Linux services. |
| **Root cause analysis** | Finding the real reason something broke, not just the symptom. |

</details>
