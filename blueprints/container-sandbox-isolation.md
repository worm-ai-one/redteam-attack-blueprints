# Blueprint: Multi-Tenant Container Sandbox Isolation

```mermaid
flowchart TB
    subgraph Host["VPS / Host Kernel"]
        Core["SaaS Core API"]
        Proxy["Restricted Docker Socket Proxy<br/>(CONTAINERS/EXEC only · No VOLUMES/BUILD)"]
    end

    subgraph SandboxNet["Isolated Bridge Network (ICC = false)"]
        U1["Tenant A Container<br/>uid=1001 · RO RootFS · CapDrop=ALL"]
        U2["Tenant B Container<br/>uid=1001 · RO RootFS · CapDrop=ALL"]
        GW["Metered Egress Proxy Gateway<br/>Quota Enforcement & RFC1918 Block"]
    end

    Core --> Proxy
    Proxy --> U1
    Proxy --> U2
    U1 -->|Allowed Egress Only| GW
    U2 -->|Allowed Egress Only| GW
    U1 x--x U2
    U1 x--x Host
```

## Hardening Checklist

- `user: "1001:1001"` (non-root execution)
- `read_only: true` root filesystem with dedicated writable `/workspace` volume per tenant
- `cap_drop: ["ALL"]` and zero Docker socket mounts inside tenant containers
- `enable_icc: "false"` to prevent lateral container-to-container movement
- Hard ceilings on `memory`, `cpus`, `pids_limit`, and per-command timeouts
- Block metadata IP `169.254.169.254` and RFC1918 internal subnets on egress
