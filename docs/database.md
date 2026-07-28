# Database Schema & Entity Documentation — AssetLink

This document describes the PostgreSQL database schema hosted on Supabase Cloud, entity-relationship models, constraints, and TypeScript bindings (`dashboard/src/types/supabase.ts`).

---

## 1. Entity Relationship Diagram (ERD)

```
        ┌─────────────────────────┐
        │         schools         │
        └────────────┬────────────┘
                     │ 1
                     │
                     │ N
        ┌────────────┴────────────┐
        │         profiles        │
        └─────────────────────────┘

        ┌─────────────────────────┐
        │         schools         │
        └────────────┬────────────┘
                     │ 1
                     │
                     │ N
        ┌────────────┴────────────┐
        │          assets         │
        └────────────┬────────────┘
                     │ 1
                     │
                     │ N
        ┌────────────┴────────────┐
        │     repair_requests     │
        └────────────┬────────────┘
                     │ 1 (optional)
                     │
                     │ 1 (optional)
        ┌────────────┴────────────┐
        │    maintenance_tasks    │
        └─────────────────────────┘
```

---

## 2. Table Specifications

### 2.1 `schools`
Stores educational institutions registered within the system.

| Column | Type | Nullable | Description |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` (PK) | No | Primary Key |
| `name` | `TEXT` | No | Full school name |
| `division` | `TEXT` | Yes | DepEd Division name |
| `created_at` | `TIMESTAMPTZ` | Yes | Creation timestamp |

---

### 2.2 `profiles`
Extends Supabase `auth.users` with application-specific user profiles and role attributes.

| Column | Type | Nullable | Description |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` (PK/FK) | No | Primary Key (references `auth.users.id`) |
| `email` | `TEXT` | Yes | User email address |
| `full_name` | `TEXT` | Yes | User's complete name |
| `role` | `TEXT` | Yes | Role (`teacher`, `principal`, `maintenance`, `admin`) |
| `status` | `TEXT` | Yes | Account status (`pending`, `approved`, `rejected`) |
| `employee_id` | `TEXT` | Yes | School employee identifier |
| `school_id` | `UUID` (FK) | Yes | Foreign Key referencing `schools.id` |
| `school_name` | `TEXT` | Yes | Cached school name for fast query lookup |
| `department` | `TEXT` | Yes | Department assignment |
| `specialization` | `TEXT` | Yes | Maintenance skill or teaching subject |
| `phone_number` | `TEXT` | Yes | Contact phone number |
| `room_no` | `TEXT` | Yes | Room allocation |
| `room_number` | `TEXT` | Yes | Alternative room number field |
| `created_at` | `TIMESTAMPTZ` | Yes | Record creation timestamp |
| `updated_at` | `TIMESTAMPTZ` | Yes | Record update timestamp |

---

### 2.3 `assets`
Stores physical school assets, facilities, equipment, and QR identifiers.

