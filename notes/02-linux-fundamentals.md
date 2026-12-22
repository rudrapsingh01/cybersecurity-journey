# Linux Fundamentals — Study Notes

## Filesystem basics

- `/` root, `/home/<user>` home directory, `/etc` configuration, `/var/log` logs, `/tmp` temporary files, `/usr/bin` programs.
- Everything is a file, including devices and processes (`/proc`).

## Essential commands

```bash
pwd, ls -la, cd, mkdir, touch, cp, mv, rm
cat, less, head, tail -f          # reading files and following logs
grep -i "failed" /var/log/auth.log  # searching logs
find / -name "*.conf" 2>/dev/null
chmod 600 file, chown user:group file
ps aux, top, kill <pid>
systemctl status ssh
ss -tulnp                          # listening ports and processes
journalctl -u ssh --since today
```

## Permissions

`rwxr-xr--` = owner (rwx), group (r-x), others (r--). Numeric: r=4, w=2, x=1, so `chmod 750` = rwxr-x---. Principle of least privilege: give only the access a task needs.

## Logs that matter for security

- `/var/log/auth.log` (Debian/Ubuntu) or `/var/log/secure` (RHEL) — logins, sudo, SSH attempts.
- `/var/log/syslog` / `journalctl` — system events.
- Repeated `Failed password` lines from one IP = possible brute-force attempt.

## To learn next

- Users, groups and sudo configuration
- SSH key authentication and hardening
- Bash scripting for log parsing
- Cron jobs and systemd services
