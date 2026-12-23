# 01 - Linux & Networking Cheat-Sheet

## Systemd & Logs
```bash
systemctl status <service>
systemctl restart <service> && systemctl enable <service>
journalctl -u <service> -n 50 --no-pager
journalctl -u <service> -f
```

## Networking & Ports
```bash
ss -tulpn                      # listening TCP/UDP sockets + PIDs
curl -iL https://example.com   # headers + follow redirects
dig +short example.com         # quick DNS lookup
ip a && ip r                   # interfaces and routing table
```

## Processes, Disk & Permissions
```bash
ps aux --sort=-%mem | head -n 15
df -h && du -sh *
chmod 600 ~/.ssh/id_ed25519
chown -R user:group /path/to/dir
```

## Users & Shells
```bash
sudo useradd -s /sbin/nologin <user>   # create user with non-interactive shell
sudo usermod -s /sbin/nologin <user>   # change existing user's shell
getent passwd <user>                   # verify user entry & login shell
```

## Personal Notes & Gotchas (From Labs)
- **Day 1 (100 Days of DevOps):** Always check `hostname` before running admin commands so you don't run them on `jump_host` instead of the target server (e.g., `ssh steve@stapp02`).
- `/sbin/nologin` blocks interactive SSH/terminal login while still allowing service/backup accounts to run processes.
