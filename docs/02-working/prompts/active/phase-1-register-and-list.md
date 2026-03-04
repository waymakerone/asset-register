---
sync:
  type: doc
  layer: Asset Register
build:
  status: todo
  phase: 1
  priority: P0
  depends_on: []
  started_at: null
  completed_at: null
---

# Phase 1: Register & List

**Goal:** App scaffold with auth, data schema, category management with seeded defaults, asset CRUD with all fields, auto-generated asset tags (AST-0001), and a searchable/filterable asset list with asset detail page.

**PRD Reference:** `docs/01-planning/product-requirements/asset-register-prd.md` — Phase 1

---

## What to Build

### 1. Project Setup

Create a React + Vite + TypeScript + Tailwind app.

**Files:**
- `src/main.tsx` — Clerk provider wrapper
- `src/App.tsx` — Router with routes: `/`, `/assets/:id`, `/assignments`, `/reports`, `/alerts`, `/dashboard`, `/settings`
- `src/lib/api.ts` — Authenticated fetch helper for Commander Tables
- `src/lib/types.ts` — TypeScript interfaces for Asset, AssetCategory, AssetAssignment, AssetMaintenance
- `src/lib/depreciation.ts` — Depreciation calculation utilities
- `src/lib/asset-tag.ts` — Asset tag generation utility
- `src/index.css` — Tailwind base + design tokens

**Auth pattern:**
```typescript
import { useAuth } from '@clerk/clerk-react'

const { getToken } = useAuth()
const token = await getToken()

const res = await fetch(`${SUPABASE_URL}/functions/v1/commander-table-operations`, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${token}`,
  },
  body: JSON.stringify({ action: 'query', data: { table: 'assets', filters: {} } }),
})
```

### 2. Database Schema

Create these tables in Commander Tables. Use the API or run migrations directly.

**asset_categories** — Seed with defaults:

| name | icon | colour | depreciation_years |
|------|------|--------|-------------------|
| Hardware | laptop | #3B82F6 | 3 |
| Software | code | #8B5CF6 | null |
| Furniture | armchair | #F59E0B | 7 |
| Vehicle | car | #06B6D4 | 5 |
| Office Equipment | printer | #6B7280 | 5 |
| Other | box | #9CA3AF | null |

**assets** — See PRD for full schema. Key fields: name, category_id, asset_tag, serial_number, manufacturer, model, purchase_date, purchase_price, current_value, warranty_expiry, licence_expiry, licence_seats, status, location, notes, image_url, created_by.

**asset_assignments** — See PRD. Created in Phase 1, populated in Phase 2.

**asset_maintenance** — See PRD. Created in Phase 1, populated in Phase 3.

### 3. API Layer

Create a service module for each entity:

```
src/services/
├── assets.ts        — list, get, create, update, delete
├── categories.ts    — list, get, create, update, toggleActive
├── assignments.ts   — list, getByAsset, getByUser, create, return
└── maintenance.ts   — list, getByAsset, create, update, delete
```

All table operations go through `commander-table-operations` edge function with the appropriate table name and action.

### 4. Asset Tag Generation

Auto-generate tags in `AST-XXXX` format.

**File:** `src/lib/asset-tag.ts`

```typescript
async function generateAssetTag(token: string): Promise<string> {
  // 1. Query assets table, order by asset_tag DESC, limit 1
  // 2. Parse number from highest tag (e.g., AST-0042 → 42)
  // 3. Increment by 1, zero-pad to 4 digits
  // 4. If no assets, return "AST-0001"
  // 5. Tags are never reused even if an asset is deleted
}
```

**Rules:**
- Format: `AST-` prefix + 4-digit zero-padded number
- Incrementing per organisation (scoped by organization_id)
- Never reused — if AST-0005 is deleted, next tag is still AST-0006+
- Read-only in the UI (auto-generated, not user-editable)

### 5. Asset List (/)

The home page. A table of all assets with summary stats and quick actions.

**Summary bar at top:**
- Total assets (count)
- Total value (sum of current_value)
- Expiring soon (count where warranty_expiry or licence_expiry within 30 days)
- In repair (count where status = in-repair)

**Table columns:**
- Asset Tag (monospace font, e.g., AST-0001)
- Name (searchable)
- Category (coloured badge matching category colour)
- Status (badge: active=green, assigned=blue, in-repair=yellow, retired=grey, disposed=red)
- Assigned To (user name or "—" if unassigned)
- Purchase Date (formatted date)
- Purchase Price (formatted currency, right-aligned)
- Current Value (formatted currency, right-aligned — depreciated value)
- Location (text or "—")
- Warranty Expiry (date — highlighted yellow if within 30 days, red if expired)
- Licence Expiry (date — highlighted yellow if within 30 days, red if expired)

**Filters:**
- Category dropdown (multi-select)
- Status dropdown (multi-select)
- Assignee dropdown (list of users from assignments)
- Location text search
- Search by name, asset tag, serial number, manufacturer, or model

**Sorting:**
- Click column headers to sort ascending/descending
- Default: newest first (created_at DESC)

**Actions:**
- "Add Asset" button → opens add asset modal/page
- Click row → navigate to asset detail
- Bulk select → bulk delete (active/unassigned only), bulk retire

**Empty state:** "No assets registered yet. Add your first asset to get started." with Add Asset button.

### 6. Add Asset (Modal or Page)

A form for registering a new asset.

**Fields:**
- Name (text input, required)
- Category (dropdown from asset_categories where is_active = true, required)
- Description (textarea, optional)
- Serial Number (text input, optional)
- Manufacturer (text input, optional)
- Model (text input, optional)
- Purchase Date (date picker, required, defaults to today)
- Purchase Price (number input, required, 2 decimal places)
- Warranty Expiry (date picker, optional)
- Licence Expiry (date picker, optional — show only when category is Software)
- Licence Seats (number input, optional — show only when category is Software)
- Location (text input, optional — e.g., "Sydney Office", "Server Room A")
- Notes (textarea, optional)
- Image (file upload zone, optional — accepts image/*)

**Asset tag display:**
- Show the auto-generated tag at the top of the form: "This asset will be tagged AST-XXXX"
- Read-only — user cannot change the tag

**On submit:**
1. Generate next asset tag
2. Calculate initial current_value (= purchase_price, since age = 0)
3. Create asset record in Commander Tables with status = `active`
4. If image provided: upload to storage or save URL
5. Close form, refresh asset list

### 7. Asset Detail (/assets/:id)

Full view of a single asset.

**Layout — two columns:**

**Left column (60%):**
- Asset tag (large, monospace)
- Name (heading)
- Category badge
- Status badge
- All fields displayed in a details grid (label: value pairs)
- Edit button → inline edit mode for all fields
- Status actions: "Send to Repair" (→ in-repair), "Retire" (→ retired), "Dispose" (→ disposed), "Reactivate" (→ active)

**Right column (40%):**
- Asset image (if uploaded) with placeholder if none
- Quick info card: purchase price, current value, depreciation amount
- Warranty/licence status indicator (green = valid, yellow = expiring, red = expired)

**Below columns:**
- **Assignment History** tab (built in Phase 2 — show empty state "No assignment history")
- **Maintenance Log** tab (built in Phase 3 — show empty state "No maintenance records")

**Actions:**
- Edit → inline edit all fields
- Delete → confirm dialog (only if status is active and not assigned)
- Back to list

### 8. Category Management (/settings)

List of all asset categories with management actions.

**Table view:**
- Category name with icon and colour dot
- Depreciation years (if set, otherwise "No depreciation")
- Asset count (number of assets in this category)
- Active/inactive toggle

**Actions:**
- "Add Category" → modal: name, icon (picker), colour (picker), depreciation_years (number input, optional)
- Edit category → same modal in edit mode
- Toggle active/inactive (inactive categories hidden from asset form dropdown)
- Cannot delete categories that have assets — show warning

**Depreciation display:**
- If depreciation_years set: show "X-year straight-line" text
- If null: show "No depreciation" with info tooltip: "Assets in this category hold their purchase value"

### 9. Design Tokens

Use a clean, functional design:
- Font: `Geist` (load from Google Fonts)
- Primary: `#475569` (slate) — primary buttons, headings, navigation
- Active/Assigned: `#3B82F6` (blue) — assigned status, active links, primary actions
- Expiring Soon: `#D97706` (yellow) — warranty/licence expiry within 30 days, in-repair status
- Expired/Retired: `#DC2626` (red) — expired items, disposed status, delete actions
- Background: `#FFFFFF` (white) — page background
- Surface: `#F9FAFB` (off-white) — card backgrounds, table rows
- Text: `#111827` (near-black)
- Text Muted: `#6B7280` (grey)
- Green: `#059669` — active status, valid warranty
- Border: `#E5E7EB`
- Cards: white, `border-radius: 12px`, subtle shadow
- Asset tags: monospace font, `bg-slate-100` badge
- Spacing: 8px base grid

