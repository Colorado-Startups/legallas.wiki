# Startup Formation (`Form`)

```mermaid
flowchart LR
  F["1. Founder Profile & Entity (/entity)"] --> C["2. Gap Checklist (/checklist)"]
  C --> G["3. Stock & 83(b) Proposals (/proposals)"]
  G --> S["4. Sealed Records & Timeline (/documents/)"]
```

## Key Formation Mechanics

| Feature | Behavior | Verification / PR |
|---|---|---|
| 83(b) Election Deadline | Computes deadline strictly from grant/formation source without fallback drift; honors `26 CFR 301.7503-1(b)` weekends/holidays | PR `#221`, `#230`, `#232` |
| Founder Optimistic Locking | Enforces `founderRevision` to prevent stale overwrites and conversion seal races | PR `#215`, `#230` |
| OCR & Extraction | `EXTRACTOR_VERSION = 4` aligned post-C4 extraction pipeline | PR `#227` |
| Templates & Binder | Guided agreements, board consents, and live `/checklist` gap tracking | `/template`, `/binder/` |
