# Recovery network — December 5, 2026

```mermaid
flowchart TB
  subgraph Host[Lenovo Proxmox host]
    subgraph Live[vmbr0 — live LAN]
      DC[VM 102 DC-01 / 192.168.1.12]
      PC[VM 103 Windows client]
    end
    subgraph Recovery[vmbr1 — isolated bridge, no physical uplink]
      RDC[VM 106 recovered DC / 192.168.1.12]
      RPC[VM 107 recovered Windows client]
      RPC <-->|DNS / AD / SMB| RDC
    end
    B[External backup storage]
    B -. restore .-> RDC
    B -. restore .-> RPC
  end
  Router[Home router / 192.168.1.254] --- Live
```

No network link between the two bridges is intended. The duplicate DC address is intentional only inside recovery. Host and gateway ping tests from the recovered client failed. Both recovered VMs were stopped at close. Diagram is scoped to Windows recovery, not the entire homelab.
