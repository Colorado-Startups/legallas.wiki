# Rooms and Litigation

```mermaid
flowchart TB
  Owner["Company Owner"] --> Hub["Fundraising Room Hub (/rooms/) - Create Deal or Matter Rooms"]
  Hub --> Deal["Deal Room (Investors)"]
  Hub --> Matter["Matter Room (Outside Counsel)"]
  Deal --> DealSQL["Deal GuestScope - Excludes Privileged Folders & Matter Docs"]
  Owner --> Wizard["Litigation Wizard (/litigation/) - Hold + Director Triage -> Convert"]
  Wizard --> MatterSQL["Matter GuestScope - Reads Matter + Shared Privileged Folders"]
  Matter --> CounselAI["Read-Only Counsel AI - /connect?for=counsel"]
```

## Dual-Isolated `GuestScope` Boundary

| Principal | Deal Room Folders | Privileged Marks | Matter Room | AI Scope |
|---|---|---|---|---|
| Owner (`setCompany`) | All folders | Full owner visibility | Full read + conversion trigger | Read + gated Propose |
| Counsel (`decideDirector`) | Case-authorized folders | Can view matter-shared privileged docs | Director triage (`Keep` / `Remove`) | Read-only (`?for=counsel`) |
| Deal Investor | Invited folders only | Hidden fail-closed (`MAX_MARKS = 1000`) | Blocked (`404`) | Excluded from `matterRooms` |
| Litigation Conversion | Existing investor grants revoked (kept directors kept) | Pre-conversion AI grants paused (`stoppedByConversion`) | Manifest SHA-256 sealed | Requires owner re-approval |

## Room Management Endpoints

| Group | Primary Endpoints | Key Guards |
|---|---|---|
| Room Hub Owner API | `POST /api/rooms`, `POST /api/rooms/:room/folders`, `POST /api/rooms/:room/invite` | `normalizeRoomFolder` blocks `/privileged/i` & `from-counsel`; 45-seat warning |
| Guest Q&A | `/guest/comments.js` (`GUEST_ASSETS`) | Strict CSP `textContent`, thread & parent-document isolation |
| Litigation Convert | `GET /api/litigation`, `POST /api/litigation/directors`, `POST /api/litigation/convert` | Requires Legal Hold + Confirm Phrase; zero documents altered |
