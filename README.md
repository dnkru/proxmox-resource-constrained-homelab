# Proxmox Resource-Constrained Homelab

A self-hosted virtualization lab built on a 2012 Dell OptiPlex 7010 with only 4 GB of RAM. The goal: run real network and monitoring services on very limited hardware by using lightweight LXC containers instead of full virtual machines.

## Project at a glance

This is a personal hands-on IT infrastructure project focused on practical systems administration, troubleshooting, and disaster recovery under hardware constraints.

| Skill demonstrated | Evidence |
|---|---|
| Linux and virtualization | Proxmox VE, Debian 13, two unprivileged LXC containers |
| Networking and DNS troubleshooting | Static IP addressing, DHCP conflict prevention, Pi-hole DNS verification |
| Container administration | Docker Engine, Docker Compose and persistent Uptime Kuma data |
| Monitoring | ICMP reachability and HTTP dashboard checks |
| Backup and recovery | Stop-mode backups, offline USB copies, SHA-256 verification and an isolated Pi-hole restore |
| Technical documentation | Rebuild and recovery runbooks, troubleshooting records and screenshots |

**Latest milestone (2026-12-20):** validated offline backups of both containers and completed an isolated Pi-hole recovery test on a separate physical disk. The archive restored in **38.984 s** and the container start command completed in **3.260 s**. These measurements are not end-to-end service recovery time.

### Explore the documentation

