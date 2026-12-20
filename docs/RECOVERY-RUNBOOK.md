# Backup and Disaster Recovery Runbook

**Last exercised:** December 20, 2026 | **Scope:** Proxmox VE LXC backups and isolated Pi-hole recovery

This runbook extends the [original rebuild procedure](../RUNBOOK.md). It records an actual recovery drill, not a proposed or simulated result.

## 1. Objective and environment

Demonstrate that a container can be recovered from verified offline media without replacing the original guest or causing a duplicate IP conflict.

| Component | Configuration during drill |
|---|---|
| Host | Dell OptiPlex 7010, Intel Core i3-3240, 4 GB DDR3, Proxmox VE 9.2.28 |
| Production storage | 1 TB HDD, ext4 directory storage `storage1tb` |
| Source guests | CT 100 Pi-hole (4 GiB rootfs), CT 101 Docker/Uptime Kuma (16 GiB rootfs) |
| Independent copy | Removable USB flash drive (FAT-formatted, sufficient capacity for these archives) |
| Recovery target | CT 199, unprivileged LXC, 512 MiB RAM, 1 core, 4 GiB rootfs |
| Recovery storage | `local-lvm`, on the other physical HDD (500 GB system drive) |
| Recovery network | No virtual network interface; loopback only |

```mermaid
flowchart LR
    A["CT 100 / CT 101<br/>Production on 1 TB HDD"] -->|"vzdump: stop + zstd"| B["Local backup archives<br/>storage1tb"]
    B -->|"SHA-256 + SCP"| C["Offline USB copy"]
    C -->|"Copy back + verify"| D["Staged Pi-hole archive"]
    D -->|"pct restore"| E["CT 199 on local-lvm<br/>500 GB HDD"]
    E --> F["Remove NIC before boot<br/>Validate services on loopback"]
    F --> G["Shut down + remove test CT"]
```

## 2. Preflight and safeguards

- Run host commands as an authorized Proxmox administrator; commands labeled laptop run on the trusted management workstation.
- Confirm guest IDs, storage availability, and current state with `pct list`, `qm list`, `pvesm status`, `free -h`, and `pct config 100` / `pct config 101`. Verify backup target free space.
- Confirm ID 199 is unused across the cluster (including VMs); if it is occupied, select another unused ID and adapt every subsequent command.
- Plan a short service interruption for each stop-mode backup; clients depending on Pi-hole will temporarily lose DNS. Use a maintenance window and a known fallback.
- Never overwrite production IDs 100 or 101. Do not restore or start a test container on the production network with the original IP or MAC.
- Backup archives may contain DNS query logs, passwords/hashes, application databases and private TLS keys. Restrict access, keep the USB physically secure, prefer encrypted independent media, and never commit archives, secrets, raw query logs or private keys to GitHub. No encryption was verified for this particular USB.
- Keep existing backups until a replacement and independent copy have been verified. Do not use destructive disk commands.

## 3. Create and validate fresh backups (Proxmox host)

```bash
vzdump 101 --storage storage1tb --mode stop --compress zstd
vzdump 100 --storage storage1tb --mode stop --compress zstd
pvesm list storage1tb --content backup
pct list
```

Wait for each job to finish successfully. Confirm both original guests restart. The backup directory on this host is `/mnt/pve/storage1tb/dump/`.

Use the exact filenames produced by the current backup job. The examples below refer to the actual December 20 archives; replace them for later drills.

```bash
cd /mnt/pve/storage1tb/dump
zstd -t vzdump-lxc-100-2026_12_20-14_09_24.tar.zst
zstd -t vzdump-lxc-101-2026_12_20-14_06_42.tar.zst
sha256sum vzdump-lxc-100-2026_12_20-14_09_24.tar.zst \
          vzdump-lxc-101-2026_12_20-14_06_42.tar.zst \
          > /tmp/proxmox-backups.sha256
```

Check the exit status of each integrity check and stop if either fails. Zstandard testing checks the compressed stream, not application-level recovery. SHA-256 establishes matching bytes relative to the trusted source manifest; it does not replace an isolated restore test.

