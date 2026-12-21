# Blueprint: JWT & OAuth 2.0 Threat Model

```mermaid
flowchart TD
    Auth["OAuth / Token Endpoint"] --> V1["alg: none / Key Confusion"]
    Auth --> V2["Missing State / PKCE"]
    Auth --> V3["Open Redirect on redirect_uri"]
    Auth --> V4["Over-Privileged Scopes"]
    V1 --> M1["Enforce Asymmetric Allowlist + iss/aud"]
    V2 --> M2["Require S256 PKCE + CSPRNG state"]
    V3 --> M3["Exact Match Redirect URI Registry"]
    V4 --> M4["Least-Privilege Token Scoping & Short TTL"]
```

## Review Checklist
- Reject tokens with unexpected `alg`, missing `exp`, or mismatched `iss`/`aud`.
- Bind refresh tokens to rotation families with reuse detection.
- Never leak access tokens inside URL query strings or referrer headers.
