# MITRE ATT&CK Defensive Mapping Matrix

| Tactic | Technique ID | Audit Focus | Primary Control |
|---|---|---|---|
| Reconnaissance | `T1595` | External asset exposure | Minimal public endpoints, clean `robots.txt` / `security.txt` |
| Initial Access | `T1190` | Public API exploitation | Strict validation, WAF, bot mitigation, auth rate limits |
| Execution | `T1059` | Container command abuse | Non-root user, read-only rootfs, CPU/RAM/PID quotas |
| Persistence | `T1136` | Unlimited account creation | Email verification, Turnstile, IP registration rate limits |
| Privilege Escalation | `T1548` | Mass assignment / RBAC bypass | Server-side field whitelisting, strict `401`/`403` separation |
| Credential Access | `T1552` | Secrets in logs / responses | Output secret scrubbing, vault isolation |
| Discovery | `T1046` | Internal bridge scanning | `enable_icc: false`, RFC1918 egress block |
