# Next-Up Roadmap (`c1d76fa`)

```mermaid
flowchart LR
  C["Closed in #234: #166 #167 #168 #169 #180"] --> P1["P1: #11 Person Guard"]
  P1 --> P2["P2: #182 #233 #181 #173 #172 #162 #156"]
  P2 --> P3["P3: #174 #165 #163 #35"]
```

## Recently Completed (`#220` - `#234`)

| Item | Outcome |
|---|---|
| `PR #234` (`c1d76fa`) | Closed `#166`, `#167`, `#168`, `#169`, `#180` (README WAF plan split, MFA setup order, exact loopback host docs, `quality-speed/README.md`) |
| `PR #222 #224 #225` (`06fb21f`) | Merged actions group, `jose 6.2.19`, `@rive-app/canvas 2.57.1` |
| `PR #232` (`529b219`) | Fixed 83(b) holiday extension + removed stale `C4` references |
| `PR #220` (`9f94f18`) | Retired legacy Swift codebase (`0` Swift files; `95.8%` TypeScript) |

## Priority Queue (Matches [Project Board #6](https://github.com/orgs/Colorado-Startups/projects/6))

| Priority | Issue | Summary |
|---|---|---|
| `P1` | [#11](https://github.com/Colorado-Startups/legallas/issues/11) | Person guard: eval before release, Copilot base instructions, two more verbs (`PR #208` landed shard 1/3) |
| `P2` | [#182](https://github.com/Colorado-Startups/legallas/issues/182) | Harden: HSTS check should verify the header the room actually sends |
| `P2` | [#233](https://github.com/Colorado-Startups/legallas/issues/233) | Fix `web/scripts/page-css.test.ts` Vite CSS preload regex for Astro/Vite bump (unblocks `#223` minor upgrade) |
| `P2` | [#181](https://github.com/Colorado-Startups/legallas/issues/181) | Room sign-in: document passkey, social OAuth, email code, authenticator methods via buyer Access |
| `P2` | [#173](https://github.com/Colorado-Startups/legallas/issues/173) | `fixture-room.yml` gains `workflow_call` |
| `P2` | [#172](https://github.com/Colorado-Startups/legallas/issues/172) | Docs: room's Cloudflare zone must sit in room's account |
| `P2` | [#162](https://github.com/Colorado-Startups/legallas/issues/162) | First-install steps for D1, R2, KV, AI Search, Gateway, Access |
| `P2` | [#156](https://github.com/Colorado-Startups/legallas/issues/156) | Provision `replica-eval` GitHub environment |
| `P3` | [#174](https://github.com/Colorado-Startups/legallas/issues/174) | Docs: sign-in alerts on a zone that already has mail |
| `P3` | [#165](https://github.com/Colorado-Startups/legallas/issues/165) | Seed fictional `Doe v. Harbor Labs` room into deployed instance |
| `P3` | [#163](https://github.com/Colorado-Startups/legallas/issues/163) | Document room `product.lock` version pin and update flow |
| `P3` | [#35](https://github.com/Colorado-Startups/legallas/issues/35) | Process page maps for actions, ci-overview, pull-requests |

## Cross-Repo Dependencies

| Repo | Tracking | Focus |
|---|---|---|
| `Colorado-Startups/legallas-pro` | Board `#12`, Issues `#254 #255 #257 #267 #329 #330` | Tauri 2 installer, Store releases (Apple / Microsoft App Store), Linux OSS builds |
