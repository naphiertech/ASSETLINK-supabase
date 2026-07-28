# Dependency Directory — AssetLink

This document lists all major external packages, libraries, and frameworks utilized across the AssetLink monorepo.

---

## 1. Monorepo Root (`package.json`)

```json
{
  "name": "assetlink-supabase",
  "version": "1.0.0",
  "workspaces": [
    "landing",
    "dashboard"
  ],
  "devDependencies": {
    "concurrently": "^9.2.1"
  }
}
```

- **`concurrently`**: Runs multiple npm/pnpm scripts concurrently in a single terminal process.

---

## 2. Dashboard SPA Workspace (`dashboard/package.json`)

### Core Framework & State
- **`react`** (`^19.0.0`): User interface engine.
- **`react-dom`** (`^19.0.0`): DOM rendering engine.
- **`react-router-dom`** (`^7.2.0`): Client-side router.
- **`@supabase/supabase-js`** (`^2.49.1`): Database, Auth, Realtime SDK.

### UI & Styling
- **`@radix-ui/react-*`**: Accessible unstyled primitives (Dialog, Tabs, Dropdown Menu, Slot, Label, Tooltip, Avatar).
- **`tailwindcss`** (`^3.4.17`): Utility-first CSS framework.
- **`lucide-react`** (`^0.475.0`): Icon library.
- **`recharts`** (`^2.15.1`): Data visualization chart library.
- **`framer-motion`** (`^12.4.7`): Animation engine.
- **`next-themes`** (`^0.4.4`): Dark/light theme manager.
- **`sileo`** (`^0.2.1`): Toast notification component.

### Form Validation
- **`react-hook-form`** (`^7.54.2`): Form state management.
- **`zod`** (`^3.24.2`): Schema validation.

### Native Capacitor Mobile Plugins
- **`@capacitor/core`** (`^7.0.1`): Capacitor bridge runtime.
- **`@capacitor/android`** (`^7.0.1`): Android platform target.
- **`@capacitor/ios`** (`^7.0.1`): iOS platform target.
- **`@capacitor/camera`** (`^7.0.0`): Native camera access for scanning/photos.
- **`@capacitor/filesystem`** (`^7.0.0`): Native file system access.
- **`@capacitor/status-bar`** (`^7.0.0`): Native status bar control.
- **`@capacitor/app`** (`^7.0.0`): Native app state events.

---

## 3. Landing Website Workspace (`landing/package.json`)

- **`next`** (`15.1.7`): React SSR/SSG App Router framework.
- **`react`** (`^19.0.0`): User interface library.
- **`framer-motion`** (`^12.4.7`): Animation library.
- **`lenis`** (`^1.1.20`): Smooth scroll physics engine.
- **`lucide-react`** (`^0.475.0`): Icon set.
- **`tailwindcss`** (`^3.4.1`): CSS utility styling.
- **`clsx`** & **`tailwind-merge`**: CSS class string merger utilities.
