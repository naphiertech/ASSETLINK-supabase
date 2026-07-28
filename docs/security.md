# Security Architecture & Risk Mitigation — AssetLink

This document describes the security architecture, input validation, authentication safeguards, Row-Level Security (RLS), and risk mitigations implemented in AssetLink.

---

## 1. Security Architecture Matrix

| Security Layer | Implementation Mechanism | Protection Goal |
| :--- | :--- | :--- |
| **Authentication** | Supabase Auth (JWT Tokens, Refresh Tokens) | Verified Identity |
| **Authorization** | Application RBAC & Account Approval Gate (`status === 'approved'`) | Access Restriction |
| **Data Security** | Postgres Row-Level Security (RLS) Policies | Isolation by Role/School |
| **Input Validation** | Client Zod Schemas & React Hook Form | Injection & XSS Defense |
| **Secret Management**| `.env` & `.gitignore` isolation | Credential Exposure Prevention |
| **Transport** | HTTPS forced across web & Capacitor Android (`androidScheme: "https"`) | MITM Attack Defense |

---

## 2. Threat Vector Mitigations

### 2.1 Cross-Site Scripting (XSS) Prevention
- React automatically escapes rendered values in JSX elements.
- Input fields sanitize values prior to firing PostgREST mutations.

### 2.2 SQL Injection Prevention
- All database interactions use Supabase's parameterized PostgREST client API rather than raw string concatenation.

### 2.3 Account Privilege Escalation Defense
- The `profiles.role` and `profiles.status` columns are protected. Users cannot manipulate their own role or approve their own pending account status; these operations are restricted to `principal` and `admin` roles.

### 2.4 Unverified Account Block
- Even if a malicious user bypasses client navigation to hit protected routes, `AuthenticatedApp.jsx` evaluates `currentUser.status`. If status is `pending`, all dashboard views are blocked.