| Column | Type | Nullable | Description |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` (PK) | No | Primary Key |
| `asset_code` | `TEXT` | No | Unique QR code tag (e.g. `ASSET-2026-001`) |
| `name` | `TEXT` | No | Name of asset |
| `description` | `TEXT` | Yes | Detailed description |
| `category` | `TEXT` | Yes | Category (`IT`, `Furniture`, `Electrical`, etc.) |
| `condition` | `TEXT` | Yes | Asset state (`Good`, `Fair`, `Damaged`, `Decommissioned`) |
| `location` | `TEXT` | Yes | Room / Building location |
| `school_id` | `UUID` (FK) | Yes | Foreign key referencing `schools.id` |
| `school_name` | `TEXT` | Yes | Cached school name |
| `created_at` | `TIMESTAMPTZ` | Yes | Creation timestamp |
| `updated_at` | `TIMESTAMPTZ` | Yes | Update timestamp |

---

### 2.4 `repair_requests`
Stores damage reports filed by teachers and tracked through principal approval and verification.

| Column | Type | Nullable | Description |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` (PK) | No | Primary Key |
| `request_number` | `TEXT` | Yes | Human-readable ID (e.g. `REQ-1042`) |
| `asset_id` | `UUID` (FK) | Yes | Foreign Key referencing `assets.id` |
| `asset_code` | `TEXT` | Yes | Asset code snapshot |
| `asset_name` | `TEXT` | Yes | Asset name snapshot |
| `description` | `TEXT` | Yes | Damage description |
| `priority` | `TEXT` | Yes | Priority level (`low`, `medium`, `high`, `urgent`) |
| `status` | `TEXT` | Yes | Lifecycle status (`pending`, `approved`, `in_progress`, `completed`, `verified`, `rejected`) |
| `photo_url` | `TEXT` | Yes | Damage report image URL |
| `completion_photo` | `TEXT` | Yes | Repair proof photo URL |
| `reported_by_name`| `TEXT` | Yes | Reporter full name |
| `reported_by_email`| `TEXT` | Yes | Reporter email |
| `assigned_to_name` | `TEXT` | Yes | Assigned technician name |
| `assigned_to_email`| `TEXT` | Yes | Assigned technician email |
| `approved_by_name` | `TEXT` | Yes | Approving Principal name |
| `approved_at` | `TIMESTAMPTZ` | Yes | Approval timestamp |
| `scheduled_start_date`| `TIMESTAMPTZ`| Yes| Scheduled start date |
| `sla_deadline` | `TIMESTAMPTZ` | Yes | Service Level Agreement target completion deadline |
| `completed_at` | `TIMESTAMPTZ` | Yes | Completion timestamp |
| `actual_cost` | `NUMERIC` | Yes | Incurred financial repair cost |
| `materials_used` | `TEXT` | Yes | List of replacement parts / supplies |
| `maintenance_notes`| `TEXT` | Yes | Technician notes |
| `principal_notes` | `TEXT` | Yes | Triage / Principal instructions |
| `teacher_confirmation`| `BOOLEAN`| Yes| Verification status |
| `teacher_verification_notes`| `TEXT`| Yes| Verification / rework feedback |
| `school_id` | `UUID` | Yes | School reference ID |
| `school_name` | `TEXT` | Yes | School name |
| `created_at` | `TIMESTAMPTZ` | Yes | Creation timestamp |
| `updated_at` | `TIMESTAMPTZ` | Yes | Update timestamp |

---

### 2.5 `maintenance_tasks`
Stores actionable maintenance work orders assigned to technicians.

| Column | Type | Nullable | Description |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` (PK) | No | Primary Key |
| `repair_request_id`| `UUID` | Yes | Reference to originating `repair_requests.id` |
| `request_number` | `TEXT` | Yes | Synced request number |
| `asset_name` | `TEXT` | Yes | Asset name |
| `asset_code` | `TEXT` | Yes | Asset code |
| `assigned_to_name` | `TEXT` | Yes | Assigned technician name |
| `assigned_to_email`| `TEXT` | Yes | Assigned technician email |
| `priority` | `TEXT` | Yes | Priority level |
| `status` | `TEXT` | Yes | Status (`pending`, `in_progress`, `completed`) |
| `description` | `TEXT` | Yes | Task instructions |
| `photo_url` | `TEXT` | Yes | Original damage photo |
| `completion_photo_url`| `TEXT`| Yes | Proof of fix photo |
| `cost` | `NUMERIC` | Yes | Recorded repair cost |
| `maintenance_notes`| `TEXT` | Yes | Work log notes |
| `scheduled_start_date`| `TIMESTAMPTZ`| Yes| Scheduled start |
| `sla_deadline` | `TIMESTAMPTZ` | Yes | SLA target date |
| `completed_at` | `TIMESTAMPTZ` | Yes | Work completion date |
| `reported_by_name` | `TEXT` | Yes | Reporter name |
| `school_name` | `TEXT` | Yes | School location |
| `created_at` | `TIMESTAMPTZ` | Yes | Creation timestamp |
| `updated_at` | `TIMESTAMPTZ` | Yes | Update timestamp |

---

## 3. TypeScript Type Generation

Database types are generated directly from Supabase schema using the command:

```bash
npm run supabase:gen
```

This updates `dashboard/src/types/supabase.ts` and copies the output to `landing/lib/supabase-types.ts`.
