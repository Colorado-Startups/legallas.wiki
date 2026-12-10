# Startup Formation

```mermaid
flowchart LR
  Entity["4 Entity Paths - CO LLC / CO Corp / DE LLC / DE C-Corp"] --> Profile["Startup Profile (/api/profile) - 0033_startup_profile.sql"]
  Profile --> Filler["Interactive Template Filler - 76 Templates (Upper + snake_case)"]
  Filler --> Packet["Formation Packet (/setup/) - Batch Save (<= 25 items / Chunk)"]
  Packet --> Vault["Data Room Markdown - 01-Founders / 02-Raise / 04-Investors"]
```

## 76 Non-README Template Inventory

| Tier | Path Pattern | Count | Notes |
|---|---|---|---|
| Founders | `founders/<slug>.md` | 38 | Includes CO/DE formation docs, vesting, 83(b) |
| Fundraising | `raise/<slug>.md` | 17 | SAFEs, notes, priced round checklists & forms |
| Investors | `investors/(angels\|fights\|funds\|groups)/<slug>.md` | 21 | YAML mapping `fields:` + lowercase `{{snake_case}}` |
| Excluded | `investors/README.md`, `founders/sub/*`, `held-back/` | 0 | Rejected by allowlist + symlink/traversal checks |

## Delaware Entity Slug Bridge & PII Guard

| Profile Slug | Template Front-Matter Slug | Resolution |
|---|---|---|
| `delaware-c-corporation` | `delaware-corporation` | Normalized via `canonicalEntityType` & `templateEntitySlug` |
| SSN / TAX IDs | `holdsPrintedNumber` check | Rejected (`400`) on `/api/profile` and `/api/setup/packet` |
| `83(b)` Election | `election83bDue` | Strict 30 calendar day clock from formation/transfer date |
