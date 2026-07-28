# Technical Implementation Details — AssetLink

This document describes technical implementation details, framework choices, component architectures, UI libraries, and utility modules across the AssetLink monorepo.

---

## 1. Technology Stack Breakdown

### 1.1 Dashboard Application (`dashboard/`)
- **Build Engine & Dev Server**: Vite 6.0 (`vite.config.js`)
- **UI Framework**: React 19 (`react`, `react-dom`)
- **Routing**: React Router 7 (`react-router-dom`)
- **Styling & CSS**: Tailwind CSS v3 (`tailwind.config.js`, `postcss.config.js`)
- **Primitive UI Component Library**: Radix UI (`@radix-ui/react-dialog`, `@radix-ui/react-dropdown-menu`, `@radix-ui/react-tabs`, `@radix-ui/react-slot`, etc.)
- **Icons**: Lucide React (`lucide-react`)
- **Charts & Data Visualization**: Recharts (`recharts`)
- **Toast Notifications**: Sileo (`sileo`)
- **Theme Switcher**: Next Themes (`next-themes`)
- **Animations**: Framer Motion (`framer-motion`)
- **Mobile Runtime Bridge**: Capacitor 7 (`@capacitor/core`, `@capacitor/android`, `@capacitor/ios`, `@capacitor/camera`, `@capacitor/filesystem`)

### 1.2 Landing Website (`landing/`)
- **Framework**: Next.js 15 App Router (`next.config.mjs`)
- **React Runtime**: React 19
- **Styling**: Tailwind CSS v3 (`styles/` / `globals.css`)
- **Animation & Micro-Motion**: Framer Motion (`framer-motion`)
- **Smooth Scroll Engine**: Lenis (`lenis`)
- **Utility Utilities**: `clsx` and `tailwind-merge` (`lib/utils.ts`)

---

## 2. Key Utility Modules Overview

### 2.1 Service Level Agreement Calculator (`dashboard/src/lib/slaUtils.js`)
Provides deterministic SLA deadline calculation based on triage priority levels:

- **Urgent**: 24 hours SLA window.
- **High**: 48 hours SLA window.
- **Medium**: 5 days SLA window.
- **Low**: 10 days SLA window.

Calculates remaining time, percentage completion towards deadline, and flags breach alerts (`isOverdue`).

### 2.2 In-App Notification Manager (`dashboard/src/lib/notifications.js`)
Dispatches transactional email notifications via Resend API and handles formatted HTML templates (`newReport`, `taskAssigned`, `reworkRequested`, `verificationComplete`).

### 2.3 Mobile Viewport Helper (`dashboard/src/hooks/use-mobile.jsx`)
A custom hook observing window media query break-points (`MOBILE_BREAKPOINT = 768px`) to adjust responsive drawer layouts and mobile-first navigation toggles.

---

## 3. UI Component Architecture (`dashboard/src/components/`)

- **`Layout.jsx`**: The outer application frame rendering the sidebar navigation, top header bar, theme toggle button, notification popover (`NotificationCenter.jsx`), user profile dropdown, and nested child routes (`<Outlet />`).
- **`StatusBadge.jsx`**: A reusable status tag rendering calibrated color codes (Emerald for `verified`/`completed`, Amber for `pending`, Blue for `in_progress`, Rose for `rejected`/`rework`).
- **`StatsCard.jsx`**: KPI card component with metric value, icon container, trend indicator, and comparison badge.
- **`ThemeToggle.jsx`**: Button toggling light and dark theme classes on the root HTML document element.
