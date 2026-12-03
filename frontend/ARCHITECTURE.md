# FGO Frontend Architecture Plan

> **Platform:** FGO — AI-Powered Culinary Map Platform  
> **Architecture Style:** Feature-Based Architecture + Atomic Design  
> **Framework & Runtime:** Next.js `16.4.6` (App Router, Turbopack, React Compiler), React `19.3.0`, TypeScript `^5`, Tailwind CSS `4.3.3`  
> **Reference Specs:** [OVERVIEW.md](../docs/OVERVIEW.md), [FEATURES.md](../docs/FEATURES.md), [API_DESIGN.md](../docs/API_DESIGN.md)

---

## 1. Architectural Principles & Goals

1. **Feature-Based Vertical Slices:** Organize business logic, API calls, TanStack Query hooks, validation schemas, and domain-specific components by product feature (`FE01`–`FE07`) under `src/features/`. Each feature is self-contained and easy for team members to own independently.
2. **Atomic Design for Reusable UI:** Maintain a strict, domain-agnostic UI hierarchy under `src/components/` (`atoms` -> `molecules` -> `organisms` -> `templates`) so visual primitives stay consistent across Customer, Vendor, and Admin views.
3. **Clear Server vs. Client Boundary (Next.js 16):**
   - **App Router (`src/app/`)** acts purely as the routing and **Pages** layer: metadata, route-level layouts, auth/role guards, and Server Component shells.
   - **Client Components** power interactive workflows (live map, TanStack Query data fetching, Axios authenticated requests, Socket.IO real-time vendor tracking, forms).
4. **Single Source of Truth for State:**
   - **Server State:** Managed exclusively by **TanStack Query** (`@tanstack/react-query`) over a centralized **Axios** client.
   - **Real-Time State:** WebSocket (`socket.io-client`) events patch TanStack Query caches directly rather than duplicating server entities in global stores.
   - **Client/UI State:** Kept minimal in lightweight Zustand stores (session user/tokens, map viewport/filter UI state, AI chat drawer state).

---

## 2. Core Library Stack

| Layer | Library | Responsibility |
| :--- | :--- | :--- |
| **Framework & Styling** | `next` (`16.4.6`), `react` (`19.3.0`), `tailwindcss` (`4.3.3`) | App Router, `cacheComponents`, `partialPrefetching`, `reactCompiler`, utility styling |
| **HTTP Client** | `axios` | Singleton API client, Bearer token injection, single-flight 401 token refresh, normalized API envelopes & errors |
| **Server State & Caching** | `@tanstack/react-query`, `@tanstack/react-query-devtools` | Query caching, pagination, optimistic updates (favorites/reviews), background refetching, invalidation |
| **Tables & Lists** | `@tanstack/react-table` | Headless sorting, filtering, and pagination for Vendor (`FE02`/`FE07`) and Admin (`FE06`) management tables |
| **Forms & Validation** | `@tanstack/react-form`, `zod` | Type-safe form state paired with Zod schemas matching backend DTO rules |
| **Real-Time Transport** | `socket.io-client` | Connects to `/ws` namespace for live mobile vendor GPS (`store:location:changed`, `store:status:changed`) |
| **Client UI State** | `zustand` | Minimal client-only state (auth session metadata, active map bounds/filters, drawer visibility) |
| **Maps & Charts** | `mapbox-gl` or `leaflet` / `react-leaflet`, `recharts`, `lucide-react` | Interactive map markers/polylines (`FE03`), analytics charts (`FE07`), consistent SVG icons |
| **Code Quality** | `@biomejs/biome` (`2.4.2`) | Linting and formatting (`biome check`, `biome format --write`) |

---

## 3. Directory Structure (`frontend/src/`)

