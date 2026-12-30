# systemd and logs

## Managing a service

~~~bash
systemctl status nginx            # state, recent log lines, main PID
systemctl start|stop|restart nginx
systemctl reload nginx            # re-read config without dropping connections, if supported
systemctl enable --now nginx      # start now and at boot
systemctl is-active nginx; systemctl is-enabled nginx
systemctl list-units --type=service --state=failed
systemctl daemon-reload           # after editing a unit file
~~~

## Reading logs with journalctl

~~~bash
journalctl -u nginx --since "30 min ago"
journalctl -u nginx -f                    # follow
journalctl -p err -b                      # errors since last boot
journalctl -u myapp -o json-pretty -n 5   # structured fields
journalctl --disk-usage
journalctl --vacuum-time=7d               # trim old logs
~~~

## A sample unit file

~~~ini
# /etc/systemd/system/demo-app.service
[Unit]
Description=Demo application
After=network-online.target
Wants=network-online.target

[Service]
User=demo
WorkingDirectory=/opt/demo-app
ExecStart=/opt/demo-app/bin/run.sh
Restart=on-failure
RestartSec=5
LimitNOFILE=65536
Environment=APP_ENV=production

[Install]
WantedBy=multi-user.target
~~~

Notes:

- `Restart=on-failure` restarts after crashes but not after a clean `systemctl stop`.
- Use `systemctl edit demo-app` for overrides instead of editing the main file.
- `systemd-analyze verify demo-app.service` catches typos before starting.

## Log rotation (logrotate)

~~~text
# /etc/logrotate.d/demo-app
/var/log/demo-app/*.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    copytruncate
}
~~~

`copytruncate` is useful when an app keeps the log file open and cannot reopen it on a signal. The trade-off is that a few lines can be lost during the copy.

## Boot and failure debugging

1. `systemctl --failed` lists what did not start.
2. `journalctl -b -p warning` shows warnings since boot.
3. `systemd-analyze blame` shows what slowed the boot.
