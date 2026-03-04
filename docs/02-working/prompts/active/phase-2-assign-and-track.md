---
sync:
  type: doc
  layer: Asset Register
build:
  status: todo
  phase: 2
  priority: P0
  depends_on: ["phase-1-register-and-list"]
  started_at: null
  completed_at: null
---

# Phase 2: Assign & Track

**Goal:** Assign assets to team members with condition notes, return assets with condition tracking, view assignment history on each asset, see all of a user's assigned assets, and implement the full check-in/check-out workflow.

**PRD Reference:** `docs/01-planning/product-requirements/asset-register-prd.md` — Phase 2

---

## What to Build

### 1. Assign Asset Modal

A modal to check out an asset to a team member.

**Trigger:** "Assign" button on asset detail page and asset list row action. Only available when asset status is `active` (not already assigned, not in repair, not retired/disposed).

**Fields:**
- Assigned To (user dropdown — list of Clerk users in the organisation)
- Assigned Date (date picker, defaults to today)
- Condition on Assign (text input, required — e.g., "New — sealed box", "Good — minor scuff on lid", "Fair — battery replaced last month")
- Notes (textarea, optional — e.g., "Temporary assignment for client project")

**On submit:**
1. Create `asset_assignment` record with assigned_at, condition_on_assign, user_id, assigned_by (current user)
2. Update asset status to `assigned`
3. Close modal, refresh asset detail / asset list
4. Show toast: "[Asset Name] assigned to [User Name]"

**Validation:**
- Cannot assign an asset that is already assigned (must return first)
- Cannot assign a retired or disposed asset
- Condition on assign is required (forces the user to inspect before handover)

### 2. Return Asset Flow

A modal to check in an asset that's currently assigned.

**Trigger:** "Return" button on asset detail page and asset list row action. Only available when asset status is `assigned`.

**Fields:**
- Return Date (date picker, defaults to today)
- Condition on Return (text input, required — e.g., "Good — no damage", "Fair — cracked screen", "Needs repair — keyboard not working")
- Notes (textarea, optional)

**On submit:**
1. Update the current `asset_assignment` record: set `returned_at` and `condition_on_return`
2. If condition indicates damage → prompt: "Mark as in-repair?" (optional — user can choose)
3. Update asset status to `active` (or `in-repair` if user chose that option)
4. Close modal, refresh asset detail / asset list
5. Show toast: "[Asset Name] returned by [User Name]"

**Identifying the current assignment:**
- Query `asset_assignments` where `asset_id` matches AND `returned_at IS NULL`
- There should be exactly one active assignment per asset

### 3. Assignment History Timeline

Display all past and current assignments on the asset detail page.

**Location:** Asset Detail → "Assignment History" tab (replace the Phase 1 empty state).

**Timeline format (newest first):**
```
● Currently assigned to Jane Smith
  Since: 15 Mar 2026
  Condition: "Good — no damage"
  Assigned by: IT Admin

○ John Doe — 3 months
  1 Dec 2025 → 14 Mar 2026
  Condition out: "New — sealed box"
  Condition in: "Good — minor wear on trackpad"
  Assigned by: IT Admin

○ First registered
  1 Dec 2025
  Created by: IT Admin
```

**Timeline entry components:**
- Active assignment: filled circle (●), blue highlight, no end date
- Completed assignment: empty circle (○), grey, date range + duration
- Condition comparison: show "out" and "in" conditions side by side for completed assignments
- Duration calculated: "X days", "X months", "X years"

### 4. My Assets View

A page showing the current user's assigned assets.

**Route:** `/my-assets` or a filtered view on `/assignments`

**Content:**
- List of assets currently assigned to the logged-in user
- Card layout: asset image (or placeholder), name, asset tag, category badge, assigned date, condition on assign
- "Return" button on each card (opens return modal)
- Empty state: "You don't have any assets assigned to you."

**Navigation:**
- Add "My Assets" link in the sidebar with a count badge (number of assigned assets)

### 5. Assignments Page (/assignments)

A central view of all current assignments across the organisation.

**Layout — grouped by user:**