```text
frontend/
└── src/
    ├── app/                             # Next.js App Router (Routing & Atomic "Pages" layer ONLY)
    │   ├── layout.tsx                   # Root HTML, fonts, and AppProviders (QueryClient, Auth, Toast)
    │   ├── providers.tsx                # "use client" providers wrapper
    │   ├── globals.css                  # Tailwind v4 theme tokens & global styles
    │   ├── (public)/                    # Public discovery routes (map, store detail, shared food tour)
    │   ├── (auth)/                      # Guest-only auth routes
    │   ├── (customer)/                  # Protected CUSTOMER+ routes
    │   ├── (vendor)/                    # Protected VENDOR routes
    │   └── (admin)/                     # Protected ADMIN routes
    │
    ├── components/                      # Atomic Design System (100% Domain-Agnostic UI)
    │   ├── atoms/                       # Indivisible primitives: Button, Input, Badge, Avatar, Spinner, Tag, RatingStar
    │   ├── molecules/                   # Small functional groups: FormField, SearchBar, Pagination, EmptyState, PriceTag
    │   ├── organisms/                   # Complex reusable blocks: Header, Sidebar, DataTable (@tanstack/react-table), Modal
    │   └── templates/                   # Page layout skeletons: MapExplorerTemplate, DashboardTemplate, AuthTemplate
    │
    ├── features/                        # Feature-Based Vertical Slices (FE01–FE07)
    │   └── <feature>/                   # Self-contained domain feature
    │       ├── services/                # Backend API calls via Axios
    │       │   └── <feature>.service.ts
    │       ├── types/                   # Feature-specific TypeScript types & DTOs
    │       │   └── <feature>.type.ts
    │       ├── constants/               # Feature constants (API endpoint paths, etc.)
    │       │   └── <feature>.api.ts
    │       ├── hooks/                   # TanStack Query hooks & query key factory
    │       │   ├── <feature>.key.ts
    │       │   └── use-<feature>.ts
    │       ├── schemas/                 # Zod validation schemas for forms/inputs
    │       │   └── <feature>.schema.ts
    │       ├── components/              # Feature-specific UI composed from shared Atomic components
    │       ├── utils/                   # Pure feature helpers / DTO-to-UI mappers
    │       │   └── <feature>.util.ts
    │       └── stores/                  # Optional: feature-scoped Zustand UI state
    │           └── <feature>.store.ts
    │
    ├── lib/                             # Shared Infrastructure & Configuration
    │   ├── api/
    │   │   ├── axios-client.ts          # Configured Axios instance + auth & refresh interceptors
    │   │   ├── query-client.ts          # TanStack QueryClient defaults (staleTime, retry, error handling)
    │   │   └── api-types.ts             # ApiResponse<T>, PaginatedResponse<T>, ApiError matching API_DESIGN.md
    │   ├── ws/
    │   │   └── socket-client.ts         # Managed Socket.IO client for /ws
    │   └── utils/                       # Formatters (VND currency, distance, relative time), cn() class helper
    │
    ├── stores/                          # Minimal App-Wide Client Stores (Zustand)
    │   └── auth.store.ts                # Current user profile, accessToken, role helpers
    │
    └── types/                           # Shared Global Enums & Contracts
        └── domain.types.ts              # UserRole, StoreType, DayOfWeek, TransportMode
```

---

## 4. Feature Slice Anatomy & Dependency Rules

### 4.1 Internal Structure of `src/features/<feature>/`

Every feature folder follows a predictable structure:

```text
features/<feature>/
├── services/
│   └── <feature>.service.ts             # Pure async Axios calls using constants/<feature>.api.ts
├── types/
│   └── <feature>.type.ts                # Feature-specific TypeScript interfaces & DTO types
├── constants/
│   └── <feature>.api.ts                 # API endpoint constants and feature-level keys
├── hooks/
│   ├── <feature>.key.ts                 # TanStack Query key factory
│   └── use-<feature>.ts                 # useQuery / useMutation hooks consuming services & keys
├── schemas/
│   └── <feature>.schema.ts              # Zod validation schemas for @tanstack/react-form
├── components/
│   └── <FeatureComponent>.tsx           # Domain-bound UI composed from src/components/{atoms,molecules,organisms}
├── utils/
│   └── <feature>.util.ts                # Pure data mappers and feature-scoped helpers
└── stores/ *(optional)*
    └── <feature>.store.ts               # Zustand store for complex feature-local client/UI state
```

### 4.2 Strict Dependency Rules

