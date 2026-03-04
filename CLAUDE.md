# Asset Register

Track company laptops, equipment, software licences, and office assets — who has what, when it expires, and what it's worth — powered by Commander Tables.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React + TypeScript + Vite + Tailwind CSS |
| Auth | Clerk (via WaymakerOS) |
| Data | Commander Tables (Supabase PostgreSQL) |
| Charts | recharts |
| QR Codes | qrcode.react |
| Hosting | Waymaker Host (EX app) |

## Documentation

| Folder | Contents |
|--------|----------|
| `docs/01-planning/product-requirements/` | PRD — data model, views, integration map |
| `docs/02-working/prompts/active/` | Build prompts — 4 phases with YAML front matter |
| `docs/02-working/sessions/` | Session briefs as you build |
| `docs/03-knowledge/` | Patterns discovered during the build |

## Build Phases

| Phase | Prompt | Status |
|-------|--------|--------|
| 1 — Register & List | `docs/02-working/prompts/active/phase-1-register-and-list.md` | todo |
| 2 — Assign & Track | `docs/02-working/prompts/active/phase-2-assign-and-track.md` | todo |
| 3 — Alerts & Reports | `docs/02-working/prompts/active/phase-3-alerts-and-reports.md` | todo |
| 4 — Dashboard & Polish | `docs/02-working/prompts/active/phase-4-dashboard-and-polish.md` | todo |

## Data Model (Quick Reference)

```
asset_categories ──< assets ──< asset_assignments
                       │
                  asset_maintenance
```

- **Category** defines asset types with optional depreciation period (e.g., Hardware depreciates over 3 years)
- **Asset** is the core record — one row per asset with auto-generated tag (AST-0001), status, purchase info, and warranty/licence tracking
- **Assignment** links an asset to a Clerk user — tracks who has what, when it was assigned, and condition on assign/return
- **Maintenance** logs service events on an asset — cost, description, next scheduled date

## Commander Integration

| Action | Commander Tool | API |
|--------|---------------|-----|
| All asset data | Tables | `commander-table-operations` → CRUD |
| Category management | Tables | `commander-table-operations` → CRUD on asset_categories |
| Assignment tracking | Tables | `commander-table-operations` → CRUD on asset_assignments |
| Maintenance logs | Tables | `commander-table-operations` → CRUD on asset_maintenance |
| Asset value metrics | Metrics | Dashboard queries (total value, depreciation, expiring items) |

## Critical Rules

- All data lives in Commander Tables — the app is the view + logic layer
- Auth via Clerk: `useAuth().getToken()` → Bearer token on all API calls
- API calls POST to `${SUPABASE_URL}/functions/v1/{function-name}` with `{ action, data }` body
- Asset tags auto-generated in AST-0001 format (zero-padded, incrementing per org)
- Depreciation calculated client-side using straight-line method: `current_value = purchase_price - (purchase_price / depreciation_years * years_since_purchase)`, floored at 0
- Design tokens: Slate `#475569` primary, Blue `#3B82F6` active/assigned, Yellow `#D97706` expiring soon, Red `#DC2626` expired/retired
- Use Geist font family
- All tables scoped by `organization_id` with RLS policies

## How to Build

1. Read the PRD: `docs/01-planning/product-requirements/asset-register-prd.md`
2. Work through each phase prompt in order
3. Update the YAML `status` field as you go: `todo` → `in-progress` → `review` → `done`
4. Write session briefs in `docs/02-working/sessions/completed/` between sessions

## Quick Reference

| What | How |
|------|-----|
| Dev server | `npm run dev` |
| Build | `npm run build` |
| Tables API | `commander-table-operations` → `query`, `insert`, `update`, `delete` |
| Asset tag format | `AST-XXXX` (e.g., AST-0001, AST-0042) |
| Depreciation | Straight-line by category `depreciation_years` field |
| Status values | `active`, `assigned`, `in-repair`, `retired`, `disposed` |
