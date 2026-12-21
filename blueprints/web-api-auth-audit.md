# Blueprint: Web & API Authentication Audit (OWASP API Top 10)

```mermaid
sequenceDiagram
    participant Client
    participant Edge as Reverse Proxy / WAF
    participant API as SaaS API
    participant DB as Database

    Client->>Edge: POST /api/auth/login
    Edge->>API: Forward + X-Real-IP
    API->>DB: Verify Scrypt/Argon2 Hash
    API-->>Client: Set-Cookie (HttpOnly; Secure; SameSite=Lax)

    Note over Client,API: State-Changing Request Validation
    Client->>API: PATCH /api/auth/preferences (strict schema)
    API->>API: Check Origin Allowlist (No * with Credentials)
    API->>API: Reject Unknown Keys (HTTP 400)
    API-->>Client: 200 OK (Whitelisted Fields Only)
```

## High-Priority Controls

1. **CORS Allowlist**: Never combine `Access-Control-Allow-Origin: *` with `Access-Control-Allow-Credentials: true`.
2. **Strict Schema Validation**: Explicitly reject privileged keys (`role`, `plan`, `coins`, `isAdmin`) on user-facing PATCH/POST routes.
3. **Opaque Session Tokens**: Prefer signed random session IDs stored server-side over long-lived stateless JWTs.
4. **Rate Limiting & Bot Mitigation**: Protect `/register`, `/login`, `/forgot`, and expensive compute endpoints per IP and per account.
5. **Minimal Public Telemetry**: Keep `/api/health` minimal (`{"status":"ok"}`) and gate verbose metrics behind admin auth.
