# 01. Proxmox VE Installation

## Why Proxmox
I wanted a platform where I could deploy both containers and virtual machines and experiment with services. Proxmox VE is open source, runs well on modest hardware and is widely used in homelabs and small businesses.

## Prerequisites
- Proxmox VE 9.3.1 ISO from the official Proxmox website
- USB drive (8 GB or larger)
- Rufus on a Windows machine
- Wired network connection

## Steps
1. Downloaded the Proxmox VE ISO and wrote it to a USB drive with Rufus.
2. Booted the server from USB (one-time boot menu).
3. Ran the graphical installer, selecting the 480 GB SSD as the target disk with **ext4**.
4. Configured country/timezone, root password and a **static IP** for the management interface.
5. Completed the install and rebooted. No issues occurred.
6. Reached the web interface

## Disk Layout

**OS disk (480 GB SSD)** is split by the installer into three partitions:

| Partition | Purpose |
|---|---|
| BIOS boot | Legacy boot compatibility |
| EFI | UEFI boot files |
| LVM | Holds the Proxmox root volume and data storage |

**Proxmox storage**

| Storage | Size | Use |
|---|---|---|
| `local` | ~100.86 GB | ISOs, templates, container templates |
| `local-lvm` | ~343.54 GB | VM disks and container volumes (LVM-thin) |

**Secondary disk (500 GB HDD)** was initialised with **ext4** and is reserved for backups. It is kept separate from the OS disk so a failure of the SSD does not take the backups with it.

## Repositories
By default Proxmox enables enterprise repositories that require a paid subscription. Without one, `apt update` fails. I switched to the **pve-no-subscription** repository. See [Troubleshooting](04-troubleshooting.md) for details.

## Post-Install Checklist
- [x] Repositories fixed and system updated
- [x] Static IP set
- [ ] Backup job configured on the HDD
- [ ] Automatic update strategy decided
