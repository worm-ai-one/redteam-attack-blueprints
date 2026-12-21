# Production SaaS Security Hardening Checklist (P0–P3)

## P0 — Critical Controls
- [ ] Rate-limit, bot-verify (Turnstile/hCaptcha), and email-verify self-registration
- [ ] Enforce per-tier quotas (requests/min, CPU-ms/day, memory, PIDs, timeout) on compute/exec endpoints
- [ ] Verify strict server-side authorization (`401` vs `403`) on every admin and billing route

## P1 — Network & Origin Protection
- [ ] Replace wildcard CORS (`*`) with an explicit origin allowlist when credentials are enabled
- [ ] Block sandbox egress to Docker gateway and private RFC1918 / cloud metadata ranges
- [ ] Separate internal DB/Redis networks from tenant execution networks

## P2 — Data Hygiene & Validation
- [ ] Strip internal versions, uptime, and pricing metadata from unauthenticated `/api/health` responses
- [ ] Enforce strict request-body whitelisting on all PATCH/POST endpoints
- [ ] Redact secrets across stdout, stderr, application logs, and audit trails

## P3 — Operational Polish
- [ ] Publish valid `robots.txt`, `sitemap.xml`, and `/.well-known/security.txt`
- [ ] Automate regular encrypted database backups with off-host retention
- [ ] Monitor anomalous burn rates, repeated 401/403 spikes, and container restarts
