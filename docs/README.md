# AssetLink — Technical Documentation Index

Welcome to the official technical documentation suite for **AssetLink**, a smart school asset management and QR-enabled repair tracking system designed for public schools.

This documentation serves as the single source of truth for software engineers, systems architects, DevOps engineers, and technical maintainers.

---

## 📚 Table of Contents

| Document | Description |
| :--- | :--- |
| [Architecture Guide](file:///c:/Users/NaphierNODE/Documents/ASSETLINK-supabase/docs/architecture.md) | Monorepo layout, system boundaries, Supabase backend, mobile wrappers, and routing architecture. |
| [Folder Structure](file:///c:/Users/NaphierNODE/Documents/ASSETLINK-supabase/docs/folder_structure.md) | Detailed directory and module organization across `landing/`, `dashboard/`, and root configurations. |
| [Feature Inventory](file:///c:/Users/NaphierNODE/Documents/ASSETLINK-supabase/docs/features.md) | Comprehensive specification of user roles, QR scanning, damage reporting, triage, and repair verification. |
| [Database Schema](file:///c:/Users/NaphierNODE/Documents/ASSETLINK-supabase/docs/database.md) | Complete Supabase Postgres table definitions, relationships, foreign keys, status fields, and TypeScript types. |
| [API & Data Layer](file:///c:/Users/NaphierNODE/Documents/ASSETLINK-supabase/docs/api.md) | Supabase JS client integration, PostgREST queries, realtime subscriptions, and Resend transactional email endpoints. |
| [Authentication](file:///c:/Users/NaphierNODE/Documents/ASSETLINK-supabase/docs/authentication.md) | Supabase Auth implementation, session lifecycle, password recovery, profile hydration, and avatar synchronization. |
| [Authorization & RBAC](file:///c:/Users/NaphierNODE/Documents/ASSETLINK-supabase/docs/authorization.md) | Role-Based Access Control (Teacher, Principal, Maintenance, Admin), account approval workflow (`pending`/`approved`), and route guards. |
| [Implementation Details](file:///c:/Users/NaphierNODE/Documents/ASSETLINK-supabase/docs/implementation.md) | Framework configurations (Next.js, Vite), UI libraries (Radix, Tailwind), animation engines (Framer Motion, Lenis), and state management. |
| [Configuration](file:///c:/Users/NaphierNODE/Documents/ASSETLINK-supabase/docs/configuration.md) | Detailed analysis of configuration manifests (`vite.config.js`, `next.config.mjs`, `capacitor.config.json`, `tailwind.config.js`). |
| [Environment Setup](file:///c:/Users/NaphierNODE/Documents/ASSETLINK-supabase/docs/environment.md) | Required environment variables for local development, production deployments, and API integrations. |
| [Deployment Guide](file:///c:/Users/NaphierNODE/Documents/ASSETLINK-supabase/docs/deployment.md) | Build commands, Vercel hosting setup, Vite static bundling, and Capacitor iOS/Android packaging steps. |
| [Performance Optimization](file:///c:/Users/NaphierNODE/Documents/ASSETLINK-supabase/docs/performance.md) | Hardware acceleration, memoization, lazy loading, scroll throttling, and Supabase client caching strategies. |
| [Security Architecture](file:///c:/Users/NaphierNODE/Documents/ASSETLINK-supabase/docs/security.md) | Row-Level Security (RLS) policies, environment variable isolation, input validation, and credential security. |
| [Testing Strategy](file:///c:/Users/NaphierNODE/Documents/ASSETLINK-supabase/docs/testing.md) | Linting workflows, TypeScript compilation verification, component testing recommendations, and build checks. |
| [Developer Onboarding](file:///c:/Users/NaphierNODE/Documents/ASSETLINK-supabase/docs/development.md) | Quickstart commands, prerequisites, local server workflows, workspace scripts, and type-gen commands. |
| [Dependencies Directory](file:///c:/Users/NaphierNODE/Documents/ASSETLINK-supabase/docs/dependencies.md) | Full inventory of primary, shared, and development npm/pnpm packages across workspaces. |
| [Third-Party Integrations](file:///c:/Users/NaphierNODE/Documents/ASSETLINK-supabase/docs/integrations.md) | Service specifications for Supabase Cloud Services, Resend Email API, and Capacitor Native Plugins. |
| [Glossary](file:///c:/Users/NaphierNODE/Documents/ASSETLINK-supabase/docs/glossary.md) | Terminology, abbreviations, and DepEd domain concepts. |
| [Architectural Decisions (ADR)](file:///c:/Users/NaphierNODE/Documents/ASSETLINK-supabase/docs/decisions/0001-monorepo-supabase-capacitor.md) | Key architectural decisions and selection rationale. |

---

## 🏛️ System Overview

```
                      +-----------------------------+
                      |      Landing Page           |
                      |   (Next.js App Router)      |
                      +--------------+--------------+
                                     |
                                     v
                      +-----------------------------+
                      |      React Dashboard        |
                      |   (Vite + React Router)     |
                      +-------+-------------+-------+
                              |             |
           +------------------+             +-------------------+
           v                                                    v
+-----------------------+                            +--------------------+
|  Capacitor Packaging  |                            |   Supabase Cloud   |
|   (Android / iOS)     |                            | (Postgres + Auth)  |
+-----------------------+                            +--------------------+
```

- **Monorepo Management**: Uses pnpm workspace orchestration (`pnpm dev` for concurrent runtime).
- **Client Application**: SPA powered by React 19 and Vite 6, styled with Tailwind CSS & Radix UI primitives.
- **Public Portal**: SSR/SSG page built with Next.js 15 App Router, Framer Motion, and Lenis smooth scroll.
- **Data & Auth**: Managed by Supabase Cloud (Postgres database, real-time channels, and authentication).
- **Mobile Container**: Native Android and iOS wrappers compiled via Capacitor 7.
