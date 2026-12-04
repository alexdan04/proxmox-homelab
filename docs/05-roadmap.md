# 05\. Roadmap

## Phase 1: Foundation (complete)

* \[x] Convert old PC into a Proxmox server
* \[x] Deploy Tailscale exit node in an LXC
* \[x] Fix repositories and update the host
* \[x] Basic hardening (MFA, no root SSH, admin user, firewall)
* \[x] Document the build

## Phase 2: Stabilise

* \[ ] Upgrade RAM to 16 GB (board supports it, needs compatible DDR3)
* \[ ] Configure backups to the 500 GB HDD
* \[ ] Test a restore
* \[ ] Automatic security updates
* \[ ] Key-based SSH

## Phase 3: Dedicated Homelab Workstation

Set up a dedicated workstation for server work and build the first full homelab.

## Phase 4: Services

|Service|Learning goal|
|-|-|
|Self-hosted media|Storage, permissions, containers|
|Dashboards and monitoring|Metrics, alerting, observability|
|Password manager|Secure self-hosting, backups|
|VPN|Networking, remote access beyond Tailscale|
|Network playground|VLANs, segmentation, firewall rules|
|VMs and containers|Templates, automation, resource planning|

## Phase 5: Maturity

* \[ ] Managed switch and VLANs
* \[ ] Infrastructure as code (Ansible, scripts)
* \[ ] Documented disaster recovery procedure
* \[ ] Possible second Proxmox node

## Success Criteria

Each phase ends with working systems, written documentation and a changelog entry.

