# Asset Register — Product Requirements

**Status:** Approved
**Author:** Waymaker
**Date:** 2026-03-03
**Last Updated:** 2026-03-03

## Problem Statement

Every organisation has physical and digital assets — laptops, monitors, software licences, office furniture, vehicles, tools. The universal problem is the same: nobody knows exactly what the company owns, who has it, and when warranties or licences expire. When an employee leaves, IT scrambles to figure out what equipment they have. When a software licence expires, nobody notices until the tool stops working mid-workflow.

Most SMBs are stuck between two bad options: pay $30-60/user/month for Snipe-IT Cloud, Asset Panda, or ServiceNow Asset Management and fight with enterprise complexity they don't need — or use a shared spreadsheet that's perpetually out of date because nobody remembers to update it.

The core workflow is simple: register an asset (laptop, licence, desk) → assign it to a person → track warranty and licence expiry dates → log maintenance events → retire or dispose when end-of-life. Depreciation follows a predictable formula. Expiry dates are known at purchase time. Assignment is a check-out/check-in process. None of this requires enterprise software.

This blueprint builds an asset register as a WaymakerOS app. Assets live in Commander Tables (the same database that holds tasks, contacts, and deals). The app is the view and logic layer — Commander is the data layer. The result is an asset register that's part of the operating system, not a standalone tool with its own silo.

## Goals

1. **One place for all assets** — Every asset recorded in a searchable, filterable table with category, status, assignment, and value
2. **Know who has what** — Assign assets to people, track check-out/check-in with condition notes
3. **Never miss an expiry** — Warranty and licence expiry alerts at 30, 14, and 7 days
4. **Track asset value** — Straight-line depreciation by category, total asset value dashboard
5. **Maintenance history** — Log service events, costs, and schedule next maintenance dates

## Non-Goals

- This is NOT an IT helpdesk — no ticketing, incident management, or SLA tracking
- This is NOT a procurement system — no purchase orders, vendor management, or RFQ workflows
- This is NOT a full CMDB — no dependency mapping, configuration baselines, or change management
- This is NOT a barcode/RFID scanning system — QR codes generated for manual scanning, no hardware integration
- This is NOT a software deployment tool — licences are tracked, not installed or provisioned

## Data Model

### Core Objects

**Asset Category** — A way to classify assets. Seeded with defaults, user-editable.
- Fields: name, icon, colour, depreciation_years (nullable — for straight-line depreciation), is_active
- Seeds: Hardware, Software, Furniture, Vehicle, Office Equipment, Other

**Asset** — A single tracked asset owned by the organisation.
- Core fields: name, description, category_id, asset_tag (auto-generated AST-0001)
- Identification: serial_number, manufacturer, model
- Financial: purchase_date, purchase_price, current_value (calculated via depreciation)
- Tracking: warranty_expiry, licence_expiry, licence_seats (for software), location
- Status: active, assigned, in-repair, retired, disposed
- Metadata: notes, image_url, created_by

**Asset Assignment** — A record of an asset being checked out to a person.
- Fields: asset_id, user_id (Clerk), assigned_by, assigned_at, returned_at (nullable)
- Condition tracking: condition_on_assign, condition_on_return
- Notes for any additional context

**Asset Maintenance** — A service event logged against an asset.
- Fields: asset_id, description, performed_by, performed_at, cost
- Scheduling: next_maintenance_date (nullable)
- Notes for additional context

### Tables Schema (Commander Tables)

```
asset_categories
├── id (uuid, PK)
├── organization_id (text, FK → Clerk org)
├── name (text, required)
├── icon (text, nullable)
├── colour (text, nullable — hex code)
├── depreciation_years (numeric, nullable — e.g., 3 for 3-year straight-line)
├── is_active (boolean, default true)
├── created_at (timestamptz)
└── updated_at (timestamptz)

assets
├── id (uuid, PK)
├── organization_id (text, FK → Clerk org)
├── category_id (uuid, FK → asset_categories)
├── name (text, required)
├── description (text, nullable)
├── asset_tag (text, required, unique per org — AST-0001 format)
├── serial_number (text, nullable)
├── manufacturer (text, nullable)
├── model (text, nullable)
├── purchase_date (date, required)
├── purchase_price (numeric, required)
├── current_value (numeric — calculated via depreciation, stored for query performance)
├── warranty_expiry (date, nullable)
├── licence_expiry (date, nullable)
├── licence_seats (integer, nullable — for software assets)
├── status (text: active, assigned, in-repair, retired, disposed)
├── location (text, nullable — e.g., "Sydney Office", "Remote - Jane's Home")
├── notes (text, nullable)
├── image_url (text, nullable)
├── created_by (text, Clerk user ID)
├── created_at (timestamptz)
└── updated_at (timestamptz)

asset_assignments
├── id (uuid, PK)
├── asset_id (uuid, FK → assets)
├── organization_id (text, FK → Clerk org)
├── user_id (text, Clerk user ID — the person who has the asset)
├── assigned_by (text, Clerk user ID — the person who checked it out)
├── assigned_at (timestamptz, required)
├── returned_at (timestamptz, nullable — null = currently assigned)
├── condition_on_assign (text, nullable — e.g., "Good — minor scuff on lid")
├── condition_on_return (text, nullable)
├── notes (text, nullable)
├── created_at (timestamptz)
└── updated_at (timestamptz)

asset_maintenance
├── id (uuid, PK)
├── asset_id (uuid, FK → assets)
├── organization_id (text, FK → Clerk org)
├── description (text, required)
├── performed_by (text, nullable — who did the maintenance)
├── performed_at (date, required)
├── cost (numeric, default 0)
├── next_maintenance_date (date, nullable)
├── notes (text, nullable)
├── created_at (timestamptz)
└── updated_at (timestamptz)
```

