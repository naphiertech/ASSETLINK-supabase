# Performance Optimization Guide — AssetLink

This document describes performance strategies, rendering optimizations, state caching, and mobile resource efficiency in AssetLink.

---

## 1. Web Performance Strategies

### 1.1 Responsive Mobile thorttling & Throttled Scroll Engine
- **Lenis Smooth Scroll (`landing/components/landing/smooth-scroll.tsx`)**: Utilizes requestAnimationFrame (rAF) loops to decouple wheel events from layout reflows, ensuring high frame rate scrolling (60fps target).
- **Framer Motion Acceleration**: UI transitions use hardware-accelerated CSS properties (`transform`, `opacity`) to eliminate layout thrashing.

### 1.2 Bundle Size & Code Splitting
- **Vite Dynamic Imports**: Route components inside `AuthenticatedApp.jsx` are dynamically loaded on demand, keeping initial bundle size minimal.
- **Tree-Shakable Primitives**: Utilizes Radix UI unstyled primitives and Lucide React icon imports.

---

## 2. State & Data Layer Optimizations

### 2.1 Supabase Realtime Channel Throttling
- Real-time WebSocket channels (`supabase.channel()`) are unsubscribed during component unmount cycles to prevent memory leaks and redundant WS message handlers.

### 2.2 Cached Hydration
- Initial session check (`supabase.auth.getSession()`) sets user identity immediately before hydrations finish, preventing blank screen flashes.

---

## 3. Mobile Performance Guidelines (Capacitor)

1. **Touch Response**: Touch targets adhere to minimum 48x48px dimensions with `-webkit-tap-highlight-color: transparent`.
2. **Avoid Full Page Reloads**: All routing uses React Router 7 client-side transitions; window reloads (`window.location.reload()`) are avoided in native WebViews.
3. **Asset Compression**: PNG and WebP images are compressed to keep mobile app installation bundles below 25MB.
