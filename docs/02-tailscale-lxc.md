# 02. Tailscale in an LXC Container

## Design Decision
Tailscale runs in a dedicated **unprivileged Debian 13 LXC container** rather than on the Proxmox host. This keeps the hypervisor clean, limits the blast radius if something goes wrong, and allows the whole service to be snapshotted and restored independently.

| Setting | Value |
|---|---|
| OS | Debian 13 |
| Type | Unprivileged |
| Role | Tailscale exit node |

## 1. TUN Device Passthrough
Tailscale needs `/dev/net/tun`, which an unprivileged container does not get by default. On the **Proxmox host**, with the container stopped, edit its config:

```bash
nano /etc/pve/lxc/**redacted**.conf
```

Add these lines at the bottom:

```
lxc.cgroup2.devices.allow: c 10:200 rwm
lxc.mount.entry: /dev/net/tun dev/net/tun none bind,create=file
```

- The first line allows the container to access the TUN character device (major 10, minor 200).
- The second bind-mounts the device node into the container.

Start the container and verify inside it:

```bash
ls -l /dev/net/tun
```

## 2. Install Tailscale
Inside the container:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
```

## 3. Enable IP Forwarding
Required for exit node functionality:

```bash
echo 'net.ipv4.ip_forward = 1' | tee -a /etc/sysctl.d/99-tailscale.conf
echo 'net.ipv6.conf.all.forwarding = 1' | tee -a /etc/sysctl.d/99-tailscale.conf
sysctl -p /etc/sysctl.d/99-tailscale.conf
```

## 4. Bring Tailscale Up as an Exit Node

```bash
tailscale up --advertise-exit-node
```

Authenticate using the link provided. Then in the **Tailscale admin console**, open the machine's route settings and **approve** the exit node.

## 5. Snapshot
After confirming everything worked, I took a Proxmox **snapshot** of the container as a recovery point before making further changes.

## Purpose
This server provides an exit node for **another person's use**, allowing their traffic to route securely through my home connection. The setup was built to their requirements.

## Verification
- `tailscale status` shows the node online
- Another device on the tailnet can select this node as its exit node
- Public IP reported by the client matches the home connection

## Possible Improvements
- Restrict who can use the exit node with Tailscale ACLs
- Enable key expiry review and device approval
- Add monitoring for container uptime
