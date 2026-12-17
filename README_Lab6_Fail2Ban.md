# Lab 6: Fail2Ban

Report file: `Module 6 Lab 6 Fail2Ban Report.docx`

## Overview

Fail2Ban monitors log files (such as `/var/log/auth.log`, or the systemd journal) and bans IP addresses that show malicious behavior, such as too many failed SSH logins.

How it works:

1. Someone tries to SSH in with a wrong password several times
2. Fail2Ban detects the failures in the log
3. It adds a firewall rule (iptables) to block that IP
4. After the ban time, the IP is unbanned automatically

Key terms:

| Term | Meaning | Lab value |
|------|---------|-----------|
| Jail | Rule set for one service (SSH, Apache, FTP) | `sshd` |
| `maxretry` | Failures allowed before a ban | `3` |
| `findtime` | Window in which failures are counted | `10m` |
| `bantime` | How long the IP stays banned | `5m` |

## Steps

1. **Install Fail2Ban**

   ```bash
   sudo apt install fail2ban -y
   ```

2. **Create the local configuration** (never edit `jail.conf` directly, because updates can overwrite it)

   ```bash
   sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
   sudo nano /etc/fail2ban/jail.local
   ```

   In the `[sshd]` section:

   ```ini
   [sshd]
   enabled = true
   port = ssh
   maxretry = 3
   findtime = 10m
   bantime = 5m
   ```

3. **Restart and check the service**

   ```bash
   sudo systemctl restart fail2ban
   sudo systemctl status fail2ban
   ```

4. **Trigger the ban** from a second machine with three wrong passwords:

   ```bash
   ssh <user>@<server-ip>
   ```

   Fail2Ban runs silently. No error is shown, and further connection attempts from the banned address are blocked.

5. **Verify the ban**

   ```bash
   sudo fail2ban-client status sshd
   ```

   In the lab, the jail showed 3 total failed, 1 currently banned, and the banned IP `192.168.6.130`.

6. **Unban**

   ```bash
   sudo fail2ban-client unban <ip-address>
   sudo fail2ban-client unban --all
   ```

7. **Review the log as forensic evidence**

   ```bash
   sudo tail -50 /var/log/fail2ban.log
   ```

   The log shows the jail start-up settings (`maxRetry`, `findtime`, `banTime`), each `Found` failure with its timestamp, and the `Ban` entry.

## Verify

- `systemctl status fail2ban` shows active (running)
- `fail2ban-client status sshd` lists the offending IP after three failures
- `fail2ban.log` shows three `Found` lines followed by a `Ban` line

## Notes

- The jail in the lab read the systemd journal (`_SYSTEMD_UNIT=ssh.service + _COMM=sshd`) rather than `/var/log/auth.log`.
- Fail2Ban also ships jails for other services, such as Apache (`apache-auth`) and FTP servers.
- It reduces the attack surface in real time without human intervention, which supports risk mitigation.

---

## Notes for the report

- Replace the placeholders on the report's title page (name, course, section, professor).
- The report describes the screenshots in the passive voice and answers the review questions.
