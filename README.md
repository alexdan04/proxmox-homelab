# Homelab: Proxmox Server with Tailscale Exit Node

A repurposed office PC converted into a Proxmox VE virtualization server, with a Tailscale exit node running in an unprivileged LXC container. This repository documents the build, the decisions behind it, the problems I hit, and the roadmap for growing it into a full homelab.

> **Goal:** Build real infrastructure on limited hardware and document it the way I would in a professional environment.

## Overview

| Item | Detail |
|---|---|
| Platform | Proxmox VE 9.3.1 |
| Host | Fujitsu ESPRIMO E420 E85+ |
| First workload | Debian 13 LXC running Tailscale (exit node) |
| Status | Phase 1 complete, Phase 2 in planning |
| Started | [04.12.2026] |

![Proxmox dashboard](images/Proxmox%20summary%20dashboard.png)
*Proxmox VE 9.3.1 on the i3-4130 with 7.66 GiB RAM, booting in Legacy BIOS mode.*

## Hardware

| Component | Spec |
|---|---|
| CPU | Intel Core i3-4130 @ 3.40 GHz (2 cores / 4 threads, shown as 4 vCPUs in Proxmox) |
| RAM | 8 GB DDR3 |
| GPU | None (integrated graphics only) |
| Boot / OS disk | 480 GB SSD |
| Storage disk | 500 GB HDD (ext4, reserved for backups) |
| Network | Single onboard Gigabit Ethernet |

**Notes**
- The board supports up to 16 GB RAM, but I did not have compatible DDR3 modules. RAM upgrade is the first planned hardware change, since memory is the main limit on how many guests I can run.
- No GPU, so the machine is suited to headless, VPS-style workloads (containers, lightweight VMs, network services) rather than transcoding or graphical work.
- No BIOS changes were needed. Virtualization support was already available.

![Disks view](images/Storage%20view.png)
*480 GB SSD (BIOS boot, EFI, LVM) and a 500 GB HDD formatted ext4 for backups. Both pass SMART.*

## Network Layout

Only one Ethernet cable was available in the room, so an unmanaged switch splits the connection between my main PC and the server.

```mermaid
flowchart LR
    ISP[Internet] --> R[Router]
    R --> SW[Unmanaged Switch]
    SW --> PC[Main PC]
    SW --> PVE[Proxmox Host<br/>static IP]
    PVE --> CT[LXC <br/>Debian 13 + Tailscale<br/>exit node]
    CT -. encrypted tunnel .-> TS((Tailnet))
```

- The Proxmox host uses a **static IP** configured on the host itself.
- All real IP addresses, hostnames and keys are redacted in this repository.

## Tailscale Container

![Tailscale container](images/Container%20Summary.png)
*LXC 100: unprivileged Debian 13 container with 1 vCPU and 512 MiB RAM, running Tailscale as an exit node.*

![TUN passthrough config](images/lxc%20tun%20config.png)
*Line 13 confirms the container is unprivileged. Lines 14-15 are the TUN passthrough. Lines 31-33 are the same settings stored inside `[Snapshot01]`, because Proxmox keeps snapshots in the same config file.*

## Documentation Index

| Document | Contents |
|---|---|
| [Proxmox installation](docs/01-proxmox-install.md) | USB creation, install, disk layout, repositories |
| [Tailscale LXC setup](docs/02-tailscale-lxc.md) | Container creation, TUN passthrough, exit node |
| [Security hardening](docs/03-security.md) | MFA, SSH, users, firewall, next steps |
| [Troubleshooting log](docs/04-troubleshooting.md) | Problems encountered and fixes |
| [Roadmap](docs/05-roadmap.md) | Planned phases and learning goals |
| [Changelog](CHANGELOG.md) | Dated record of changes |

## Skills Demonstrated

- Hypervisor deployment and configuration (Proxmox VE)
- Linux container management (LXC, unprivileged containers, device passthrough)
- Secure remote access and VPN design (Tailscale, exit nodes, IP forwarding)
- Storage planning (LVM-thin, ext4, backup targets)
- Basic security hardening (MFA, SSH policy, least-privilege admin user, firewall)
- Package repository management and troubleshooting
- Technical documentation and change tracking

## Disclaimer

This is a learning and portfolio project. IP addresses, auth keys and identifying details have been redacted.
