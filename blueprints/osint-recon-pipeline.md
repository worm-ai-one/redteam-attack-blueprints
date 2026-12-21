# Blueprint: Structured Passive-to-Active OSINT Pipeline

```mermaid
flowchart LR
    Scope["Define Authorized Scope<br/>(Domains / CIDRs)"] --> Passive["Passive Discovery<br/>DNS · CT Logs · Public Metadata"]
    Passive --> Normalize["Normalize & Deduplicate<br/>Assets / Subdomains"]
    Normalize --> Verify["Authorized Verification<br/>HTTP Headers · TLS · Status"]
    Verify --> Report["Structured Findings<br/>JSON / Markdown + Citations"]
```

## Operational Guardrails

- Store explicit scope boundaries before running automated discovery.
- Separate passive collection from active probing; respect rate limits at every stage.
- Redact discovered credentials/tokens automatically in logs and reports using vault placeholders.