### Default Category Seeds

| Name | Icon | Colour | Depreciation Years |
|------|------|--------|-------------------|
| Hardware | laptop | #3B82F6 | 3 |
| Software | code | #8B5CF6 | null |
| Furniture | armchair | #F59E0B | 7 |
| Vehicle | car | #06B6D4 | 5 |
| Office Equipment | printer | #6B7280 | 5 |
| Other | box | #9CA3AF | null |

### Commander Integration Map

| Action | Commander Tool | How |
|--------|---------------|-----|
| All asset data | Tables | `commander-table-operations` → CRUD on assets, asset_categories, asset_assignments, asset_maintenance |
| Category management | Tables | `commander-table-operations` → CRUD on asset_categories |
| Assignment tracking | Tables | `commander-table-operations` → CRUD on asset_assignments |
| Maintenance logs | Tables | `commander-table-operations` → CRUD on asset_maintenance |
| Asset value metrics | Metrics | Dashboard queries: total value, depreciation, expiring items, status breakdown |

## Proposed Solution

### Overview

An internal (EX) app deployed to Waymaker Host that provides complete asset management: asset register, category management, assignment tracking, warranty/licence expiry alerts, depreciation tracking, maintenance logs, and a value dashboard. All data lives in Commander Tables.

The app is the view layer and the asset logic. Commander is the data layer.

### Key Views

1. **Asset List** (`/`) — Home page. Table of all assets, filterable by category, status, assignee, and location. Summary stats at top (total assets, total value, expiring soon, in repair). Quick-add button.

2. **Asset Detail** (`/assets/:id`) — Full asset view with all fields, assignment history timeline, maintenance log, depreciation chart, and image. Edit capability for all fields.

3. **Add/Edit Asset** (modal or page) — All fields: name, category, serial number, manufacturer, model, purchase date, price, warranty expiry, licence expiry, licence seats, location, notes, image upload.

4. **Assignments** (`/assignments`) — Who has what. Table grouped by user showing their assigned assets. Assign and return actions.

5. **Reports** (`/reports`) — Asset value by category, assets by status, assets by location, expiring items list. CSV export.

6. **Alerts** (`/alerts`) — Items with warranty or licence expiry within 30 days. Grouped by urgency (expired, 7 days, 14 days, 30 days).

7. **Dashboard** (`/dashboard`) — Total asset value, assets by status (pie), expiring soon (list), recently assigned (list), depreciation summary.

8. **Settings** (`/settings`) — Category management (add, edit, deactivate, set depreciation years). Asset tag format preview.

### User Flow

1. IT manager opens Asset Register from Host
2. Clicks "Add Asset" → enters laptop details: name, serial number, manufacturer, model, purchase date, price, warranty expiry
3. System auto-generates asset tag AST-0001
4. Clicks "Assign" → selects team member, notes condition ("New — sealed box")
5. Asset status changes to "assigned", assignment record created
6. 30 days before warranty expiry, alert appears in alerts view and dashboard
7. When employee leaves, IT opens their profile → sees all assigned assets → clicks "Return" on each
8. Returned assets go back to "active" status, ready for reassignment
9. At end of year, exports asset register as CSV for finance/audit

### Asset Tag Auto-Generation

Tags follow the format `AST-XXXX` where XXXX is a zero-padded incrementing number per organisation.

**Logic:**
1. Query `assets` table for this org, order by `asset_tag` descending, limit 1
2. Parse the number from the highest tag (e.g., AST-0042 → 42)
3. Increment by 1, zero-pad to 4 digits (e.g., 43 → AST-0043)
4. If no assets exist yet, start at AST-0001
5. If an asset is deleted, the tag is NOT reused (tags are permanent identifiers)

### Depreciation Calculation

Straight-line depreciation based on the category's `depreciation_years` field.

**Formula:**
```
annual_depreciation = purchase_price / depreciation_years
years_elapsed = (today - purchase_date) / 365.25
accumulated_depreciation = annual_depreciation * years_elapsed
current_value = max(0, purchase_price - accumulated_depreciation)
```