- [Initial build and rebuild runbook](RUNBOOK.md)
- [Backup and disaster recovery runbook](docs/RECOVERY-RUNBOOK.md)
- [Troubleshooting and fixes](#problems-and-fixes)
- [Screenshots and evidence](#screenshots)

## Hardware

| Component | Detail |
|---|---|
| Machine | Dell OptiPlex 7010 (2012) |
| CPU | Intel Core i3-3240 (2 cores / 4 threads, 3.40 GHz, VT-x) |
| RAM | 4 GB DDR3-1600 installed (32 GB upgrade pending validation) |
| Boot / OS drive | 500 GB HDD (Proxmox VE, ext4) |
| Storage drive | 1 TB HDD (`storage1tb`, ext4 directory) |
| Network | Wired Ethernet to an Xfinity gateway |

## Architecture

| Address | Role | Type | Resources |
|---|---|---|---|
| 10.0.0.34 | Proxmox VE 9.2.28 host | Bare metal | n/a |
| 10.0.0.35 | Pi-hole (DNS filtering) | LXC 100 (Debian 13) | 1 core, 512 MiB RAM, 4 GiB disk |
| 10.0.0.36 | Docker host + Uptime Kuma | LXC 101 (Debian 13) | 1 core, 1 GiB RAM, 16 GiB disk |

Fixed addresses sit below the router's DHCP pool (which starts at 10.0.0.100), reducing the risk of DHCP conflicts. Other manually configured addresses can still collide.

### Layer diagram

```mermaid
flowchart BT
    HW["Hardware layer<br/>Dell OptiPlex 7010 | Intel Core i3<br/>4 GB RAM | 500 GB + 1 TB HDD"]
    HV["Hypervisor layer<br/>Proxmox VE 9.2"]
    C1["LXC 100 (Debian 13)<br/>512 MB RAM | 4 GB disk"]
    C2["LXC 101 (Debian 13)<br/>1 GB RAM | 16 GB disk | nesting + keyctl"]
    A1["Pi-hole<br/>DNS filtering"]
    A2["Docker Engine + Compose"]
    A3["Uptime Kuma<br/>service monitoring"]
    HW --> HV
    HV --> C1
    HV --> C2
    C1 --> A1
    C2 --> A2
    A2 --> A3
```

## What I built

1. **Proxmox VE install** on the 500 GB drive using ext4. ZFS was avoided because it uses too much RAM for a 4 GB machine.
2. **Repository fix and updates.** Disabled the paid enterprise repositories, enabled the no-subscription repository, and fully upgraded the system.
3. **Storage.** Formatted the 1 TB drive as an ext4 directory and used it for container disks, templates, and backups.
4. **Pi-hole** in an unprivileged LXC container for network-level DNS filtering, with query logging on.
5. **Docker** in an unprivileged LXC container (with nesting and keyctl enabled), installed from Docker's official apt repository.
6. **Uptime Kuma** (Docker Compose, SQLite) monitoring host/Pi-hole reachability and the Pi-hole web dashboard. Ping alone does not establish functional DNS health.
7. **Backups and recovery.** Stop-mode backups of both containers with zstd compression, SHA-256 verification on removable USB storage, and an isolated restore of Pi-hole to a separate disk.

## Verification

- Pi-hole resolves normal domains and returns `0.0.0.0` for a known ad domain:
  ```
  dig @10.0.0.35 google.com +short
  dig @10.0.0.35 doubleclick.net +short
  ```
- Test devices appear in the Pi-hole Query Log (phone at `10.0.0.32` and the Docker container).
- `docker run hello-world` succeeds inside the container.
- All three Uptime Kuma monitors report up.

## Backup and disaster recovery — December 20, 2026

With the original 4 GB of RAM, I refreshed both LXC backups, tested their compressed archives, generated SHA-256 checksums, copied the files over SSH/SCP to USB storage, and verified the checksums directly on the USB. I then copied the Pi-hole archive back from USB, verified it again, and restored it to temporary CT 199 on `local-lvm` (the separate 500 GB boot drive). I removed its network interface before starting it to avoid a duplicate IP, disabled automatic startup, and validated the recovered service locally.

| Measurement | Verified result |
|---|---:|
| Pi-hole (CT 100) backup | 307.2 MiB; 31 s |
| Docker (CT 101) backup | 1.44 GiB; 83 s |
| USB SHA-256 verification | Both archives matched |
| Pi-hole archive restoration | 38.984 s |
| Container start command | 3.260 s |
| Combined restore + start command time | 42.244 s |
| Local DNS query | `pi.hole` → `127.0.0.1`, NOERROR, 0 ms reported |
| Cleanup | Temporary CT and logical volume removed; CT 100 and CT 101 still running |

The recovery test confirmed Debian boot, isolated loopback networking, Pi-hole FTL active, TCP/UDP port 53 listening, blocking enabled, configuration/database files present, and a successful local DNS query. The CLI initially failed when invoked without its absolute path; `/usr/local/bin/pihole status` worked. This was an invocation/PATH issue, not a failed restore.

The measured 42.244 seconds covers archive restoration and the container start command only, not full service recovery time, USB transfer, or client cutover. The isolated test does not demonstrate upstream DNS or blocking a real external domain, production network failover, database integrity beyond observed files/service behavior, a Docker restore, or a guaranteed recovery time. Backup jobs briefly stopped the original guests; the isolated recovery itself did not replace them.

See [the recovery runbook](docs/RECOVERY-RUNBOOK.md) for the reproducible procedure, safety checkpoints, and observed evidence.

## Problems and fixes

| Problem | Cause | Fix |
|---|---|---|
| `apt update` failed on first boot | Enterprise repositories need a paid subscription | Disabled them and enabled the no-subscription repository |
| Pi-hole NTP error: "Insufficient permissions" | An unprivileged container cannot set the system clock | Disabled Pi-hole's built-in NTP client; the container uses the host's clock |
| Queries from a test phone did not show in the log at first | Phone-side DNS settings were bypassing Pi-hole | Set DNS manually, disabled Private DNS and VPN for the test |
| Snapshots unavailable | Directory storage cannot snapshot container disks | Used full container backups instead |
| Router cannot hand out custom DNS | The Xfinity gateway does not expose a DNS setting | Set Pi-hole as DNS manually on individual devices |
| Risk of IP conflicts | Fixed addresses were inside the DHCP range | Moved the DHCP pool start to 10.0.0.100 |
| Restored Pi-hole CLI failed via direct `pct exec` | Invocation did not locate the executable | Used `/usr/local/bin/pihole status`; verified DNS locally |

## Design decisions

- **LXC over VMs:** containers share the host kernel, so each service costs a fraction of the RAM a VM would.
- **Unprivileged containers:** user namespace mapping reduces host-root exposure; this is not the same isolation as a VM.
- **Pi-hole is a single point of failure for devices that use it.** If the host is off, those devices lose DNS. Accepted for a home lab.
- **Local backups share the container drive.** Verified offline USB copies add an independent recovery source; one USB drive is not a complete long-term backup strategy.

## Next steps

- [x] Copy both backups to USB and verify SHA-256 checksums.
- [x] Test an isolated Pi-hole restore and document results.
- [ ] Configure scheduled backups and retention; periodically refresh an independent copy.
- [ ] Test Docker/Uptime Kuma recovery.
- [ ] Validate the pending 32 GB RAM upgrade (Dell's original documented system limit is 16 GB; firmware reports 32 GB capacity, actual installation and stability are not yet verified).
- [ ] Add a functional DNS monitor and alerts in Uptime Kuma.
- [ ] Review storage health and access/security hardening.

## Screenshots

**Proxmox datacenter overview** (both containers running, host at about 49% RAM)

![Proxmox overview](docs/screenshots/01-proxmox-overview.png)

**Storage layout** (500 GB boot drive, 1 TB ext4 storage drive)

![Disks](docs/screenshots/02-disks.png)

**Repositories** (enterprise disabled, no-subscription enabled)

![Repositories](docs/screenshots/03-repositories.png)

**Docker container options** (unprivileged, nesting and keyctl, start at boot)

![Container 101 options](docs/screenshots/04-docker-container-options.png)

**Pi-hole dashboard** (clients, permitted and blocked domains)

![Pi-hole dashboard](docs/screenshots/05-pihole-dashboard.png)

**Pi-hole query log** (queries from the Docker container)

![Pi-hole query log](docs/screenshots/06-pihole-query-log.png)

**DNS verification** (normal domain resolves, ad domain returns 0.0.0.0)

![dig test](docs/screenshots/07-dns-test.png)

**Docker and Uptime Kuma running**

![Docker](docs/screenshots/08-docker-running.png)

**Uptime Kuma monitors** (all three up)

![Uptime Kuma](docs/screenshots/09-uptime-kuma.png)

**Container backups**

![Backups](docs/screenshots/10-backups.png)