```text
src/app/* (Pages)
   ├──► src/features/<feature>/*
   └──► src/components/templates/*

src/features/<feature>/*
   ├──► src/components/{atoms,molecules,organisms}/*
   ├──► src/lib/*, src/stores/*, src/types/*
   └──► (Avoid deep cross-feature coupling; compose multiple features at the Page level)

src/components/templates  ──► organisms ──► molecules ──► atoms
   └── (NEVER imports from src/features/* or calls Axios/TanStack Query directly)
```

---

## 5. Data Layer: Axios + TanStack Query + WebSocket Integration

### 5.1 Axios Client (`src/lib/api/axios-client.ts`)

1. **Base Configuration:** `baseURL: process.env.NEXT_PUBLIC_API_URL` (e.g., `http://localhost:3000/api/v1`), JSON headers, sensible timeout (higher timeout instance or per-request override for `/ai/*` endpoints).
2. **Request Interceptor:** Reads the current `accessToken` from `auth.store` and attaches `Authorization: Bearer <token>`.
3. **Response & Single-Flight Refresh Interceptor:**
   - Unwraps `API_DESIGN.md` success envelopes (`{ success: true, data, meta }`) cleanly for feature services.
   - On `401 UNAUTHORIZED` (excluding `/auth/login` and `/auth/refresh`), queues concurrent failed requests behind a single `POST /auth/refresh` promise, updates tokens, retries queued requests, or clears session and redirects to `/login` on refresh failure.
   - Normalizes backend error envelopes (`{ statusCode, error: { code, message, details } }`) into a typed `ApiClientError` for consistent UI/form error display.

### 5.2 TanStack Query Conventions (`src/features/*/hooks/`)

1. **Query Key Factories (`<feature>.key.ts`):** Every feature defines deterministic keys so invalidation is surgical:
   ```ts
   export const featureKeys = {
     all: ['<feature>'] as const,
     lists: () => [...featureKeys.all, 'list'] as const,
     list: (filters: FeatureFilterParams) => [...featureKeys.lists(), filters] as const,
     details: () => [...featureKeys.all, 'detail'] as const,
     detail: (id: string) => [...featureKeys.details(), id] as const,
   };
   ```
2. **Optimistic Updates:** Used for instant UX on `FE04` actions (`Add/Remove Favorite Store`), rolling back automatically on mutation error.
3. **Granular Stale Times:**
   - Static/semi-static data (Store details, menus, opening hours): `staleTime: 60_000`–`300_000`.
   - Geospatial/discovery queries: `staleTime: 15_000` + `placeholderData: keepPreviousData` during map pan/zoom.

### 5.3 Real-Time WebSocket -> Query Cache Sync (`/ws`)

For `FE03` live mobile vendor tracking:
- A dedicated hook inside `features/<feature>/hooks/` connects to `/ws` via `socket-client.ts` and emits `map:subscribe` when the viewport stabilizes.
- Incoming `store:location:changed` and `store:status:changed` events update TanStack Query's marker and store detail caches via `queryClient.setQueriesData(...)`, giving smooth live pin movement without triggering redundant HTTP refetches.

---

## 6. Routing, Auth Protection & Next.js 16 Alignment

1. **Next.js 16 Config Awareness (`next.config.ts`):**
   - `reactCompiler: true` is enabled: write clean, side-effect-free render logic and avoid manual `useMemo`/`useCallback` micro-optimizations unless profiling shows a need.
   - `cacheComponents: true` & `partialPrefetching: true`: Keep interactive client boundaries (`"use client"`) pushed down to feature components/templates while keeping `src/app/**/page.tsx` lightweight and Wrapped in `<Suspense>` where dynamic data/params are read.
2. **Role-Based Route Protection:**
   - Edge/Proxy session check for protected route groups (`(customer)`, `(vendor)`, `(admin)`) combined with client-side role guards verifying `PUBLIC` / `CUSTOMER` / `VENDOR` / `ADMIN` permissions.
3. **Code Quality & Tooling:**
   - Use `@/*` path alias (`./src/*` configured in `tsconfig.json`).
   - Run `npm run lint` (`biome check`) and `npm run format` (`biome format --write`) before commits.
