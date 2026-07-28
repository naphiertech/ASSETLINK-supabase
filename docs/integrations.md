# Third-Party Integrations — AssetLink

This document describes all third-party integrations, external service APIs, and SDK protocols used in AssetLink.

---

## 1. Supabase Cloud Integration

- **Service Provider**: Supabase, Inc.
- **Protocol**: HTTPS (REST API via PostgREST) & WebSockets (Realtime Channels).
- **Authentication**: JWT Bearer Tokens.
- **Key Modules**:
  - `auth`: Manages identity, registration, Google OAuth, and email magic links.
  - `db`: PostgreSQL 15 database storing `assets`, `profiles`, `repair_requests`, `maintenance_tasks`, `schools`.
  - `realtime`: Instant updates on repair request status updates.

---

## 2. Transactional Email Integration (Resend API)

- **Service Provider**: Resend Technologies.
- **Endpoint**: `https://api.resend.com/emails`.
- **Authentication**: HTTP Header `Authorization: Bearer VITE_RESEND_API_KEY`.
- **Sender Identity**: `AssetLink <onboarding@resend.dev>`.
- **Triggers**:
  - `newReport`: Damage report submitted ➔ Email sent to Principal.
  - `taskAssigned`: Task triaged ➔ Email sent to Maintenance Technician.
  - `reworkRequested`: Rework requested ➔ Email sent to Maintenance Technician.
  - `verificationComplete`: Fix verified ➔ Email sent to Principal.

---

## 3. Capacitor Native Mobile Runtime

- **Provider**: Ionic / Capacitor Framework.
- **Capabilities**:
  - Web-to-Native Bridge allowing JavaScript execution to invoke native C++/Java/Objective-C iOS and Android plugins.
  - `@capacitor/camera`: Camera interface for snapping damage/completion photos and scanning asset QR codes.
  - `@capacitor/browser`: In-App Browser for handling OAuth redirects securely on mobile devices.
