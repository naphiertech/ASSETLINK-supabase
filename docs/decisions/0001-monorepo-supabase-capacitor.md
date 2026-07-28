# ADR 0001: Selection of Monorepo Architecture, Supabase Cloud, and Capacitor Mobile Container

- **Status**: Accepted
- **Date**: 2026-07-27
- **Deciders**: Systems Engineering & Architecture Lead

---

## 1. Context & Problem Statement

Public schools in the Philippines require an asset management and repair tracking system. The system needs to serve three key requirements:
1. Provide a high-performance, SEO-optimized public landing website to present the platform's vision, features, and educational impact.
2. Provide a real-time, role-based functional portal (Teachers, Principals, Maintenance) that operates efficiently on mobile web browsers and desktop screens.
3. Deploy as native mobile applications (Android/iOS) for field maintenance staff scanning asset QR codes on-site.

---

## 2. Decision Rationale

### 2.1 Monorepo Architecture (`landing/` + `dashboard/`)
- **Decision**: Structure the repository as a monorepo using pnpm workspaces.
- **Rationale**: Keeps the promotional landing page (`landing/`) and the complex operational portal (`dashboard/`) cleanly separated while allowing shared TypeScript database types (`supabase.ts`) and common asset resources.

### 2.2 React 19 + Vite 6 for Dashboard
- **Decision**: Use Vite and React for the functional dashboard SPA instead of Next.js SSR.
- **Rationale**: Vite provides instant hot module reloading (HMR) and lightweight static bundle output (`dist/`), which is required for Capacitor native mobile WebView encapsulation.

### 2.3 Supabase for Backend & Auth
- **Decision**: Utilize Supabase Cloud (PostgreSQL, Supabase Auth, Realtime WebSockets).
- **Rationale**: Eliminates the overhead of maintaining custom backend server infrastructure. Built-in Row-Level Security (RLS) handles database authorization, while real-time channels synchronize repair updates across user devices instantly.

### 2.4 Capacitor for Native Mobile Packaging
- **Decision**: Package the Vite React dashboard using Capacitor 7 instead of React Native.
- **Rationale**: Capacitor allows 100% code reuse between the web dashboard and native Android/iOS apps. Camera plugins (`@capacitor/camera`) grant native hardware access for QR code scanning without writing separate native UI code.

---

## 3. Consequences & Trade-offs

- **Positives**:
  - Zero code duplication between web and native mobile dashboard features.
  - Type safety enforced via generated Supabase TypeScript definitions across workspaces.
  - Sub-second build times via Vite.
- **Negatives / Risks**:
  - Resend email API keys in client context require cautious isolation or future migration to Supabase Edge Functions.
  - Native iOS builds require Xcode on macOS hardware.