---

## Acceptance Criteria

- [ ] App loads with Clerk auth (sign-in required)
- [ ] All 4 tables created in Commander Tables (asset_categories, assets, asset_assignments, asset_maintenance)
- [ ] Default categories seeded on first load (6 categories with icons, colours, depreciation years)
- [ ] Asset list shows all assets with correct columns
- [ ] Search by name, asset tag, serial number, manufacturer, model works
- [ ] Filters work: category, status, assignee, location
- [ ] Column sorting works (click headers)
- [ ] Summary stats show at top of asset list (total assets, total value, expiring soon, in repair)
- [ ] Add asset form creates an asset with all fields
- [ ] Asset tag auto-generated in AST-0001 format (incrementing, never reused)
- [ ] Asset tag shown in form before submit
- [ ] Purchase price stored correctly (2 decimal places)
- [ ] Current value calculated on create (equals purchase price initially)
- [ ] Asset detail page shows all fields
- [ ] Edit asset works (inline edit on detail page)
- [ ] Delete asset works (active/unassigned only) with confirmation dialog
- [ ] Status actions work: Send to Repair, Retire, Dispose, Reactivate
- [ ] Category management: list, add, edit, toggle active/inactive
- [ ] Category shows asset count
- [ ] Cannot delete category with existing assets
- [ ] Warranty/licence expiry dates highlighted (yellow within 30 days, red if expired)
- [ ] Empty states for all views
- [ ] Responsive: table scrolls horizontally on mobile
