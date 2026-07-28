# Authorization & Role-Based Access Control (RBAC) — AssetLink

This document defines the Role-Based Access Control (RBAC) model, account approval lifecycle, and route protection rules in AssetLink.

---

## 1. Role Definitions & Permissions Matrix

AssetLink enforces permissions dynamically based on the authenticated user's role stored in `profiles.role`.

| Feature / Action | Teacher | Maintenance | Principal | Admin |
| :--- | :---: | :---: | :---: | :---: |
| Scan QR Codes / View Asset Public Page | Yes | Yes | Yes | Yes |
| File Damage Report (`/report-damage`) | Yes | No | Yes | Yes |
| Confirm / Verify Repair (`/repair-requests`) | Yes | No | Yes | Yes |
| Request Repair Rework | Yes | No | Yes | Yes |
| View Assigned Work Orders (`/tasks`) | No | Yes | Yes | Yes |
| Update Task Status & Attach Photos (`/tasks`)| No | Yes | Yes | Yes |
| Triage Requests & Assign SLA/Priority | No | No | Yes | Yes |
| Approve / Reject User Registrations | No | No | Yes | Yes |
| View System Analytics & Reports (`/analytics`) | No | No | Yes | Yes |
| Manage Asset Inventory (`/assets`) | Read-only | Read-only | Yes | Yes |

---

## 2. Account Approval State Machine

To protect school records, user accounts must pass an explicit administrative approval gate before accessing dashboard features.

```
┌────────────────────────────────────────────────────────┐
│                   New User Register                    │
└───────────────────────────┬────────────────────────────┘
                            │
                            ▼
              Status Set to 'pending' in profiles
                            │
                            ▼
┌────────────────────────────────────────────────────────┐
│                   Principal Review                     │
│                (at /user-approvals)                    │
└───────────────┬────────────────────────┬───────────────┘
                │                        │
                ▼                        ▼
       Action: Approve           Action: Reject
                │                        │
                ▼                        ▼
       Status: 'approved'        Status: 'rejected'
                │                        │
                ▼                        ▼
       User Granted Access       Session Sign Out / Blocked
```

- **Exemption Rule**: Users with `role === 'principal'` or `role === 'admin'` bypass the pending approval screen so they can access `/user-approvals` to process new user registrations.

---

## 3. Client-Side Route Protection (`AuthenticatedApp.jsx`)

Route evaluation occurs in sequence:

```javascript
// 1. Wait for Auth Session & Profile Hydration
if (isLoadingAuth) return <DashboardLoading />;

// 2. Unauthenticated -> Redirect to /login
if (!currentUser) return <Routes><Route path="*" element={<Navigate to="/login" replace />} /></Routes>;

// 3. Authenticated but Role Selection Missing -> Redirect to /role-selection
if (!role) return <Routes><Route path="*" element={<Navigate to="/role-selection" replace />} /></Routes>;

// 4. Authenticated but Account Pending -> Render Restricted Approval Notice
if (currentUser.status === 'pending' && role !== 'principal' && role !== 'admin') {
    return <PendingApprovalScreen />;
}

// 5. Normal Authorized App Flow
return (
    <Routes>
        <Route element={<Layout />}>
            <Route path="/" element={renderDashboard()} />
            ...
        </Route>
    </Routes>
);
```

### Dynamic Component Rendering by Role
- **`renderDashboard()`**:
  - `role === 'maintenance'` ➔ `<DashboardMaintenance />`
  - `role === 'principal'` or `'admin'` ➔ `<DashboardPrincipal />`
  - `role === 'teacher'` ➔ `<DashboardTeacher />`
- **`renderRepairRequests()`**:
  - `role === 'principal'` or `'admin'` ➔ `<RepairRequestsPrincipal />`
  - `role === 'teacher'` ➔ `<RepairRequestsTeacher />`

---

## 4. Row-Level Security (RLS) & DB Access Control

While client routing restricts UI accessibility, data security is ultimately enforced at the database level via **Supabase Postgres Row-Level Security (RLS)** policies on:
- `profiles`: Users can view profiles in their school; only principals/admins can update user `status`.
- `repair_requests`: Teachers can insert reports for their school; Principals can update triage fields.
- `maintenance_tasks`: Technicians can query and update tasks assigned to their email/ID.
