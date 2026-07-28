# Folder Structure & Directory Map — AssetLink

This document outlines the organization of files, directories, submodules, and build outputs in the AssetLink monorepo.

---

## 1. Monorepo Root Layout

```
ASSETLINK-supabase/
├── .agents/                 # Workspace DOX & custom agent skills
├── .vscode/                 # VS Code workspace settings & extensions
├── docs/                    # Technical documentation suite
├── dashboard/               # Operational SPA & Capacitor mobile app
├── landing/                 # Public Next.js landing website
├── supabase/                # Supabase local environment & migrations
├── AGENTS.md                # Top-level DOX contract
├── README.md                # Monorepo overview & quickstart
├── CHANGELOG.md             # Version history
├── package.json             # Root monorepo workspace configuration
├── package-lock.json        # NPM lockfile
├── pnpm-lock.yaml           # PNPM lockfile
├── pnpm-workspace.yaml      # Monorepo package workspace manifest
└── tsconfig.json            # Root TypeScript compiler settings
```

---

## 2. Dashboard Application (`dashboard/`)

```
dashboard/
├── android/                 # Capacitor Android native project (Gradle)
├── ios/                     # Capacitor iOS native project (Xcode)
├── public/                  # Static web assets (icons, images, logos)
├── src/                     # React application source code
│   ├── components/          # Reusable UI components & layouts
│   │   ├── ui/              # Radix UI primitives & styled components
│   │   ├── AuthLoading.jsx  # Loading state during auth check
│   │   ├── DashboardLoading.jsx # Full-screen dashboard loading skeleton
│   │   ├── Layout.jsx       # App sidebar & header layout wrapper
│   │   ├── NotificationCenter.jsx # In-app notification popover
│   │   ├── StatsCard.jsx    # Metric display card component
│   │   ├── StatusBadge.jsx  # Status indicator badge (Pending, In Progress, etc.)
│   │   └── ThemeToggle.jsx  # Dark/light mode switcher button
│   ├── hooks/               # Custom React hooks (e.g., use-mobile.jsx)
│   ├── lib/                 # Core utilities & context providers
│   │   ├── AuthContext.jsx  # Supabase authentication provider & hooks
│   │   ├── PageNotFound.jsx # 404 error boundary page
│   │   ├── notifications.js # Email dispatch (Resend API) & templates
│   │   ├── slaUtils.js      # Service Level Agreement calculation logic
│   │   └── supabase.js      # Supabase client instantiation
│   ├── pages/               # Route pages organized by access role
│   │   ├── admin/           # Assets inventory & analytics
│   │   │   ├── Analytics.jsx
│   │   │   └── Assets.jsx
│   │   ├── auth/            # Authentication & onboarding routes
│   │   │   ├── Login.jsx
│   │   │   ├── Register.jsx
│   │   │   ├── ResetPassword.jsx
│   │   │   └── RoleSelection.jsx
│   │   ├── maintenance/     # Technician dashboards & tasks
│   │   │   ├── Dashboard.jsx
│   │   │   ├── MaintenanceCalendar.jsx
│   │   │   └── Tasks.jsx
│   │   ├── principal/       # Principal triage & user approvals
│   │   │   ├── Dashboard.jsx
│   │   │   ├── RepairRequests.jsx
│   │   │   └── UserApprovals.jsx
│   │   ├── public/          # Public QR scan pages
│   │   │   ├── AssetPublic.jsx
│   │   │   └── RepairReportPublic.jsx
│   │   ├── shared/          # Common authenticated pages
│   │   │   ├── AssetHistory.jsx
│   │   │   └── Profile.jsx
│   │   └── teacher/         # Teacher reporting & verification pages
│   │       ├── Dashboard.jsx
│   │       ├── RepairRequests.jsx
│   │       └── ReportDamage.jsx
│   ├── types/               # TypeScript definitions
│   │   └── supabase.ts      # Generated Supabase database types
│   ├── App.jsx              # Main App wrapper & Router initialization
│   ├── AuthenticatedApp.jsx # Auth guards & role-based routing table
│   ├── index.css            # Global CSS & Tailwind imports
│   └── main.jsx             # React DOM entry mount point
├── .env                     # Local environment variables
├── AGENTS.md                # Dashboard DOX contract
├── capacitor.config.json    # Capacitor native mobile runtime configuration
├── components.json          # Shadcn UI CLI configuration
├── index.html               # Vite HTML template
├── package.json             # Dashboard dependencies & scripts
├── tailwind.config.js       # Tailwind CSS theme configuration
└── vite.config.js           # Vite bundler & path alias configuration
```

---

## 3. Landing Page Website (`landing/`)

```
landing/
├── app/                     # Next.js App Router root
│   ├── globals.css          # Global Tailwind styles & fonts
│   ├── layout.tsx           # Root layout wrapper
│   ├── loading.tsx          # Page suspension boundary
│   └── page.tsx             # Main public landing page
├── components/              # Next.js component library
│   ├── landing/             # Promotional sections
│   │   ├── analytics-preview.tsx
│   │   ├── comparison-section.tsx
│   │   ├── cta-section.tsx
│   │   ├── faq-section.tsx
│   │   ├── hero.tsx
│   │   ├── how-it-works.tsx
│   │   ├── methodology-section.tsx
│   │   ├── phone-screens.tsx
│   │   ├── qr-phone-mock.tsx
│   │   ├── role-preview.tsx
│   │   ├── sdg-section.tsx
│   │   ├── site-footer.tsx
│   │   └── site-nav.tsx
│   ├── ui/                  # Shared primitive UI components
│   └── theme-provider.tsx   # Next Themes provider wrapper
├── hooks/                   # Custom Next.js hooks
├── lib/                     # Utilities & Supabase client
│   ├── supabase.ts          # Supabase client instance
│   ├── supabase-types.ts    # Synced database types
│   └── utils.ts             # Tailwind classnames merger (`cn`)
├── public/                  # Public assets (images, logos, SVG)
├── AGENTS.md                # Landing page DOX contract
├── next.config.mjs          # Next.js configuration
├── package.json             # Landing dependencies & scripts
└── tsconfig.json            # TypeScript configuration
```

---

## 4. Key Directory Responsibility Matrix

| Path | Primary Ownership | Access Scope |
| :--- | :--- | :--- |
| `landing/` | Public Marketing / Web Team | Public / Unauthenticated |
| `dashboard/src/pages/auth/` | Authentication Engineer | Unauthenticated Users |
| `dashboard/src/pages/teacher/` | Frontend App Engineer | Authenticated `teacher` Role |
| `dashboard/src/pages/principal/` | Frontend App Engineer | Authenticated `principal` & `admin` Roles |
| `dashboard/src/pages/maintenance/` | Frontend App Engineer | Authenticated `maintenance` Role |
| `dashboard/src/pages/admin/` | System Admin Engineer | Authenticated `admin` & `principal` Roles |
| `dashboard/android` & `ios` | Mobile Packaging Engineer | Native Builds Only |