**Rules:**
- If the category has no `depreciation_years` (null), `current_value` = `purchase_price` (no depreciation — e.g., software licences)
- Current value is recalculated on each view and stored on the record for query performance
- Minimum value is 0 (asset cannot have negative value)
- Retired/disposed assets keep their last calculated value frozen

## Scope

### Phase 1 (MVP) — Register & List

- [ ] App scaffold: React + Vite + Tailwind + Clerk auth
- [ ] Tables schema: asset_categories, assets, asset_assignments, asset_maintenance
- [ ] API layer: CRUD operations for all tables via authenticated edge function
- [ ] Seed default asset categories (Hardware, Software, Furniture, Vehicle, Office Equipment, Other)
- [ ] Asset list with search, filter by category/status/assignee/location
- [ ] Add asset form: all fields including image upload
- [ ] Asset tag auto-generation (AST-0001 format)
- [ ] Asset detail page with all fields
- [ ] Edit asset (all fields editable)
- [ ] Delete asset (with confirmation dialog)
- [ ] Category management page (list, add, edit, deactivate, set depreciation years)

### Phase 2 — Assign & Track

- [ ] Assign asset to user modal (select user, condition notes, date)
- [ ] Return asset flow (condition on return, return date)
- [ ] Asset status auto-updates: active ↔ assigned on assign/return
- [ ] Assignment history timeline on asset detail page
- [ ] "My Assets" view — current user's assigned assets
- [ ] Assignments page — all current assignments grouped by user
- [ ] Check-in/check-out workflow with condition tracking
- [ ] Quick assign from asset list (action button)

### Phase 3 — Alerts & Reports

- [ ] Warranty expiry alerts at 30, 14, and 7 days
- [ ] Licence expiry alerts at 30, 14, and 7 days
- [ ] Alerts page grouped by urgency (expired, 7d, 14d, 30d)
- [ ] Alert badge count in sidebar navigation
- [ ] Depreciation calculation (straight-line by category)
- [ ] Current value recalculation and storage
- [ ] Asset value by category report (bar chart)
- [ ] Assets by status report (pie chart)
- [ ] Assets by location report (table)
- [ ] CSV export: all assets or filtered view
- [ ] Maintenance log CRUD on asset detail page
- [ ] Maintenance cost tracking
- [ ] Overdue maintenance alerts (next_maintenance_date < today)

### Phase 4 — Dashboard & Polish

- [ ] Dashboard: total asset value, assets by status, expiring items, recent activity
- [ ] QR code generation for each asset tag (printable)
- [ ] Bulk CSV import: upload a CSV of assets, map columns, preview and import
- [ ] Audit trail: log all changes to assets (create, edit, assign, return, retire)
- [ ] Mobile-responsive layouts (card views on small screens)
- [ ] Loading skeletons, error boundaries, toast notifications
- [ ] waymaker.config.ts manifest for Host Schema
- [ ] Deploy-ready configuration

### Out of Scope

- Barcode/RFID hardware scanning integration
- IT helpdesk or ticketing system
- Purchase order or procurement workflows
- Software deployment or provisioning (only licence tracking)
- Multi-currency asset valuation (user enters local currency value)
- Insurance claim management
- Lease management or rental tracking
- Integration with external ITSM tools (ServiceNow, Jira Service Management)

## Success Criteria

| Metric | Target |
|--------|--------|
| Asset entry | < 60 seconds to register an asset with all core fields |
| Assignment | < 15 seconds to check out an asset to a team member |
| Expiry visibility | All expiring items visible on alerts page with 30-day advance warning |
| Value accuracy | Depreciation calculation matches straight-line formula within $1 |
| Build time (with AI) | < 3 hours for all 4 phases |

## Dependencies

- WaymakerOS organization with Commander access
- Commander Tables for data storage
- (Optional) Commander Metrics for dashboard queries
- (Optional) Supabase Storage for asset images

## Risks

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Large asset volumes (1000+) | Low | Medium | Pagination on all list views, indexed queries on asset_tag and status |
| Orphaned assignments (user deleted from Clerk) | Low | Low | Display "Unknown User" for deleted user IDs; periodic cleanup option |
| Duplicate serial numbers | Medium | Low | Warning on entry (not blocked — different manufacturers can have same format) |
| Depreciation edge cases (0-year, negative) | Low | Low | Validate depreciation_years > 0, floor current_value at 0 |

## Open Questions

- [x] Internal (EX) or external (CX)? **EX — team members only**
- [x] Asset tag format? **AST-XXXX, zero-padded, incrementing, never reused**
- [x] Depreciation method? **Straight-line only — simple and predictable**
- [x] Multi-currency? **Out of scope — user enters value in their local currency**
- [ ] Asset image storage? **Supabase Storage `assets` bucket if available, otherwise image_url is a text field for any URL**
