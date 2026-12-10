# Guardrails and CI

```mermaid
flowchart LR
  Commit["Signed DCO Commit - (git commit -s)"] --> CI["GitHub Actions CI - check + test + build + dist-audit + secret-scan"]
  CI --> Views["mcp-views.yml - (views.generated.ts parity)"]
  CI --> Review["Independent pr-reviewer - (2-Pass Panel for Security PRs)"]
  Views --> MQ["Merge Queue - (SQUASH / ALLGREEN: ci-ok + dco)"]
  Review --> MQ
```

## Non-Negotiable Repository Guardrails

| Guardrail | Check File | Threshold / Rule |
|---|---|---|
| Strict CSP | `web/scripts/dist-csp.test.ts` | Zero inline `<script>`, `<style>`, `style=`, `on*=`, remote URLs |
| Eager JS Budget | `web/scripts/bundle-budget.ts` | `< 60 KB` gzipped per built page |
| Voice & UPL Boundaries | `web/scripts/copy-voice.test.ts` | Zero em dashes; A1 product notices preserved verbatim |
| Neutral Marks & Counsel | `mark-wording.test.ts`, `dist-company.test.ts` | No rendered `Privileged*`; no `counsel room` outside `[data-case-only]` |
| Token Discipline | `tokens-defined.test.ts`, `light-only.test.ts` | Pure light palette; zero retired tokens or hex literals |
| Additive Migrations | `web/worker/migrations.test.ts` | SHA-256 pinned SQL (`0001`-`0034`); `GLOB`/`LIKE <= 50` bytes |
| MacBook Air Rule | `CLAUDE.md` | Never run `npm install` or Playwright locally; run full suites in CI |
