# Proxmox Windows VM backup and isolated restore

Companion to the [recovery case study](active-directory-disaster-recovery.md). Commands below are either observed in the session or labelled as repeatable guidance. Do not run against an existing VM ID or connect a duplicate domain controller to the live LAN.

## 1. Inventory and capacity

On the Proxmox host:

```bash
qm list
pvesm status
free -h
lvs -o lv_name,lv_size,data_percent,metadata_percent pve/data
pvesm list external-backup --vmid 102
pvesm list external-backup --vmid 103
```

The DC archive was listed as `vzdump-qemu-102-2026_12_05-12_21_29.vma.zst` (9,351,894,411 bytes). The workstation was backed up while stopped using:

```bash
vzdump 103 --storage external-backup --mode stop --compress zstd
```

![05-client-backup-success](../images/recovery-2026-12-05/05-client-backup-success.png)

The workstation archive was stored under `/mnt/plex-media/proxmox-backups/dump/`. The two storage labels report identical capacity; independent physical copies are not established.

## 2. Prepare isolation before starting copies

Observed bridge configuration:

```text
auto vmbr1
iface vmbr1 inet manual
    bridge-ports none
    bridge-stp off
    bridge-fd 0
```

![02-isolated-bridge](../images/recovery-2026-12-05/02-isolated-bridge.png)

For a repeat exercise, create the bridge in Proxmox networking without a physical uplink or gateway. Check routing, firewall and bridge membership. Keep restored VMs stopped until their NICs are attached only to vmbr1; disable automatic start. Preserve original VM configuration and backups.

## 3. Restore to unused IDs

Observed workstation restore command and equivalent DC procedure (verify archive IDs and unused target IDs first):

```bash
qmrestore "$(pvesm path 'external-backup:backup/vzdump-qemu-102-2026_12_05-12_21_29.vma.zst')" 106 --storage local-lvm --unique 1
qmrestore "$(pvesm path 'external-backup:backup/vzdump-qemu-103-2026_12_05-19_12_10.vma.zst')" 107 --storage local-lvm --unique 1
```

Use Hardware > Network Device to change each restored NIC to vmbr1 while stopped, retaining the appropriate adapter settings. Set names and disable start at boot. Unique MAC addresses do not change guest hostname or domain identity.

![06-client-restore-thin-pool-warning](../images/recovery-2026-12-05/06-client-restore-thin-pool-warning.png)

The restore warned that provisioned thin volumes exceeded pool capacity and autoextension protection was not enabled. Check actual data and metadata usage and stop if capacity is unsafe.

## 4. Start and validate

Start recovered DC first, then client. Verify guest IPv4 settings and client DNS pointing at recovered DC 192.168.1.12. The recovered DC reused the original address on the separate bridge. Check client-to-DC ping, DNS A/SRV records and lack of reachability to live host/gateway. See the [trust incident](machine-account-trust-recovery.md) for authentication repair.

![08-dns-and-isolation-tests](../images/recovery-2026-12-05/08-dns-and-isolation-tests.png)

## 5. Close the exercise

Shut down recovered client before recovered DC. Check `qm list`, `qm config 106`, `qm config 107`, `free -h`, `pvesm status` and thin-pool usage. Final readings: 10 GiB available RAM, 21 MiB swap used, data 32.88%, metadata 1.71%. Original DC running, original client stopped, recovery VMs stopped. Do not reconnect recovered DC to the live network.

![22-final-host-status](../images/recovery-2026-12-05/22-final-host-status.png)
