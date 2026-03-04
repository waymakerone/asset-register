---
sync:
  type: doc
  layer: Asset Register
build:
  status: todo
  phase: 3
  priority: P0
  depends_on: ["phase-2-assign-and-track"]
  started_at: null
  completed_at: null
---

# Phase 3: Alerts & Reports

**Goal:** Warranty and licence expiry alert system with urgency grouping, depreciation calculation with current value tracking, asset value and status reports with charts, CSV export, maintenance log CRUD on asset detail, and overdue maintenance alerts.

**PRD Reference:** `docs/01-planning/product-requirements/asset-register-prd.md` — Phase 3

---

## What to Build

### 1. Expiry Alert System

Track warranty and licence expiry dates and surface alerts at 30, 14, and 7 days before expiry.

**Alert calculation:**

```typescript
interface ExpiryAlert {
  assetId: string;
  assetName: string;
  assetTag: string;
  type: 'warranty' | 'licence';
  expiryDate: string;       // ISO date
  daysUntilExpiry: number;   // negative = already expired
  urgency: 'expired' | 'critical' | 'warning' | 'upcoming';
  assignedTo: string | null; // User name if assigned
}

function getExpiryAlerts(assets: Asset[]): ExpiryAlert[] {
  // For each asset with warranty_expiry or licence_expiry:
  // - Calculate days until expiry
  // - Categorise urgency:
  //   expired: daysUntilExpiry < 0
  //   critical: 0 <= daysUntilExpiry <= 7
  //   warning: 8 <= daysUntilExpiry <= 14
  //   upcoming: 15 <= daysUntilExpiry <= 30
  // - Sort by daysUntilExpiry ascending (most urgent first)
}
```

**File:** `src/lib/alerts.ts`

### 2. Alerts Page (/alerts)

A dedicated page showing all expiring and expired items.

**Layout — grouped by urgency:**

**Expired (red section):**
- Header: "Expired" with count badge (red)
- List of assets with expired warranty or licence
- Each row: asset tag, name, type (warranty/licence), expired date, days overdue, assigned to
- Action: "View Asset" → asset detail

**Critical — Expires within 7 days (red/orange section):**
- Header: "Expires This Week" with count badge
- Same row format as expired

**Warning — Expires within 14 days (yellow section):**
- Header: "Expires in 2 Weeks" with count badge
- Same row format

**Upcoming — Expires within 30 days (blue section):**
- Header: "Expires This Month" with count badge
- Same row format

**Empty state:** "No upcoming expiry alerts. All warranties and licences are current." with a green checkmark.

**Sidebar navigation:**
- Add "Alerts" link with count badge (total alerts across all urgency levels)
- Badge colour: red if any expired items, yellow if only warnings, blue if only upcoming

### 3. Alert Indicators Throughout the App

Surface expiry alerts in key places beyond the alerts page.

**Asset list:**
- Warranty Expiry column: yellow background if within 30 days, red background if expired
- Licence Expiry column: same colour coding
- Small warning icon next to expiry dates that are within alert range

**Asset detail:**
- Warranty/licence status card in the right column:
  - Green checkmark + "Valid until [date]" if > 30 days away
  - Yellow warning + "Expires in X days" if within 30 days
  - Red alert + "Expired X days ago" if past expiry

**Summary bar on asset list:**
- "Expiring Soon" stat links to the alerts page

### 4. Depreciation Calculation

Implement straight-line depreciation based on category settings.

**File:** `src/lib/depreciation.ts`

```typescript
interface DepreciationResult {
  purchasePrice: number;
  currentValue: number;
  totalDepreciation: number;
  annualDepreciation: number;
  monthlyDepreciation: number;
  percentDepreciated: number;
  yearsElapsed: number;
  yearsRemaining: number;
  fullyDepreciated: boolean;
}

function calculateDepreciation(
  purchasePrice: number,
  purchaseDate: string,
  depreciationYears: number | null,
  asOfDate?: string  // defaults to today
): DepreciationResult {
  // If depreciationYears is null: no depreciation (current_value = purchase_price)
  // Formula: current_value = max(0, purchase_price - (purchase_price / depreciationYears * yearsElapsed))
  // yearsElapsed = daysBetween(purchaseDate, asOfDate) / 365.25
}
```

**Current value updates:**
- Recalculate `current_value` on asset detail page load
- Update the stored `current_value` on the record if it has changed (for query performance)
- Batch recalculation option on the reports page: "Recalculate All Values" button

**Depreciation display on asset detail:**
- Mini chart: bar showing purchase price vs current value
- Text: "Purchased at $X → Now worth $Y (Z% depreciated)"
- If fully depreciated: "Fully depreciated — $0 book value"
- If no depreciation (null): "No depreciation — holds purchase value"
- Remaining useful life: "X years, Y months remaining" (if not fully depreciated)

### 5. Asset Value Reports (/reports)

Reports page with charts and data tables.

**Report 1: Asset Value by Category (bar chart)**
- Horizontal bar chart using `recharts`
- Each bar = one category, coloured by category colour
- Bar length = total current value of assets in that category
- Label: category name + formatted value
- Sort: highest value first

**Report 2: Assets by Status (pie/donut chart)**
- Donut chart showing asset count by status
- Slices: active (green), assigned (blue), in-repair (yellow), retired (grey), disposed (red)
- Center text: total asset count
- Legend below chart

**Report 3: Assets by Location (table)**
- Table: location, asset count, total value
- Sort by asset count descending
- "No location" group for assets without a location set
- Click location → filtered asset list

**Report 4: Expiring Items (table)**
- All assets with warranty or licence expiry within the next 90 days
- Columns: asset tag, name, type (warranty/licence), expiry date, days remaining, status, assigned to
- Colour-coded by urgency (red/yellow/blue)
- Sort by expiry date ascending

