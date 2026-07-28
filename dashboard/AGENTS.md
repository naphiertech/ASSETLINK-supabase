# Dashboard Agent Guide (DOX Contract)

## Purpose
The `dashboard/` directory contains the main functional application for AssetLink. It is a role-based portal (Teachers, Principals, Maintenance) that tracks repairs, handles QR code scanning, and manages work orders. It compiles into native mobile apps via Capacitor.

## Ownership
- Owned by the frontend and app packaging developers.

## Local Contracts
- **Backend Connection**: Interacts directly with Supabase Cloud Postgres database via `@supabase/supabase-js`.
- **Environment Config**: Uses environment variables prefixed with `VITE_` (such as `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`).
- **Mobile Container**: Runs inside a Capacitor WebView container on Android and iOS devices.
- **Routing**: Client-side navigation handled by `react-router-dom`.

## Work Guidance
- **Mobile-First UX**: Design components with touch targets (minimum 48x48px) and responsive margins.
- **Capacitor Compatibility**: Avoid window/browser APIs (like redirects via `window.location.assign`) when running on native platforms. Use `@capacitor/browser` for external OAuth.
- **State Management**: Use React Query for caching database requests and keep client states synchronized with Supabase database.
- **Form Validation**: Use Zod schema validation combined with `react-hook-form`.

## Verification
- **Web Build Check**: `npm run build` from the dashboard directory to verify successful Vite compilation.
- **Sync Check**: `npx cap sync` to verify assets transfer successfully to target native projects (`android` / `ios`).
- **Formatting & Linting**: `npm run lint` and `npm run typecheck` to ensure code consistency.

## Child DOX Index
This directory currently has no nested child DOX boundaries.
