# 03. Security Hardening

## Implemented

| Control | Detail |
|---|---|
| Multi-factor authentication | Enabled for Proxmox web access |
| No root SSH | Root login over SSH is disabled |
| Separate admin account | Non-root admin user created for day-to-day management |
| Firewall | Basic Proxmox firewall rules configured |
| Isolation | Tailscale runs in an unprivileged container, not on the host |
| Recovery point | Snapshot of the Tailscale container |

## Planned
- Key-based SSH authentication only (disable password logins)
- Automatic security updates for the host and containers
- Tighter firewall rules (limit management access to trusted devices only)
- Tailscale ACLs for exit node access
- Regular, tested backups
- Limit exposure of the Proxmox web UI (reachable only from LAN or tailnet)

## Principles
- Least privilege: use the admin account, not root
- Reduce attack surface: no public exposure of management interfaces
- Keep systems updated
- Always have a recovery path before changing things
