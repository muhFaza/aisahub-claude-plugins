# Stack Reference: React / Frontend

**Applies when:** `package.json` with `react`, `vue`, `angular`, `next`, `nuxt`, or `svelte` dependency is detected.

These checks are **in addition to** the golden reference. They add frontend-specific requirements to existing sections.

---

## Section 2 Additions: Build, Test, and Lint Commands

**Additional required commands:**
- [ ] `dev` server command present (e.g., `pnpm dev`, `npm run dev`)
- [ ] `build` command present (production build)
- [ ] `lint` command present (eslint, biome, etc.)
- [ ] `type-check` command present (if TypeScript)
- [ ] Package manager explicitly stated (npm, pnpm, yarn, bun)
- [ ] Node.js version requirement mentioned (if specific)

---

## Section 3 Additions: Architecture Overview

**Additional requirements:**
- [ ] State management approach documented (Zustand, Redux, Context, Signals, etc.)
- [ ] Data fetching approach documented (TanStack Query, SWR, fetch, axios)
- [ ] Routing library documented (React Router, Next.js file-based, TanStack Router)
- [ ] API communication pattern documented (REST, GraphQL, tRPC)
- [ ] Real-time features documented if present (WebSocket, SSE, Firebase)

---

## Section 4 Additions: Project Structure

**Additional requirements:**
- [ ] `src/` or `app/` directory shown with component organization
- [ ] Component hierarchy explained (pages, layouts, features, shared/ui)
- [ ] Feature organization shown (by domain vs by type)
- [ ] Asset/static file location noted

---

## Section 5 Additions: Key Patterns

**Additional requirements:**
- [ ] Component patterns documented (functional, naming, file structure)
- [ ] State management patterns documented (where to put UI state vs server state)
- [ ] Data fetching patterns documented (hooks vs direct queries, cache invalidation)
- [ ] Form handling patterns documented (if complex forms exist)
- [ ] Error boundary/handling patterns documented
- [ ] Styling approach documented (Tailwind, CSS Modules, styled-components, etc.)

**If using TanStack Query or SWR:**
- [ ] Query key conventions documented
- [ ] Cache invalidation patterns documented
- [ ] Custom hooks vs raw queries preference stated

---

## Section 6 Additions: Code Style

**Additional requirements:**
- [ ] Component file naming convention specified (PascalCase.tsx, kebab-case.tsx)
- [ ] CSS/styling convention specified
- [ ] Import ordering convention specified (if enforced by eslint)

---

## Section 10 Additions: Gotchas

**Suggested frontend-specific gotchas:**
- Mobile viewport handling (never use `100vh`, use CSS var pattern)
- Keyboard behavior on mobile
- Scroll container hierarchy
- Hydration issues (if SSR)
- Bundle size considerations
- Browser compatibility requirements
