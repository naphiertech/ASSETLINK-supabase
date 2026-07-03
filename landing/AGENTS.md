# Landing Page Agent Guide (DOX Contract)

## Purpose
The `landing/` directory contains the public-facing promotional website for AssetLink. It outlines the project's purpose, details its features, and redirects authorized users to the internal dashboard.

## Ownership
- Owned by the public web development and marketing design team.

## Local Contracts
- **Framework**: Built with Next.js (App Router) and TypeScript.
- **Styling & Animation**: Employs Tailwind CSS, Framer Motion, and Lenis (for smooth scrolling behavior).
- **Redirection**: Links users to the React Dashboard (`http://localhost:5173` or production hosting).

## Work Guidance
- **Animation Quality**: Ensure Framer Motion animation performance is smooth (60fps target). Avoid overlapping layout shifts.
- **SEO & Metadata**: Maintain proper title tags, meta descriptions, and structural tags (`<h1>`, semantic elements) for public indexation.
- **Responsive Layout**: Support screen sizes ranging from small mobile portrait modes up to ultra-wide desktop sizes.

## Verification
- **Development Server**: Run `pnpm dev` inside `landing/` to verify local pages.
- **Production Build**: Run `pnpm build` to compile the Next.js static and server assets successfully.
- **Linting**: Run ESLint configuration to verify syntax consistency.

## Child DOX Index
This directory currently has no nested child DOX boundaries.
