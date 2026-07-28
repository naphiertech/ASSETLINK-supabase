# Deployment & CI/CD Packaging Guide — AssetLink

This document outlines compilation commands, hosting target setups, production build workflows, and Capacitor mobile app packaging procedures.

---

## 1. Build Artifact Commands

From the monorepo root directory:

```bash
# Build Dashboard SPA (Output: dashboard/dist/)
npm run build --prefix dashboard

# Build Landing Page (Output: landing/.next/)
npx pnpm --dir landing build

# Generate & Sync Supabase TypeScript Types
npm run supabase:gen
```

---

## 2. Web Hosting Targets

### 2.1 Dashboard SPA (Vercel / Netlify / Cloudflare Pages)
- **Framework Preset**: Vite
- **Root Directory**: `dashboard`
- **Build Command**: `npm run build`
- **Output Directory**: `dist`
- **Single Page Application Routing**: Ensure SPA fallback rewrites are enabled (`vercel.json` included in `dashboard/` with `rewrites: [{ "source": "/(.*)", "destination": "/index.html" }]`).

### 2.2 Landing Page (Vercel / Next.js Hosting)
- **Framework Preset**: Next.js
- **Root Directory**: `landing`
- **Build Command**: `pnpm build`
- **Output Directory**: `.next`

---

## 3. Native Mobile Packaging (Capacitor)

### 3.1 Prerequisites
- **Android**: Android Studio with Android SDK 34+, Gradle 8+.
- **iOS**: Xcode 15+ on macOS with Apple Developer provisioning profiles.

### 3.2 Mobile Sync & Build Workflow

1. **Compile Dashboard Web Bundle**:
   ```bash
   npm run build:dashboard:cap
   ```
2. **Synchronize Web Assets to Native Containers**:
   ```bash
   npm run cap:sync:dashboard
   ```
3. **Open Native IDEs**:
   - **Android**:
     ```bash
     npm run cap:open:android
     ```
     *Compiles `.apk` / `.aab` for Google Play Store.*
   - **iOS**:
     ```bash
     npm run cap:open:ios
     ```
     *Compiles `.ipa` archive for Apple App Store & TestFlight.*

---

## 4. Environment Check Before Release

- [ ] Supabase Cloud environment variables verified (`VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`).
- [ ] Database migrations applied on production Postgres cluster.
- [ ] Capacitor `androidScheme` configured to `https`.
- [ ] TypeScript type checks pass (`npm run typecheck`).
