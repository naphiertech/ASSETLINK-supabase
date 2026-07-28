# Configuration Reference — AssetLink

This document describes all build, compiler, bundler, and platform configuration files in the AssetLink codebase.

---

## 1. Dashboard Build Configuration (`dashboard/vite.config.js`)

Configures Vite for bundling the React single-page application:

```javascript
import path from 'path'
import react from '@vitejs/plugin-react'
import { defineConfig } from 'vite'

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
  build: {
    outDir: 'dist',
    sourcemap: false,
    emptyOutDir: true,
  },
  server: {
    port: 5173,
    host: true,
  },
})
```

- **Path Alias**: `@/` maps directly to `dashboard/src/`.
- **Output Directory**: Compiles static web bundle to `dashboard/dist/`.

---

## 2. Native Mobile Packaging Config (`dashboard/capacitor.config.json`)

Defines Capacitor native app runtime parameters:

```json
{
  "appId": "com.assetlink.app",
  "appName": "AssetLink",
  "webDir": "dist",
  "bundledWebRuntime": false,
  "server": {
    "androidScheme": "https"
  }
}
```

- **`appId`**: Unique reverse-DNS identifier (`com.assetlink.app`).
- **`webDir`**: Points to Vite build target (`dist`).
- **`androidScheme`**: Enforces HTTPS scheme inside WebView containers to prevent CORS restrictions.

---

## 3. Landing Website Configuration (`landing/next.config.mjs`)

Configures Next.js compilation parameters:

```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
  reactStrictMode: true,
  images: {
    remotePatterns: [
      {
        protocol: 'https',
        hostname: '**',
      },
    ],
  },
};

export default nextConfig;
```

---

## 4. Tailwind CSS Configuration (`dashboard/tailwind.config.js` & `landing/tailwind.config.ts`)

Configures color tokens, dark mode strategies, font families, and container keyframes:

- **Dark Mode Strategy**: `darkMode: ["class"]`.
- **Custom Theme Colors**: Extends CSS variables (`hsl(var(--background))`, `hsl(var(--primary))`, etc.).
- **Font Stack**: Includes Serif (`font-serif`) and Sans-serif (`font-sans`) typography.

---

## 5. TypeScript Compiler Config (`tsconfig.json`)

Root and workspace `tsconfig.json` configurations enforce strict type checking, React JSX transformation (`jsx: "react-jsx"`), module resolution (`moduleResolution: "bundler"`), and alias paths.