## 4. Create an independent offline copy (laptop)

Plug in the USB drive, verify its mount point and available capacity, and create a `Proxmox-Backups` folder on it. In that folder, copy over SCP. The address below is the lab's documented private management address; adapt it to the local environment.

```bash
scp 'root@10.0.0.34:/mnt/pve/storage1tb/dump/vzdump-lxc-*-2026_12_20-*.tar.zst' .
scp root@10.0.0.34:/tmp/proxmox-backups.sha256 .
sha256sum -c proxmox-backups.sha256
sync
```

Both archive checks must return `OK`. If a check fails, do not use that copy; re-transfer from a verified source and retest. Safely eject the USB when finished using it, and store it offline. This is an independent copy on different physical media, not a verified off-site or immutable backup. Use encryption and additional independent copies for important data.

## 5. Stage the offline Pi-hole recovery source

From the verified USB directory on the laptop, copy the Pi-hole archive and manifest to the Proxmox host. For subsequent drills, use a dedicated administrator-only staging directory and ensure it does not overwrite an existing file. The observed test used `/var/tmp`.

```bash
scp vzdump-lxc-100-2026_12_20-14_09_24.tar.zst root@10.0.0.34:/var/tmp/
scp proxmox-backups.sha256 root@10.0.0.34:/var/tmp/usb-restore.sha256
```

On the host:

```bash
cd /var/tmp
grep 'vzdump-lxc-100-' usb-restore.sha256 | sha256sum -c
pct list
qm list
pvesm status
```

Require the expected single Pi-hole archive line and `OK`. Ensure CT/VM ID 199 is unused and `local-lvm` is active with at least 4 GiB available plus operating headroom. Ensure the staged file is private (e.g., mode 600). Do not continue if the checksum or capacity check fails.

## 6. Restore to a new container (Proxmox host)

```bash
time pct restore 199 \
  /var/tmp/vzdump-lxc-100-2026_12_20-14_09_24.tar.zst \
  --storage local-lvm \
  --hostname pihole-restore-test \
  --onboot 0
```

Never use `--force` or an existing production guest ID for this drill. Record the elapsed wall time. Ensure the restore succeeds and that CT 199 remains stopped.

**Mandatory network isolation before boot:**

```bash
pct set 199 --delete net0
pct config 199
pct list
```

Check that no `net0` or other network entry is present, the hostname is `pihole-restore-test`, `onboot: 0`, the rootfs is on `local-lvm`, CT 199 is stopped and CT 100/101 are running. If any extra network interface, host mount or unexpected config exists, investigate before booting. A separate guest ID alone does not prevent duplicate-IP conflicts.

## 7. Verify boot and application recovery

Only after confirming isolation:

```bash
time pct start 199
pct exec 199 -- hostname
pct exec 199 -- cat /etc/os-release
pct exec 199 -- ip -br addr
pct exec 199 -- uptime
pct exec 199 -- systemctl is-active pihole-FTL
pct exec 199 -- /usr/local/bin/pihole status
pct exec 199 -- ss -lunt
pct exec 199 -- dig @127.0.0.1 pi.hole +time=2 +tries=1
pct exec 199 -- ls -lh /etc/pihole/
pct list
free -h
```

Acceptance criteria:

- Container starts, hostname matches, and only loopback appears in network output.
- Debian boots; FTL reports active, port 53 listens on TCP/UDP and Pi-hole blocking is enabled.
- Local DNS responds with NOERROR and a valid answer for `pi.hole`.
- Expected configuration and database files exist (do not publish their contents).
- Original containers remain running; no production guest is replaced.

The direct command `pct exec 199 -- pihole status` initially failed to locate the executable. A login shell located it:

```bash
pct exec 199 -- /bin/bash -lc 'command -v pihole; echo "$PATH"'
pct exec 199 -- /usr/local/bin/pihole status
```

