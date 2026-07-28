# Developer Setup & Local Workflow — AssetLink

This document provides step-by-step instructions for getting started with development in the AssetLink monorepo.

---

## 1. Prerequisites

Ensure your local development environment has the following software installed:

- **Node.js**: v18.0.0 or higher (v20+ recommended)
- **PNPM**: Package manager (installed via `npm i -g pnpm`)
- **Git**: Source control
- **Supabase CLI** *(Optional for local database management)*: `npm i -g supabase`

---

## 2. Quickstart Environment Setup

### Step 1: Clone the Repository
```bash
git clone https://github.com/bagatata05/ASSETLINK-WITH-QR-CODE.git
cd ASSETLINK-WITH-QR-CODE
```

### Step 2: Install Workspace Dependencies
Run from the root directory to install dependencies across root, `dashboard`, and `landing`:

```bash
pnpm install
```

Alternatively, run the explicit install script:
```bash
npm run install:all
```

### Step 3: Configure Environment Variables
Create `.env` files in both workspace directories:

1. **Dashboard Environment (`dashboard/.env`)**:
   ```env
   VITE_SUPABASE_URL=https://your-supabase-project.supabase.co
   VITE_SUPABASE_ANON_KEY=your-supabase-anon-key
   VITE_RESEND_API_KEY=your-resend-api-key
   ```

2. **Landing Page Environment (`landing/.env.local`)**:
   ```env
   NEXT_PUBLIC_SUPABASE_URL=https://your-supabase-project.supabase.co
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your-supabase-anon-key
   ```

---

## 3. Running Local Development Servers

To launch both the **Landing Page** (`http://localhost:3000`) and **Dashboard App** (`http://localhost:5173`) concurrently:

```bash
pnpm dev
```

### Running Workspaces Separately
- **Dashboard Only**:
  ```bash
  npm run dev:dashboard
  ```
- **Landing Page Only**:
  ```bash
  npm run dev:landing
  ```

---

## 4. Useful Workspace Scripts

| Script Command | Purpose |
| :--- | :--- |
| `pnpm dev` | Starts Dashboard and Landing dev servers concurrently using `concurrently`. |
| `npm run supabase:gen` | Generates TypeScript database types from Supabase project into `dashboard/src/types/supabase.ts`. |
| `npm run build:dashboard:cap` | Compiles Vite build for native Capacitor container. |
| `npm run cap:sync:dashboard` | Copies Vite build artifacts into native Android/iOS folders. |
| `npm run cap:open:android` | Opens native Android Studio project. |
| `npm run cap:open:ios` | Opens native Xcode project. |
