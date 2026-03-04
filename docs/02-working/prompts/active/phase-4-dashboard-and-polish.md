---
sync:
  type: doc
  layer: Asset Register
build:
  status: todo
  phase: 4
  priority: P0
  depends_on: ["phase-3-alerts-and-reports"]
  started_at: null
  completed_at: null
---

# Phase 4: Dashboard & Polish

**Goal:** Dashboard pulling together total asset value, status breakdown, expiring items, and recent activity. QR code generation for asset tags. Bulk CSV import for initial data migration. Audit trail for all asset changes. Mobile-responsive layouts. Final polish and deploy.

**PRD Reference:** `docs/01-planning/product-requirements/asset-register-prd.md` — Phase 4

---

## What to Build

### 1. Dashboard (/dashboard)

A summary view pulling together all asset data at a glance.

**Layout — grid of cards:**

**Row 1: Key Metrics (4 cards)**
- Total Asset Value (formatted currency — sum of all current_value where status is not disposed)
- Total Assets (count — exclude disposed)
- Assigned (count and percentage — "42 of 67 assigned")
- Expiring Soon (count — warranty or licence expiry within 30 days, link to alerts page)

**Row 2: Charts (2 cards, equal width)**
- Assets by Status (donut chart — active/assigned/in-repair/retired, use status colours)
- Asset Value by Category (horizontal bar chart — coloured by category, sorted by value)

**Row 3: Alerts & Activity (2 cards)**
- Expiring Items: list of top 5 nearest-expiry items with urgency badges (link to full alerts page)
- Recent Activity: last 10 actions (asset created, assigned, returned, maintenance logged, retired) — chronological feed

**Row 4: Quick Actions**
- "Add Asset" button
- "Assign Asset" button
- "Export Register" button (CSV export of all assets)

**Data loading:**
- Fetch all data in parallel on dashboard mount
- Show loading skeletons while data loads
- Cache calculations to avoid recalculating on every tab switch

### 2. QR Code Generation

Generate a QR code for each asset tag that can be printed and attached to the physical asset.

**QR code content:**
- Encode the asset detail URL: `https://{app-domain}/assets/{asset-id}`
- When scanned, opens the asset detail page directly

**Implementation:**
- Use `qrcode.react` library (lightweight, SVG-based)
- Generate QR code on asset detail page

**Asset detail integration:**
- "QR Code" button in the actions area
- Click → opens a modal with:
  - Large QR code (300x300px)
  - Asset tag text below: "AST-0001"
  - Asset name below tag
  - "Print" button → opens browser print dialog with a print-optimised layout
  - "Download" button → downloads QR code as PNG

**Print layout (via `@media print` CSS):**
- QR code centered
- Asset tag in large monospace text
- Asset name below
- Organisation name at bottom
- Sized for standard label paper (2" x 2" or A7)

**Bulk QR code printing:**
- On asset list: select multiple assets → "Print QR Codes" action
- Generates a print-optimised page with all selected QR codes in a grid
- Each cell: QR code + asset tag + name
- Grid: 3 columns, auto-rows
- Page breaks between full pages

### 3. Bulk CSV Import

Allow importing a CSV of assets for initial data migration from spreadsheets or other tools.

**Import flow:**

**Step 1: Upload CSV**
- Drag-and-drop zone on the Settings page: "Import Assets from CSV"
- Accept: `.csv` files only
- Max file size: 5MB
- Parse CSV in the browser using a library like `papaparse`

**Step 2: Column Mapping**
- Show the CSV headers detected
- Map each CSV column to an asset field:
  - Name (required)
  - Category (required — match to existing category names, or create new)
  - Serial Number
  - Manufacturer
  - Model
  - Purchase Date (detect date format)
  - Purchase Price (detect number format)
  - Warranty Expiry
  - Licence Expiry
  - Licence Seats
  - Location
  - Status
  - Notes
- Show a preview table: first 5 rows with mapped columns
- "Unmapped" columns shown in grey (will be ignored)