```
Jane Smith (3 assets)
├── MacBook Pro 16" (AST-0001) — Hardware — Assigned 15 Mar 2026
├── Dell Monitor 27" (AST-0003) — Hardware — Assigned 15 Mar 2026
└── Adobe Creative Cloud (AST-0012) — Software — Assigned 1 Jan 2026

John Doe (1 asset)
└── ThinkPad X1 Carbon (AST-0002) — Hardware — Assigned 1 Dec 2025

Unassigned (5 assets)
├── Standing Desk (AST-0004) — Furniture — Active
└── ...
```

**Each user group shows:**
- User name + avatar (from Clerk)
- Asset count
- Expandable list of their assigned assets with: name, tag, category, assigned date

**Actions per asset:**
- "Return" → opens return modal
- "View" → navigates to asset detail

**Filters:**
- User dropdown (show specific user's assets)
- Category dropdown
- Search by asset name or tag

**Summary stats:**
- Total assets assigned (count)
- Users with assets (count)
- Unassigned assets (count)

### 6. Quick Assign from Asset List

Add an "Assign" action button directly on the asset list table rows.

**Implementation:**
- Add an actions column (or "..." menu) to the asset list table
- Actions based on status:
  - `active`: "Assign" → opens assign modal
  - `assigned`: "Return" → opens return modal, "View Assignment" → asset detail
  - `in-repair`: "Mark Repaired" → sets status to active
  - `retired`/`disposed`: no assignment actions

**Inline status display:**
- When status is `assigned`: show the assignee name as a link in the "Assigned To" column
- Click assignee name → navigate to that user's assigned assets (filtered assignments page)

### 7. User Lookup Integration

Fetch and display Clerk user names for assignment records.

**Implementation:**
- Create a `src/lib/users.ts` helper that fetches user details from Clerk
- Cache user lookups to avoid repeated API calls
- Display user name + avatar everywhere an assignment references a user_id
- If user not found (deleted account): display "Unknown User" with a muted style

```typescript
interface UserInfo {
  id: string;
  fullName: string;
  imageUrl: string | null;
  email: string;
}

async function getUser(userId: string): Promise<UserInfo | null>;
async function getOrgUsers(): Promise<UserInfo[]>;  // For dropdown
```

### 8. Status Transition Rules

Enforce valid status transitions throughout the app.

**Valid transitions:**
```
active → assigned     (via assign modal)
active → in-repair    (via "Send to Repair" action)
active → retired      (via "Retire" action)
active → disposed     (via "Dispose" action)
assigned → active     (via return modal)
assigned → in-repair  (via return with damage + confirmation)
in-repair → active    (via "Mark Repaired" action)
retired → active      (via "Reactivate" action)
```

**Invalid transitions (enforce in UI):**
- Cannot assign an already-assigned asset
- Cannot retire or dispose an assigned asset (must return first)
- Cannot directly go from in-repair to assigned (must go active first)
- Disposed is a terminal state — cannot reactivate (only retired can reactivate)

**UI enforcement:**
- Only show valid action buttons based on current status
- Grey out or hide invalid actions
- If user attempts invalid transition via API: show error toast

---

## Acceptance Criteria

- [ ] Assign modal opens from asset detail and asset list actions
- [ ] Assign creates assignment record with user, date, condition, and assigned_by
- [ ] Asset status changes to "assigned" on assign
- [ ] Cannot assign an already-assigned, retired, or disposed asset
- [ ] Condition on assign is required
- [ ] Return modal opens from asset detail and asset list actions
- [ ] Return updates assignment record with returned_at and condition_on_return
- [ ] Asset status changes to "active" (or "in-repair" if selected) on return
- [ ] Condition on return is required
- [ ] Assignment history timeline shows on asset detail page
- [ ] Active assignment highlighted with filled circle and blue
- [ ] Completed assignments show date range, duration, and both conditions
- [ ] "My Assets" page shows current user's assigned assets
- [ ] "My Assets" sidebar link shows count badge
- [ ] Assignments page groups assets by user
- [ ] Unassigned assets shown in separate group
- [ ] Quick assign/return actions available in asset list
- [ ] Assignee name shown as link in asset list table
- [ ] User names and avatars displayed correctly from Clerk
- [ ] Deleted users shown as "Unknown User"
- [ ] Status transition rules enforced in UI (only valid actions shown)
- [ ] Toast notifications on assign and return actions
- [ ] Empty states for My Assets and Assignments page
