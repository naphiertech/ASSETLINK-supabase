# System Architecture — AssetLink

This document describes the high-level architecture, subsystem boundaries, data flow, and runtime containers of the AssetLink platform.

---

## 1. Architectural Pattern

AssetLink is designed as a **Three-Tier Monorepo Architecture**:

1. **Public Presentation Tier (`landing/`)**: A Next.js App Router application optimized for search engine visibility, public communications, and system orientation.
2. **Operational Application Tier (`dashboard/`)**: A Single-Page Application (SPA) built with React 19 and Vite 6. It houses role-based user interfaces and can be compiled into native iOS and Android mobile binaries.
3. **Backend Service & Storage Tier (`supabase/` / Supabase Cloud)**: A managed PostgreSQL database, authentication provider, and real-time subscription engine.

```
┌────────────────────────────────────────────────────────────────────────┐
│                               CLIENT TIER                              │
│                                                                        │
│  ┌───────────────────────────────┐   ┌──────────────────────────────┐  │
│  │         landing/              │   │         dashboard/           │  │
│  │   Next.js 15 (App Router)     │   │     Vite 6 + React 19 SPA    │  │
│  │   Framer Motion + Lenis       │   │     React Router 7           │  │
│  └──────────────┬────────────────┘   └──────────────┬───────────────┘  │
│                 │                                   │                  │
└─────────────────┼───────────────────────────────────┼──────────────────┘
                  │                                   │
                  │                                   │ (Capacitor Bridge)
                  │                                   v
                  │                    ┌──────────────────────────────┐
                  │                    │    Native Mobile Wrapper     │
                  │                    │     Capacitor iOS & Android  │
                  │                    └──────────────┬───────────────┘
                  │                                   │
                  v                                   v
┌────────────────────────────────────────────────────────────────────────┐
│                               BACKEND TIER                             │
│                                                                        │
│                    ┌──────────────────────────────┐                    │
│                    │        Supabase Cloud        │                    │
│                    │  - Auth (OAuth / Password)   │                    │
│                    │  - Postgres (REST / Realtime)│                    │
│                    └──────────────┬───────────────┘                    │
│                                   │                                    │
└───────────────────────────────────┼────────────────────────────────────┘
                                    v
                     ┌──────────────────────────────┐
                     │          Resend API          │
                     │    Transactional Emails      │
                     └──────────────────────────────┘
```

---

## 2. Subsystem Boundaries

### 2.1 Public Landing Site (`landing/`)
- **Framework**: Next.js 15 (React 19)
- **Routing**: Next.js App Router (`landing/app/`)
- **Key Responsibilities**:
  - Educational landing page detailing DepEd / SDG 4 compliance.
  - Interactive feature highlights (role previews, phone mocks, analytics previews).
  - Navigation entry point linking users to the operational dashboard (`/login` or hosted dashboard URL).

### 2.2 Functional Dashboard (`dashboard/`)
- **Framework**: React 19 SPA bundled via Vite 6
- **Routing**: React Router 7 (`BrowserRouter` at root, nested routes in `AuthenticatedApp.jsx`)
- **Key Responsibilities**:
  - Authenticated session management and role-based access control.
  - QR Code scanning and asset lookup.
  - Damage report submission (`/report-damage`).
  - Principal triage and task approval (`/repair-requests`, `/user-approvals`).
  - Maintenance task management (`/tasks`, `/calendar`).
  - System asset inventory management and analytics (`/assets`, `/analytics`).

### 2.3 Native Packaging (Capacitor)
- **Container**: Capacitor 7 (`dashboard/capacitor.config.json`)
- **Target OS**: Android (Java/Gradle project in `dashboard/android`) and iOS (Xcode project in `dashboard/ios`).
- **Bridge Capabilities**: Wraps Vite static output (`dist/`) into native webviews with camera access for QR scanning.

### 2.4 Cloud Backend (Supabase)
- **Database Engine**: PostgreSQL 15+
- **Protocol**: HTTPS REST via PostgREST and WebSockets for real-time table listeners.
- **Client SDK**: `@supabase/supabase-js` instantiated in `dashboard/src/lib/supabase.js` and `landing/lib/supabase.ts`.

---

## 3. Communication & Data Flow

### 3.1 Damage Reporting Flow
1. **Teacher** scans asset QR code or accesses `/report-damage?code=ASSET-XXX`.
2. App queries `assets` table via `@supabase/supabase-js`.
3. Teacher submits damage description and photo URL.
4. Record inserted into `repair_requests` with status `pending`.
5. Optional email notification dispatched to Principal via `sendEmail()` in `notifications.js`.

### 3.2 Triage & Work Order Assignment Flow
1. **Principal** opens `/repair-requests` in the dashboard.
2. Principal reviews report details, sets priority level and SLA deadline.
3. Upon approval:
   - `repair_requests.status` updated to `approved`.
   - New row created in `maintenance_tasks` assigned to a specific maintenance technician.
4. Email notification sent to technician.

### 3.3 Maintenance Execution & Verification Flow
1. **Maintenance Technician** views assigned tasks at `/tasks`.
2. Technician updates status to `in_progress` and eventually `completed`, attaching completion photos and actual cost.
3. `repair_requests.status` transitions to `completed`.
4. **Teacher** receives notification to verify repair at `/repair-requests`:
   - If satisfied: Teacher approves, status becomes `verified`.
   - If repair is incomplete: Teacher requests rework, status reverts to `in_progress`.

---

## 4. Architectural Constraints & Guarantees

- **Stateless Frontend**: Neither `landing/` nor `dashboard/` hold persistent application state on the server. All operational state is held in Supabase Postgres.
- **Client-Side Hydration**: User session is hydrated on startup via `supabase.auth.getSession()` and verified against `profiles` table in `AuthContext.jsx`.
- **Role Isolation**: UI routes and actions strictly check `currentUser.role` before rendering administrative views or executing DB mutations.
