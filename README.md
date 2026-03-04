# Asset Register

A complete asset management app built on WaymakerOS. Track company laptops, equipment, software licences, and office assets — who has what, when it expires, and what it's worth — all integrated with Commander Tables and Metrics.

## What You Get

- **Asset List** — All assets in a searchable, filterable table with category badges, status indicators, and asset tags
- **Assign to People** — Check out assets to team members, track who has what, log condition on assign and return
- **Warranty & Licence Tracking** — See when warranties expire and software licences are due for renewal
- **Expiry Alerts** — Automatic warnings at 30, 14, and 7 days before warranty or licence expiry
- **Depreciation Tracking** — Straight-line depreciation by category, see current value vs purchase price
- **Maintenance Log** — Record service events, costs, and schedule next maintenance dates
- **Asset Value Dashboard** — Total asset value, breakdown by category and status, expiring items, recent activity

## Commander Tools Used

| Tool | How the Asset Register Uses It |
|------|------|
| **Tables** | All asset data (assets, categories, assignments, maintenance) |
| **Metrics** | Total asset value, depreciation, expiry alerts, status breakdown |

## How to Build

1. Clone this blueprint into your project
2. Open `CLAUDE.md` — it's the router file for your AI coding tool
3. Read the PRD in `docs/01-planning/product-requirements/`
4. Work through the 4 phase prompts in `docs/02-working/prompts/active/`
5. Point Claude Code, Cursor, or Codex at each phase and build

**Estimated build time:** 2-3 hours across all 4 phases.

## Build Phases

| Phase | What You Get |
|-------|-------------|
| 1 — Register & List | App scaffold, schema, asset CRUD with all fields, category management, asset tag auto-generation, asset list with search/filter |
| 2 — Assign & Track | Assign asset to user, return flow, assignment history, "My Assets" view, check-in/check-out with condition tracking |
| 3 — Alerts & Reports | Warranty/licence expiry alerts, depreciation calculation, asset value reports, CSV export, maintenance log |
| 4 — Dashboard & Polish | Dashboard with total value and status breakdown, QR codes for asset tags, bulk CSV import, audit trail, mobile responsive |

## Prerequisites

- WaymakerOS organization with Commander access
- Commander Tables enabled
- (Optional) Commander Metrics for dashboard queries
