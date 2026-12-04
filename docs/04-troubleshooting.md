# 04. Troubleshooting Log

## Issue 1: `apt update` failing due to conflicting repositories

**Date:** [04.12.2026]

**Symptom**
The Proxmox host could not update. `apt update` returned errors, caused by multiple repository entries being enabled at once.

**Cause**
The default install had the subscription-only enterprise repositories enabled (`pve-enterprise`, and a Ceph enterprise entry), which return authorization errors without a subscription. In addition, the Debian base repositories (`main contrib non-free-firmware`) appeared more than once, producing duplicate/conflicting source entries.

**Resolution (done in the web UI)**
1. Opened **Node > Updates > Repositories**.
2. Disabled all existing repository entries.
3. Added a single **No-Subscription** Proxmox repository (`pve-no-subscription`).
4. Kept one clean set of Debian repositories.
5. Ran **Refresh** under Updates and confirmed it completed without errors.

**Verification**
```bash
apt update
```
completes with no errors or warnings.

**Lessons learned**
- Fresh Proxmox installs expect a subscription by default; homelab users should switch to the no-subscription repo.
- Duplicate repository entries cause update failures. Auditing sources is a first step when `apt` errors appear.
- The no-subscription repository is fine for a lab, but not recommended for production.

---

## Template for future entries

**Issue:** 
**Symptom:** 
**Cause:** 
**Resolution:** 
**Lessons learned:** 