**Step 3: Preview & Validate**
- Show all rows with validation results:
  - Green checkmark: row is valid
  - Yellow warning: row has issues (e.g., category doesn't exist — will create new)
  - Red error: row is invalid (e.g., missing required field, invalid date format)
- Summary: "X rows valid, Y warnings, Z errors"
- Error details: click a row to see specific validation messages
- "Fix" option: edit inline before import

**Step 4: Import**
- "Import X Assets" button (only valid + warning rows)
- Progress bar: "Importing... X of Y"
- Asset tags auto-generated for each imported asset (AST-XXXX continuing from highest existing)
- On complete: summary — "Imported X assets, Y categories created, Z rows skipped"
- Link to asset list to see imported assets

**Error handling:**
- If import fails mid-way: show which rows succeeded and which failed
- "Retry Failed" button to attempt failed rows again
- No duplicate asset tags (auto-generated are always unique)

### 4. Audit Trail

Log all changes to assets for accountability and compliance.

**Audit events to log:**

| Event | Fields Logged |
|-------|--------------|
| Asset Created | created_by, all initial field values |
| Asset Updated | updated_by, changed fields (old → new values) |
| Asset Assigned | assigned_to, assigned_by, condition |
| Asset Returned | returned_by, condition_on_return |
| Status Changed | old_status → new_status, changed_by |
| Asset Retired | retired_by, reason (if provided) |
| Asset Disposed | disposed_by, reason (if provided) |
| Maintenance Logged | maintenance_id, description, cost |

**Storage approach — JSONB array on the asset record:**

Add an `audit_log` field (jsonb, default `[]`) to the `assets` table.

```typescript
interface AuditEntry {
  id: string;          // UUID
  action: string;      // 'created' | 'updated' | 'assigned' | 'returned' | 'status_changed' | 'retired' | 'disposed' | 'maintenance_logged'
  timestamp: string;   // ISO datetime
  user_id: string;     // Clerk user ID
  user_name: string;   // Cached user name (in case user is later deleted)
  changes?: Record<string, { from: any; to: any }>;  // For updates
  notes?: string;      // Optional context
}
```

**Audit trail display on asset detail:**
- New tab: "Audit Trail" (alongside Assignment History and Maintenance Log)
- Chronological list (newest first)
- Each entry: icon + action text + user name + timestamp
- Expand to see detailed changes (for updates: field-by-field diff)

**Examples:**
```
🟢 Asset Created — IT Admin — 15 Mar 2026, 9:00 AM
   Registered as AST-0001

🔵 Assigned to Jane Smith — IT Admin — 15 Mar 2026, 9:15 AM
   Condition: "New — sealed box"

✏️ Updated — IT Admin — 20 Mar 2026, 2:30 PM
   Location: "Sydney Office" → "Melbourne Office"
   Notes: "" → "Relocated for client project"

🟡 Returned by Jane Smith — IT Admin — 1 Jun 2026, 10:00 AM
   Condition: "Good — minor wear"

🔴 Retired — IT Admin — 1 Dec 2026, 3:00 PM
   "End of useful life — 3-year depreciation complete"
```

### 5. Mobile-Responsive Layouts

Ensure all views work well on mobile devices (< 768px).

**Asset list:**
- Card view on mobile (instead of table)
- Each card: asset tag + name (prominent), category badge + status badge (secondary), current value, assigned to
- Tap card → navigate to asset detail
- Floating action button: "+" to add asset

**Asset detail:**
- Single column layout (image above details)
- Tabs scroll horizontally if needed
- Action buttons: full-width stacked

**Dashboard:**
- Single column layout
- Charts full-width
- Key metrics: 2x2 grid

**Assignments page:**
- User groups as collapsible accordions
- Assets as cards within each accordion

**Alerts page:**
- Urgency sections as cards with count badges
- Alert items as compact rows within each card

**Add asset modal:**
- Full-screen on mobile
- Form fields: single column
- Image upload: full-width tap zone

### 6. QR Code Scanning (Mobile)

On mobile, allow scanning a QR code to navigate directly to an asset.

**Implementation:**
- "Scan QR" button in the mobile header/nav
- Opens device camera using `navigator.mediaDevices.getUserMedia`
- Use a lightweight QR scanning library (e.g., `html5-qrcode`)
- On scan: extract the asset URL → navigate to asset detail page
- Fallback: manual asset tag entry field

### 7. Final Polish

- [ ] Loading skeletons for all data-fetching views (asset list, detail, dashboard, reports)
- [ ] Error boundaries with friendly error messages ("Something went wrong. Try refreshing.")
- [ ] Toast notifications for all actions (created, updated, assigned, returned, deleted, exported, imported)
- [ ] Keyboard shortcuts: Cmd+N (new asset), Cmd+F (search/filter), Cmd+E (export)
- [ ] URL-based filters (asset list filters in query params for shareable/bookmarkable links)
- [ ] Empty states with helpful messages and action buttons for all views
- [ ] Confirm dialogs for all destructive actions (delete, dispose, retire)
- [ ] Form validation with inline error messages
- [ ] Number formatting: currency with locale-appropriate separators
- [ ] Date formatting: consistent format throughout (user's locale)
- [ ] waymaker.config.ts manifest for Host Schema
- [ ] Deploy-ready configuration
- [ ] Verify all CRUD operations work end-to-end
- [ ] Test assignment workflow: assign → return → reassign
- [ ] Test status transitions: all valid paths
- [ ] Test depreciation: new asset, aged asset, fully depreciated asset

---

## Acceptance Criteria

- [ ] Dashboard loads with 4 metric cards, 2 charts, alerts list, recent activity feed
- [ ] Total Asset Value card shows sum of current_value (excluding disposed)
- [ ] Donut chart shows correct asset counts by status
- [ ] Bar chart shows correct values by category with category colours
- [ ] Expiring items list shows top 5 nearest-expiry items
- [ ] Recent activity feed shows last 10 actions chronologically
- [ ] Quick action buttons work: Add Asset, Assign Asset, Export Register
- [ ] QR code generates on asset detail page with correct URL encoded
- [ ] QR code modal shows large QR + asset tag + name
- [ ] Print QR code opens browser print dialog with label-sized layout
- [ ] Download QR code saves PNG file
- [ ] Bulk QR code print: select multiple → grid layout → print
- [ ] CSV import: upload file → detect columns → map to fields
- [ ] Column mapping shows preview of first 5 rows
- [ ] Validation: green/yellow/red indicators per row
- [ ] Import creates assets with auto-generated tags
- [ ] Import summary shows success/warning/error counts
- [ ] New categories created for unrecognised category names
- [ ] Audit trail logs: create, update, assign, return, status change, retire, dispose, maintenance
- [ ] Audit trail tab on asset detail shows chronological entries
- [ ] Audit entries show user name and timestamp
- [ ] Update entries show field-by-field changes (old → new)
- [ ] Mobile: card view for asset list (< 768px)
- [ ] Mobile: single column asset detail
- [ ] Mobile: 2x2 metric grid on dashboard
- [ ] Mobile: floating action button for add asset
- [ ] Mobile: QR scan button opens camera
- [ ] Loading skeletons on all data views
- [ ] Toast notifications on all actions
- [ ] Keyboard shortcuts work (Cmd+N, Cmd+F, Cmd+E)
- [ ] URL-based filters on asset list
- [ ] Deploy succeeds to Waymaker Host
