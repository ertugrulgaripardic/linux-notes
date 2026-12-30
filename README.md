# linux-notes

Linux administration notes from operations work. Reference notes for myself, kept short.

## Contents

| File | What's inside |
|---|---|
| [systemd-and-logs.md](systemd-and-logs.md) | Managing services with systemd, reading logs with journalctl, a sample unit file |
| [permissions-and-users.md](permissions-and-users.md) | Users, groups, file permissions, sudo |

## Filesystem layout (the parts I use most)

| Path | Purpose |
|---|---|
| `/etc` | Configuration files |
| `/var/log` | Logs |
| `/var/lib` | Persistent application data (databases, package state) |
| `/opt` | Third-party software installed outside the package manager |
| `/proc`, `/sys` | Kernel and process information as files |
| `/tmp` | Temporary files, usually cleared on reboot |

## Everyday commands

~~~bash
# Finding things
find /var/log -name "*.log" -mtime -1        # modified in the last day
grep -rn "ERROR" /var/log/app/ | tail        # search recursively with line numbers
which nginx; type -a nginx                   # where a command comes from

# Disk
df -h                                        # filesystem usage
df -i                                        # inode usage
du -sh /var/* | sort -h                      # biggest directories

# Processes
ps aux --sort=-%mem | head                   # top memory users
pgrep -a java                                # find a process by name
kill -15 <pid>                               # ask nicely (SIGTERM), -9 only as a last resort

# Network
ss -tulpn                                    # listening ports and their processes
curl -I https://example.com                  # response headers only
dig +short example.com                       # DNS lookup
~~~

## Text processing one-liners

~~~bash
# Count the most frequent client IPs in an access log
awk '{print $1}' access.log | sort | uniq -c | sort -nr | head

# Lines per HTTP status code (status in field 9)
awk '{print $9}' access.log | sort | uniq -c | sort -nr

# Replace text in place, keeping a backup
sed -i.bak 's/old-host/new-host/g' app.conf

# Extract a column from a CSV
cut -d',' -f2 data.csv | sort -u
~~~

## Performance checklist

1. `uptime`: is load higher than the number of CPUs?
2. `free -h`: look at "available", not "free".
3. `vmstat 1 5`: high `wa` means waiting on disk.
4. `iostat -x 1 5`: device utilisation and wait times.
5. `dmesg -T | tail`: OOM kills and hardware errors.

## What I want to learn next

- `strace` and `perf` for deeper process analysis
- cgroups and how container limits are enforced
- `iptables` / `nftables` basics
