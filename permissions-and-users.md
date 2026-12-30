# Permissions and users

## Reading `ls -l`

~~~text
-rwxr-x--- 1 demo staff 2048 Dec 29 10:00 run.sh
 |\_/\_/\_/
 | |  |  '-- others: no access
 | |  '----- group: read + execute
 | '-------- owner: read + write + execute
 '---------- file type (- file, d directory, l symlink)
~~~

| Bit | File | Directory |
|---|---|---|
| r (4) | read contents | list names |
| w (2) | change contents | create/delete entries |
| x (1) | run as a program | enter (cd) and access entries |

Octal examples: `755` = rwxr-xr-x, `640` = rw-r-----, `600` = rw-------.

## Changing things

~~~bash
chmod 640 app.conf
chmod -R u=rwX,g=rX,o= /opt/demo-app     # capital X = execute only on directories and already-executable files
chown demo:staff app.conf
chown -R demo: /var/lib/demo-app
umask                                      # default permissions mask for new files
~~~

## Users and groups

~~~bash
id demo                                   # uid, gid, groups
getent passwd demo
sudo useradd -r -s /usr/sbin/nologin demo # system account without a login shell
sudo usermod -aG docker alice             # add to a supplementary group
sudo passwd -l olduser                    # lock an account
last -n 10                                # recent logins
~~~

## sudo

- Prefer a file in `/etc/sudoers.d/` over editing `/etc/sudoers` directly, and always edit with `visudo -f`.
- Grant the narrowest command that does the job:

~~~text
# /etc/sudoers.d/demo-restart
alice ALL=(root) NOPASSWD: /usr/bin/systemctl restart demo-app
~~~

## Special bits

| Bit | Meaning |
|---|---|
| setuid (4xxx) | runs with the file owner's rights (example: `passwd`) |
| setgid on a directory (2xxx) | new files inherit the directory's group |
| sticky (1xxx) | only the owner can delete files in the directory (example: `/tmp`) |

~~~bash
find / -perm -4000 -type f 2>/dev/null    # audit setuid files
~~~

## Common problems

- **"Permission denied" on a file that looks fine**: check the permissions on every parent directory (`namei -l /path/to/file`).
- **A service cannot write its log**: check the owner of the log directory and the `User=` in the unit file.
- **SELinux or AppArmor**: if permissions look right, check `getenforce` and the audit log.