**Report 5: Depreciation Summary (table)**
- One row per category with depreciation_years set
- Columns: category, asset count, total purchase value, total current value, total depreciation, average age
- Footer row: totals across all categories

### 6. CSV Export

Export asset data as CSV files.

**Export options:**
- "Export All Assets" — all assets matching current filters
- "Export by Category" — assets in a specific category
- "Export Expiring Items" — assets with expiry dates within 90 days
- "Export Assignments" — current assignment list

**CSV format for assets:**
```
Asset Tag,Name,Category,Status,Serial Number,Manufacturer,Model,Purchase Date,Purchase Price,Current Value,Warranty Expiry,Licence Expiry,Location,Assigned To
AST-0001,MacBook Pro 16",Hardware,Assigned,C02ZL1ABMD6T,Apple,MacBook Pro,2025-03-15,3499.00,2332.67,2028-03-15,,Sydney Office,Jane Smith
```

**Implementation:**
- Generate CSV in the browser (no server-side needed)
- Use `Blob` + `URL.createObjectURL` + `<a download>`
- Show a toast: "Exported X assets to CSV"

### 7. Maintenance Log

CRUD for maintenance records on the asset detail page.

**Location:** Asset Detail → "Maintenance Log" tab (replace the Phase 1 empty state).

**Maintenance list (table within the tab):**
- Date (performed_at)
- Description
- Performed By
- Cost (formatted currency)
- Next Maintenance (date — highlighted if overdue)
- Actions: edit, delete

**Add Maintenance (modal):**
- Description (text input, required — e.g., "Battery replacement", "Annual service", "Screen repair")
- Performed By (text input — e.g., "Apple Store Sydney", "Internal IT")
- Date Performed (date picker, required, defaults to today)
- Cost (number input, 2 decimal places, default 0)
- Next Maintenance Date (date picker, optional)
- Notes (textarea, optional)

**On submit:**
1. Create `asset_maintenance` record
2. Refresh maintenance list
3. Show toast: "Maintenance record added"

**Edit and Delete:**
- Edit: same modal in edit mode
- Delete: confirm dialog → "Delete this maintenance record?"

**Maintenance summary on asset detail:**
- Total maintenance cost (sum of all maintenance costs for this asset)
- Last maintenance date
- Next scheduled maintenance (earliest next_maintenance_date)
- If next maintenance is overdue: yellow warning "Maintenance overdue by X days"

### 8. Overdue Maintenance Alerts

Track assets with overdue scheduled maintenance.

**Logic:**
- Query all `asset_maintenance` records where `next_maintenance_date < today`
- Group by asset
- Show on Alerts page in a separate "Overdue Maintenance" section (below expiry alerts)

**Alerts page addition:**
- New section: "Overdue Maintenance" with count badge (orange)
- Each row: asset tag, name, maintenance description, scheduled date, days overdue
- Action: "View Asset" → asset detail → maintenance tab

**Asset list addition:**
- If an asset has overdue maintenance: show a wrench icon with orange dot in the asset list

### 9. Report Calculations Utility

Build a calculations module for report aggregations.

**File:** `src/lib/calculations.ts`

```typescript
interface AssetSummary {
  totalAssets: number;
  totalPurchaseValue: number;
  totalCurrentValue: number;
  totalDepreciation: number;
  byCategory: {
    categoryId: string;
    categoryName: string;
    categoryColour: string;
    count: number;
    purchaseValue: number;
    currentValue: number;
  }[];
  byStatus: {
    status: string;
    count: number;
    value: number;
  }[];
  byLocation: {
    location: string;
    count: number;
    value: number;
  }[];
  expiringWithin30Days: number;
  overdueMaintenanceCount: number;
}

function calculateAssetSummary(
  assets: Asset[],
  categories: AssetCategory[],
  maintenance: AssetMaintenance[]
): AssetSummary;
```

---

## Acceptance Criteria

- [ ] Expiry alerts calculated for warranty and licence dates
- [ ] Alerts grouped by urgency: expired, critical (7d), warning (14d), upcoming (30d)
- [ ] Alerts page shows all expiring items with correct urgency grouping
- [ ] Alert count badge in sidebar navigation with correct colour
- [ ] Asset list columns highlight expiry dates (yellow within 30d, red if expired)
- [ ] Asset detail shows warranty/licence status card (green/yellow/red)
- [ ] Depreciation calculated correctly using straight-line formula
- [ ] Current value recalculated on asset detail page load
- [ ] Depreciation display shows purchase price vs current value
- [ ] "Fully depreciated" shown when current value reaches 0
- [ ] "No depreciation" shown for categories without depreciation_years
- [ ] Asset Value by Category bar chart renders with correct colours and values
- [ ] Assets by Status donut chart renders with correct counts
- [ ] Assets by Location table shows counts and values
- [ ] Expiring Items report shows items within 90 days
- [ ] Depreciation Summary table shows totals by category
- [ ] CSV export works for all assets, by category, expiring items, and assignments
- [ ] CSV format is correct and opens in Excel/Google Sheets
- [ ] Maintenance log CRUD works on asset detail page
- [ ] Add maintenance modal creates record with all fields
- [ ] Edit and delete maintenance records work
- [ ] Maintenance summary shows total cost, last date, next scheduled
- [ ] Overdue maintenance highlighted with warning
- [ ] Overdue maintenance section on alerts page
- [ ] Wrench icon with orange dot on asset list for overdue maintenance
- [ ] "Recalculate All Values" button on reports page
- [ ] Empty states for alerts (all clear) and maintenance (no records)
