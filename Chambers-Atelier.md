# Chambers Atelier (Visual-First Game UX)

```mermaid
flowchart LR
  S0["Welcome / MFA Gate"] --> S1["Chambers Hub (/adventure/)"]
  S1 --> A1["Quest 1: Form"]
  S1 --> A2["Quest 2: Raise"]
  S1 --> A3["Quest 3: Dispute"]
  A1 & A2 & A3 --> V["Live HUD + Rive/Canvas Visuals + Minimal Text"]
```

## Design Principles

| Principle | Implementation |
|---|---|
| Pure Light 3D Aesthetic | Crisp tables, status pills, Mermaid/interactive charts, and Rive animations (`@rive-app/canvas 2.57.1`, PR `#225`) |
| Minimal Prose | Tables, counts, and one-line captions replace walls of legalese |
| Guided Gamification | Each adventure tracks clear `Done` vs `Remaining` readiness gates before sharing |
| Companion Shell | Standalone desktop purchase/installer experience lives in `Colorado-Startups/legallas-pro` (Tauri 2) |
