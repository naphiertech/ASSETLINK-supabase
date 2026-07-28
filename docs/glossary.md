# Technical & Domain Glossary — AssetLink

This document defines key terminology, domain concepts, and technical acronyms used across the AssetLink system.

---

## 1. Domain Terminology

- **DepEd**: Department of Education (Republic of the Philippines).
- **SDG 4**: United Nations Sustainable Development Goal 4 (Quality Education). AssetLink supports SDG 4 by ensuring school facilities and learning materials remain functional.
- **Asset Code**: Unique string identifier (e.g. `ASSET-2026-001`) encoded into QR code tags affixed to physical school assets.
- **Service Level Agreement (SLA)**: Targeted deadline for resolving damage reports based on triage priority (Urgent = 24h, High = 48h, Medium = 5d, Low = 10d).
- **Triage**: The process performed by the Principal to review pending damage reports, assign priority levels, calculate SLA target dates, and dispatch work orders to maintenance staff.
- **Rework Protocol**: Workflow step allowing a Teacher to reject a completed repair if the asset remains damaged, forcing the task back into `in_progress` status with feedback notes.

---

## 2. Technical Acronyms

- **RBAC**: Role-Based Access Control.
- **RLS**: Row-Level Security (Postgres database policy enforcing access limits per query).
- **SPA**: Single-Page Application (Vite + React dashboard).
- **SSR / SSG**: Server-Side Rendering / Static Site Generation (Next.js landing page).
- **JWT**: JSON Web Token (used by Supabase Auth).
- **SLA**: Service Level Agreement.
