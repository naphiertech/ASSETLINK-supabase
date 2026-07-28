# Testing Strategy & Quality Assurance — AssetLink

This document describes the quality assurance workflow, linting configurations, static type verification, and build validation in AssetLink.

---

## 1. Static Analysis & Verification Controls

### 1.1 ESLint Code Syntax Verification

- **Dashboard**: Run ESLint checks using:
  ```bash
  npm run lint --prefix dashboard
  ```
- **Landing**: Run Next.js linting:
  ```bash
  npx pnpm --dir landing lint
  ```

### 1.2 TypeScript Compiler Verification

Checks for type correctness across generated Supabase types (`supabase.ts`) and TypeScript components:

```bash
npm run typecheck --prefix dashboard
```

---

## 2. Build Verification Pipeline

Before releasing or deploying changes, run full compilation tests across workspaces:

```bash
# 1. Compile Dashboard React SPA
npm run build --prefix dashboard

# 2. Verify Capacitor Native Sync
npm run cap:sync:dashboard

# 3. Compile Landing Next.js Bundle
npx pnpm --dir landing build
```

---

## 3. Recommended End-to-End (E2E) Test Plan

For automated browser testing (e.g., via Playwright or Cypress), execute the following user journey smoke tests:

1. **Auth Journey**: Sign up new Teacher ➔ Verify redirect to `RoleSelection` ➔ Confirm `pending` status block screen appears.
2. **Approval Journey**: Log in as Principal ➔ Open `/user-approvals` ➔ Approve new Teacher.
3. **Damage Reporting Journey**: Log in as approved Teacher ➔ Open `/report-damage?code=ASSET-2026-001` ➔ Submit damage report ➔ Confirm record created in `repair_requests`.
4. **Triage Journey**: Log in as Principal ➔ Open `/repair-requests` ➔ Assign priority and technician ➔ Confirm `maintenance_tasks` row generated.
5. **Repair & Verification Journey**: Log in as Technician ➔ Complete task at `/tasks` ➔ Log in as Teacher ➔ Confirm repair at `/repair-requests`.
