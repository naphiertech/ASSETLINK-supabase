# API & Data Access Layer Documentation — AssetLink

This document describes the client-side data access layer, Supabase SDK integration, PostgREST queries, real-time channel subscriptions, and third-party transactional email integration (Resend API).

---

## 1. Supabase Client Setup

AssetLink interacts with Supabase using `@supabase/supabase-js`.

### Client Instantiation (`dashboard/src/lib/supabase.js`)

```javascript
import { createClient } from '@supabase/supabase-js'

const supabaseUrl = import.meta.env.VITE_SUPABASE_URL
const supabaseAnonKey = import.meta.env.VITE_SUPABASE_ANON_KEY

export const supabase = createClient(supabaseUrl, supabaseAnonKey)
```

In `landing/lib/supabase.ts`, the client is instantiated via:

```typescript
import { createClient } from '@supabase/supabase-js'

const supabaseUrl = process.env.NEXT_PUBLIC_SUPABASE_URL!
const supabaseAnonKey = process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!

export const supabase = createClient(supabaseUrl, supabaseAnonKey)
```

---

## 2. Data Fetching Patterns

### 2.1 Profile Hydration Query
Executed in `AuthContext.jsx` upon authentication initialization:

```javascript
const { data: profile, error } = await supabase
    .from('profiles')
    .select('*')
    .eq('id', supabaseUser.id)
    .single();
```

### 2.2 Asset Query by QR Code (`ReportDamage.jsx`)

```javascript
const { data: asset, error } = await supabase
    .from('assets')
    .select('*')
    .eq('asset_code', scannedCode)
    .single();
```

### 2.3 Fetch Pending Repair Requests (`RepairRequestsPrincipal.jsx`)

```javascript
const { data: requests, error } = await supabase
    .from('repair_requests')
    .select('*')
    .order('created_at', { ascending: false });
```

### 2.4 Submit Damage Report (`ReportDamage.jsx`)

```javascript
const { data, error } = await supabase
    .from('repair_requests')
    .insert([
        {
            asset_id: asset.id,
            asset_code: asset.asset_code,
            asset_name: asset.name,
            description: damageDescription,
            photo_url: photoUrl,
            status: 'pending',
            reported_by_name: currentUser.full_name,
            reported_by_email: currentUser.email,
            school_name: currentUser.school_name,
        }
    ]);
```

### 2.5 Approve Request & Create Task (`RepairRequestsPrincipal.jsx`)

```javascript
// Step 1: Update Repair Request Status
await supabase
    .from('repair_requests')
    .update({
        status: 'approved',
        priority: priority,
        assigned_to_name: technician.name,
        assigned_to_email: technician.email,
        sla_deadline: slaDate,
        approved_by_name: currentUser.full_name,
        approved_at: new Date().toISOString()
    })
    .eq('id', requestId);

// Step 2: Insert Maintenance Task
await supabase
    .from('maintenance_tasks')
    .insert([
        {
            repair_request_id: requestId,
            asset_name: request.asset_name,
            asset_code: request.asset_code,
            assigned_to_name: technician.name,
            assigned_to_email: technician.email,
            priority: priority,
            status: 'pending',
            description: request.description,
            photo_url: request.photo_url,
            sla_deadline: slaDate,
            reported_by_name: request.reported_by_name,
            school_name: request.school_name
        }
    ]);
```

---

## 3. Real-Time Database Subscriptions

Components subscribe to Supabase Postgres Changes via WebSockets to keep dashboard UI elements in sync without polling:

```javascript
const subscription = supabase
    .channel('public:repair_requests')
    .on('postgres_changes', { event: '*', schema: 'public', table: 'repair_requests' }, payload => {
        // Refetch or update local React component state
        fetchRepairRequests();
    })
    .subscribe();

// Cleanup on component unmount
return () => {
    supabase.removeChannel(subscription);
};
```

---

## 4. Third-Party Transactional Email API (Resend)

AssetLink integrates with the **Resend API** via HTTP POST requests in `dashboard/src/lib/notifications.js`.

### Endpoint & Dispatch Logic

- **API Endpoint**: `https://api.resend.com/emails`
- **Method**: `POST`
- **Headers**:
  - `Content-Type: application/json`
  - `Authorization: Bearer VITE_RESEND_API_KEY`
- **Payload Schema**:

```json
{
  "from": "AssetLink <onboarding@resend.dev>",
  "to": ["user@example.com"],
  "subject": "[AssetLink] New Damage Report: Chair ASSET-001",
  "html": "<div style='font-family: sans-serif;'>...</div>"
}
```

### Pre-Defined Notification Templates (`notifications.js`)
- `templates.newReport(report)`: Dispatched to Principal on new submission.
- `templates.taskAssigned(task)`: Dispatched to Maintenance Technician on triage.
- `templates.reworkRequested(report, feedback)`: Dispatched to Technician if Teacher requests rework.
- `templates.verificationComplete(report)`: Dispatched to Principal/Teacher on repair closure.
