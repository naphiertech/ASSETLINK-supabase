# Feature Inventory & User Workflows — AssetLink

This document details the functional features, user roles, business rules, and step-by-step application flows implemented in AssetLink.

---

## 1. User Roles Overview

AssetLink operates on four distinct user roles stored in the `profiles.role` column:

1. **Teacher (`teacher`)**: Scans QR codes, submits damage reports, monitors request statuses, and signs off on completed repairs.
2. **Principal (`principal`)**: Reviews damage reports, triages priority levels, assigns tasks to maintenance staff, approves new user accounts, and monitors overall school asset analytics.
3. **Maintenance (`maintenance`)**: Receives work orders, updates repair statuses, inputs material costs/notes, uploads completion photos, and tracks upcoming maintenance schedules.
4. **Admin (`admin`)**: Possesses full administrative rights across school assets, system analytics, user approvals, and configuration.

---

## 2. Core Features Breakdown

### 2.1 User Onboarding & Account Verification
- **Purpose**: Prevent unauthorized access to school asset data.
- **Workflow**:
  1. User registers via `/register` (choosing full name, email, school, specialization, employee ID).
  2. User selects their role at `/role-selection`.
  3. Default status is `pending`.
  4. User is redirected to a pending approval screen blocking access to app routes (`currentUser.status === 'pending'`).
  5. Principal logs into `/user-approvals` and approves or rejects the account.
  6. Upon approval (`status === 'approved'`), user gains role-appropriate dashboard access.

---

### 2.2 QR Code Asset Lookup & Public Scanning
- **Entry Points**: URL query `/report-damage?code=ASSET-XXX` or `/asset-view?code=ASSET-XXX`.
- **Workflow**:
  - Scanning an asset's QR sticker parses the `asset_code`.
  - App queries Supabase `assets` table for matching `asset_code`.
  - Displays asset metadata (Name, Location, Condition, Category, Serial/Code).
  - Prompts logged-in Teacher to file a damage report.

---

### 2.3 Damage Reporting & Triage Workflow

```
[Teacher Report] ➔ Status: 'pending'
       │
       ▼
[Principal Triage] ➔ Assigns Priority, SLA & Technician ➔ Status: 'approved' / Task Created
       │
       ▼
[Technician Repair] ➔ Uploads Photo & Cost ➔ Status: 'completed'
       │
       ▼
[Teacher Verification]
       ├── Satisfied ➔ Status: 'verified' (Closed)
       └── Rework Needed ➔ Status: 'in_progress' (Re-opened)
```

1. **Report Submission (`ReportDamage.jsx`)**:
   - Teacher selects or scans asset, uploads photo URL/file, specifies damage description.
   - Record created in `repair_requests` with `status: 'pending'`.
   - Automatic email notification dispatched to the school Principal.
2. **Principal Review (`RepairRequestsPrincipal.jsx`)**:
   - Principal evaluates pending requests.
   - Sets priority level (`low`, `medium`, `high`, `urgent`) and SLA deadline date (`slaUtils.js`).
   - Assigns a technician (`assigned_to_email`, `assigned_to_name`).
   - Approval generates a linked `maintenance_tasks` entry and sets `repair_requests.status` to `approved`.
3. **Repair Execution (`Tasks.jsx` / `Dashboard.jsx`)**:
   - Maintenance staff moves task to `in_progress` and then `completed`.
   - Staff attaches completion notes, actual cost (`cost`), materials used, and completion photo URL.
   - Updates `repair_requests.status` to `completed`.
4. **Teacher Verification & Rework Protocol**:
   - Teacher views completed repair in `/repair-requests`.
   - If confirmed: Teacher clicks "Verify Fix", setting `teacher_confirmation: true` and `status: 'verified'`.
   - If unsatisfied: Teacher clicks "Request Rework", inputs feedback notes, reverting status to `in_progress`. Notification dispatched to technician (`reworkRequested`).

---

### 2.4 Asset Management Inventory (`Assets.jsx`)
- **Purpose**: System-of-record for all school equipment, furniture, and facilities.
- **Capabilities**:
  - Filter assets by category (IT, Furniture, Building, Electrical, Plumbing).
  - Search assets by name, code, or location.
  - View asset service history timeline (`AssetHistory.jsx`).
  - Print/Generate QR codes for asset tags.

---

### 2.5 Analytics & Reporting (`Analytics.jsx`)
- **Metrics Tracked**:
  - Total Assets & Active Repairs count.
  - SLA Compliance rate (% of repairs completed before SLA deadline).
  - Total Maintenance Cost incurred per school/department.
  - Repair distribution by category & priority (visualized via Recharts).

---

### 2.6 Maintenance Calendar (`MaintenanceCalendar.jsx`)
- **Purpose**: Interactive calendar view for scheduling routine preventive maintenance and tracking deadline timelines.

---

### 2.7 In-App & Email Notifications (`NotificationCenter.jsx`, `notifications.js`)
- **Supported Channels**:
  - **In-App**: Real-time notifications stored in client session state.
  - **Email (Resend API)**: Transactional emails for `newReport`, `taskAssigned`, `reworkRequested`, and `verificationComplete`.
