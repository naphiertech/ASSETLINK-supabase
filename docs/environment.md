# Environment Setup & Secrets Specification — AssetLink

This document defines all environment variables, secrets, and environment file requirements for local development and production deployments.

---

## 1. Environment Variable Inventory

### 1.1 Dashboard Workspace (`dashboard/.env`)

Variables must be prefixed with `VITE_` to be embedded by Vite into the client build bundle.

| Variable Name | Required | Description | Example Value |
| :--- | :---: | :--- | :--- |
| `VITE_SUPABASE_URL` | **Yes** | HTTPS URL of your Supabase Cloud instance. | `https://xyzproject.supabase.co` |
| `VITE_SUPABASE_ANON_KEY` | **Yes** | Supabase publishable anonymous API key. | `eyJhbGciOiJIUzI1NiIsIn...` |
| `VITE_RESEND_API_KEY` | Optional | API Key for Resend email dispatch service. | `re_123456789abcdef` |

---

### 1.2 Landing Page Workspace (`landing/.env.local`)

Variables must be prefixed with `NEXT_PUBLIC_` to be accessible in Next.js browser components.

| Variable Name | Required | Description | Example Value |
| :--- | :---: | :--- | :--- |
| `NEXT_PUBLIC_SUPABASE_URL` | **Yes** | HTTPS URL of your Supabase Cloud instance. | `https://xyzproject.supabase.co` |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | **Yes** | Supabase publishable anonymous API key. | `eyJhbGciOiJIUzI1NiIsIn...` |

---

## 2. Security Precautions & Best Practices

1. **Do Not Commit `.env` or `.env.local` Files**:
   - Ensure `.env` and `.env.local` are explicitly listed in `.gitignore`.
2. **Publishable Keys vs. Service Role Keys**:
   - Only expose the Supabase `ANON_KEY` to client applications.
   - **NEVER** expose the Supabase `SERVICE_ROLE_KEY` in frontend code, as it bypasses all Row-Level Security policies.
3. **Resend API Key Security Note**:
   - `VITE_RESEND_API_KEY` is embedded in the client bundle for direct REST calls. For enterprise production deployments, move email dispatch to a Supabase Edge Function to keep the key confidential.
