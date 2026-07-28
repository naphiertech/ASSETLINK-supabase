# Changelog — AssetLink

All notable changes to the AssetLink project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [1.0.0] - 2026-07-27

### Added
- **Comprehensive Documentation Suite**: Created structured technical documentation under `docs/`:
  - System Architecture (`docs/architecture.md`)
  - Directory Structure (`docs/folder_structure.md`)
  - Feature Specifications (`docs/features.md`)
  - Database Schema & Types (`docs/database.md`)
  - API & Data Layer (`docs/api.md`)
  - Authentication Lifecycle (`docs/authentication.md`)
  - Authorization & RBAC (`docs/authorization.md`)
  - Implementation Details (`docs/implementation.md`)
  - Configuration Reference (`docs/configuration.md`)
  - Environment Variables (`docs/environment.md`)
  - Deployment & Capacitor Packaging (`docs/deployment.md`)
  - Performance Optimization (`docs/performance.md`)
  - Security Architecture (`docs/security.md`)
  - Testing Strategy (`docs/testing.md`)
  - Developer Setup Guide (`docs/development.md`)
  - Dependencies Directory (`docs/dependencies.md`)
  - Third-Party Integrations (`docs/integrations.md`)
  - Terminology Glossary (`docs/glossary.md`)
  - Architecture Decision Record 0001 (`docs/decisions/0001-monorepo-supabase-capacitor.md`)
- **Dashboard SPA (`dashboard/`)**:
  - Vite + React 19 single-page role-based portal (Teachers, Principals, Maintenance, Admin).
  - QR Code scanning and damage reporting protocol.
  - Principal triage dashboard, SLA deadline calculation, technician work order assignment.
  - Technician task management, completion photo upload, cost tracking.
  - Teacher verification and rework protocol.
  - Account approval state machine (`pending`, `approved`, `rejected`).
  - Native Capacitor 7 mobile wrapper configuration for Android and iOS.
- **Landing Website (`landing/`)**:
  - Next.js 15 App Router landing page with Tailwind CSS, Framer Motion animations, and Lenis smooth scrolling.
  - Educational impact overview, role previews, and system redirection.
- **Backend & Database (`supabase/`)**:
  - Supabase Cloud integration (PostgreSQL, Supabase Auth, Realtime WebSockets).
  - Schema definitions for `assets`, `profiles`, `repair_requests`, `maintenance_tasks`, and `schools`.
  - Transactional email dispatch via Resend API (`notifications.js`).
