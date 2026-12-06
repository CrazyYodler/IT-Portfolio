# Recovering a Windows domain from Proxmox backups

**December 5, 2026 · Personal homelab · Guided recovery and troubleshooting exercise**

I wanted to find out whether my Windows domain backups were actually usable, rather than just checking that a backup file existed. I restored the domain controller and Windows 11 client as separate VMs on an isolated bridge. The restored client could find the domain controller but its machine-account trust test failed. I worked through DNS, connectivity, time and authentication checks before repairing the secure channel without removing the computer from the domain.

## What I recovered

| Original | Recovery copy | Network |
|---|---|---|
| VM 102 DC-01 | VM 106 dc01-recovery | vmbr1 |
| VM 103 WIN11-CLIENT | VM 107 win11-client-recovery | vmbr1 |

[Recovery network diagram](../diagram/recovery-network.md) · [Recovery procedure](proxmox-backup-restore.md) · [Trust incident](machine-account-trust-recovery.md) · [Evidence index](../images/recovery-2026-12-05/README.md)

## Results

| Check | Observed result |
|---|---|
| Client backup | Successful; 22.18 GB archive reported, 6 min 14 sec |
| Restored DC connectivity | True |
| Live host and gateway ping | False for both |
| AD DNS A and LDAP SRV records | Resolved to recovered DC |
| TCP 88, 135, 389, 445 | All reachable |
| Machine trust before repair | False |
| Machine trust after repair and reboot | True |
| Domain administrator authentication | AD\Administrator; DC-01 logon server; Kerberos tickets |
| SYSVOL and NETLOGON | Both accessible in domain administrator session |
| Group Policy | Computer and user refresh successful; Default Domain Policy applied to computer |
| Final state | Recovery VMs stopped; original DC running |

![14-secure-channel-repair](../images/recovery-2026-12-05/14-secure-channel-repair.png)

![18-sysvol-netlogon-success](../images/recovery-2026-12-05/18-sysvol-netlogon-success.png)

![22-final-host-status](../images/recovery-2026-12-05/22-final-host-status.png)

## What I learned

A VM booting is not the same as a service being recovered. DNS and TCP connectivity worked while the machine trust test still failed. Repairing the trust and testing again after a restart gave me more useful evidence than simply rejoining the domain. Testing shares under the correct domain identity also mattered.

## Limits

This was a same-host lab recovery, not a production disaster or full forest recovery. The exact cause of the trust failure was not established; backup timing and machine-account password mismatch are plausible, not proven. ICMP tests alone do not prove complete isolation; bridge configuration provided additional evidence. Standard-user sign-in, custom GPOs, recovery time and recovery point objectives, off-host backup redundancy and full application recovery remain untested. The storage pool emitted thin-provisioning warnings during restore despite low final physical utilisation. I would monitor that before expanding the lab.
