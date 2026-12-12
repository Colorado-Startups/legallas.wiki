# Rooms, Fundraising & Litigation (`Raise` & `Dispute`)

```mermaid
flowchart TB
  OWN["Room Owner (Full Control + MFA)"] --> RAISE["Raise Room (Scoped Guest Grants)"]
  OWN --> DISP["Dispute / Litigation Room (Hold + Privilege)"]
  RAISE --> CHK["Compliance & Regulator Checks (/checks/, /regulator/)"]
  DISP --> CHR["Chronology + Claims + DCF/Settlement TS Calculators"]
```

## Stage Matrix

| Stage | Primary Routes | Core Controls |
|---|---|---|
| **Raise (Venture / Angel)** | `/rooms/`, `/binder/`, `/regulator/`, `/checks/` | Scoped guest room grants, Clean Data Room sharing, investor checklist tracking |
| **Dispute (Litigation)** | `/litigation/`, `/claims/`, `/complaint/`, `/chronology/`, `/hold/`, `/ask` | Litigation hold notices, privilege isolation, chronological citations, TS DCF & settlement math (PR `#214`) |
| **Visual Analysis** | `/visual/`, `/activity` | Interactive charts, evidence maps, audit trail |