The absolute path worked. If the service is inactive or DNS fails, investigate its logs locally before modifying the production guest. Upstream DNS and network clients are deliberately unavailable in this drill.

## 8. Cleanup and close the exercise

Verify the test ID and hostname one last time. Shut down the isolated temporary container and confirm it is stopped. Only after verifying it is the disposable guest, remove it:

```bash
pct config 199
pct shutdown 199
pct list
# Proceed only if CT 199 is the stopped recovery test and originals are running.
pct destroy 199
pct list
pvesm status
free -h
```

The test logical volume should be removed and the original CTs still present and running. Preserve the original backups and USB copy. Remove only the temporary staged archive and manifest once they are no longer needed, after confirming the originals are secure. The observed drill confirmed removal of CT 199 and its logical volume; removal of staged archive files was not recorded.

## 9. Observed evidence — December 20, 2026

| Check | Result or evidence |
|---|---|
| CT 100 backup | Job finished successfully, 31 s, 322,070,620 bytes (~307.2 MiB) |
| CT 101 backup | Job finished successfully, 83 s, 1,547,982,426 bytes (~1.44 GiB) |
| Total latest compressed archive size | 1,870,053,046 bytes (~1.74 GiB) |
| Original guest restart | CT 100 and CT 101 running after backups |
| Compressed archive integrity | Both `zstd -t` tests completed successfully |
| Independent media copy | Both archive SHA-256 checks returned OK on the USB |
| Returned Pi-hole archive | SHA-256 OK before recovery |
| Archive restore elapsed time | 38.984 s; 945,971,200 bytes (903 MiB) extracted |
| Recovered disk | `local-lvm:vm-199-disk-0`, 4 GiB; separate physical HDD |
| Network isolation | `net0` removed; boot output showed only loopback |
| Container start command | 3.260 s |
| Restore + start command total | 42.244 s (not full end-to-end RTO) |
| OS verification | Debian GNU/Linux 13.7 (trixie), hostname pihole-restore-test |
| Pi-hole service | FTL active, blocking enabled; TCP and UDP port 53 listening |
| Functional DNS check | `pi.hole` resolved to 127.0.0.1 with NOERROR; dig reported 0 ms |
| Recovered data | `gravity.db`, `pihole-FTL.db`, `pihole.toml`, `dnsmasq.conf` and TLS files present |
| Cleanup | CT 199 shut down and deleted, logical volume removed, local-lvm again reported 0% used; originals still running |

Representative sanitized output (no secrets or query logs):

```text
Backup job finished successfully
vzdump-lxc-100-2026_12_20-14_09_24.tar.zst: OK
vzdump-lxc-101-2026_12_20-14_06_42.tar.zst: OK
restore real    0m38.984s
start   real    0m3.260s
FTL is listening on port 53
Pi-hole blocking is enabled
status: NOERROR
pi.hole.    0    IN    A    127.0.0.1
Query time: 0 msec
Logical volume "vm-199-disk-0" successfully removed.
```

The original containers briefly stopped during their own backups (31/83 s job duration). During the isolated recovery test they remained running, as verified by the guest listings.

### Limitations and next improvements

The observed result is a container-level recovery drill. No end-to-end outage/cutover time, production client DNS recovery, upstream DNS, real blocked-domain response, full database integrity check, load test, or Docker/Uptime Kuma restoration was exercised. File presence and local service checks are meaningful but do not prove full application recovery under all failures. A true RTO/RPO target is not yet established; point-in-time manual backups do not ensure a scheduled RPO.

Next: configure scheduled backups and retention, securely maintain multiple copies, exercise Docker/Uptime Kuma restoration, verify upstream DNS on a controlled isolated network if needed, measure end-to-end recovery and document outcomes. Archive files and secret material must not be committed to this public repository.

## Reference

- [Proxmox Container Toolkit (pct)](https://pve.proxmox.com/pve-docs/pct.1.html)
- [Proxmox Backup and Restore (vzdump)](https://pve.proxmox.com/pve-docs/vzdump.1.html)
- [Project README](../README.md)
