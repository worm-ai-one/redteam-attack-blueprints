# Blueprint: Cloud Metadata & SSRF Defense

```mermaid
flowchart LR
    User["Untrusted URL Input"] --> Parser["Strict URL Parser<br/>(Allow http/https only)"]
    Parser --> DNS["Resolve IP Before Connect"]
    DNS --> Guard{"RFC1918 / Loopback /<br/>169.254.169.254?"}
    Guard -->|Yes| Block["BLOCK (HTTP 403)"]
    Guard -->|No| Proxy["Egress Proxy (IMDSv2 Hop Limit = 1)"]
```

## Key Mitigations
- Enforce IMDSv2 with hop limit `1` on cloud instances.
- Validate resolved IP addresses *after* DNS resolution to block DNS rebinding.
- Re-validate every HTTP redirect target against the same egress blocklist.
