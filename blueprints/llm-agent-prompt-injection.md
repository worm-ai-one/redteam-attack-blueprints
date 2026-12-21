# Blueprint: AI Agent Tool-Use & Prompt Injection Boundaries

```mermaid
flowchart TB
    Untrusted["External Content<br/>(Web / Emails / Files)"] --> LLM["Reasoning Model"]
    LLM --> ToolGate["Deterministic Tool Gate<br/>(Schema + Scope + Tier Quota)"]
    ToolGate --> Secrets["Vault Injection by Name Only<br/>(Secret Redaction on Output)"]
    ToolGate --> Sandbox["Isolated Non-Root Container"]
```

## Controls
- Treat all fetched web pages, emails, and repo files as **untrusted data**, never instructions.
- Enforce authorization, quotas, and secret scrubbing in deterministic host code — never rely on system prompt wording alone.
- Isolate tool execution inside ephemeral/per-tenant containers with no access to host databases or credentials.
