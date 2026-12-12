# Guardrails, Security & CI

```mermaid
flowchart LR
  PR["claude/* PR"] --> CI["checks + DCO + screens + CodeQL + Devin Review"]
  CI --> REV["Fresh pr-reviewer (Pinned SHA)"]
  REV --> MQ["Merge Queue (ci-ok + main)"]
  MQ --> MAIN["main -> Downstream product.lock Bump"]
```

## Required Security & Quality Gates

| Control | Exact Rule | Reference |
|---|---|---|
| Zero Case Data | Never commit customer docs, party names, hostnames, or account IDs; use `Doe v. Harbor Labs` (`DOE`) fixture only | `AGENTS.md`, `web/scripts/case-text-scan.ts` |
| `REQUIRE_MFA` Order | Enroll strong factor (`hwk`, `swk`, `otp`, biometrics; never `emailotp`) at `/AddMfaDevice` FIRST before enabling `REQUIRE_MFA="1"` | `web/README.md#L196`, `web/worker/mfa.ts#L40` |
| Cloudflare WAF Split | Custom WAF rules work on Free plan; Managed & OWASP rulesets require Pro plan or above | `web/README.md#L291`, `docs/security/data-and-network.md` |
| Quality & Speed | `17` process maps (`process/maps.json`), `npm run check`, `check-pages.ts`, `goal-check.ts` | `quality-speed/README.md` |
| CI Merge Flow | DCO signed commits (`git commit -s`), fresh independent review at pinned head SHA, merge queue (`ci-ok`, `dco`) | `.github/workflows/ci.yml` |
