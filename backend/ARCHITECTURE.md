# FGO Backend Architecture Plan

> **Platform:** FGO — AI-Powered Culinary Map Platform  
> **Architecture Style:** Modular Architecture (NestJS Modular Monolith)  
> **Runtime & Framework:** NestJS `^12.0.1` (ESM / NodeNext), TypeScript `^6.0.2`, Express  
> **Reference Specs:** [OVERVIEW.md](../docs/OVERVIEW.md), [FEATURES.md](../docs/FEATURES.md), [API_DESIGN.md](../docs/API_DESIGN.md)

---

## 1. Architectural Principles & Goals

1. **Cohesive Modular Architecture:** Organize the backend as a single-deployable NestJS modular monolith divided into strictly encapsulated domain modules aligned with `FE01`–`FE07` in [FEATURES.md](../docs/FEATURES.md). Each feature domain owns its controllers, services, DTOs, and persistence layer without microservice complexity or distributed-system overhead.
2. **NestJS-First Ecosystem:** Prioritize official `@nestjs/*` libraries and built-in NestJS primitives (`Module`, `Guard`, `Pipe`, `Interceptor`, `ExceptionFilter`) before introducing third-party abstractions.
3. **Strict Encapsulation & Unidirectional Dependencies:**
   - A module never imports another module's repositories, ORM entities, or internal helpers directly.
   - Cross-module reads/writes go through explicitly exported `@Injectable()` services or asynchronous domain events (`@nestjs/event-emitter`).
4. **API Contract Consistency:** Enforce the global `/api/v1` REST prefix, `/ws` Socket.IO namespace, RBAC roles (`PUBLIC`, `CUSTOMER`, `VENDOR`, `ADMIN`), and standard success/error JSON envelopes defined in [API_DESIGN.md](../docs/API_DESIGN.md).

---

## 2. Official NestJS & Ecosystem Technology Stack

### 2.1 Official NestJS Packages (Prioritized)

| Package | Purpose | Notes |
| :--- | :--- | :--- |
| `@nestjs/core`, `@nestjs/common`, `@nestjs/platform-express` | Core DI container, HTTP lifecycle, guards/pipes/interceptors | Already installed |
| `@nestjs/config` | Typed environment configuration & schema validation | Load `.env` with Joi/Zod validation |
| `@nestjs/jwt`, `@nestjs/passport` | JWT access/refresh token issuance & Passport strategies | Paired with `passport` & `passport-jwt` |
| `@nestjs/throttler` | Global & endpoint-specific rate limiting | Stricter limits on `/auth/*` and `/ai/*` (`429`) |
| `@nestjs/typeorm` | PostgreSQL (+ PostGIS) ORM integration | Primary relational & geospatial store |
| `@nestjs/mongoose` | MongoDB ODM integration | AI chat sessions/messages & flexible event logs |
| `@nestjs/cache-manager` | Unified caching layer (backed by Redis) | Hot map markers, nearby queries, store details |
| `@nestjs/websockets`, `@nestjs/platform-socket.io` | Real-time Socket.IO gateway (`/ws`) | Live GPS streaming for mobile food vendors |
| `@nestjs/event-emitter` | Decoupled in-process domain events | Rating aggregation, cache invalidation, audit trails |
| `@nestjs/schedule` | Cron & interval jobs | Sync `isCurrentlyOpen`, expire stale mobile GPS |
| `@nestjs/axios` | Observable/Promise HTTP client (`HttpModule`) | External AI/LLM & routing/directions APIs |
| `@nestjs/swagger` | OpenAPI 3 documentation & schema generation | Derived directly from DTO decorators |
| `@nestjs/mapped-types` | DTO composition (`PartialType`, `PickType`, `OmitType`) | Shared Create/Update DTOs without duplication |
| `@nestjs/terminus` | Liveness & readiness health checks | Probes PostgreSQL, MongoDB, Redis |

### 2.2 Supporting Runtime & Tooling (Aligned with `package.json`)

- **Validation & Serialization:** `class-validator` + `class-transformer` (via NestJS built-in `ValidationPipe`)
- **Security:** `bcrypt` (password & refresh token hashing), `helmet`
- **Testing:** `vitest`, `@nestjs/testing`, `supertest` (already configured in `vitest.config.ts` & `vitest.config.e2e.ts`)
- **Code Quality:** `oxlint`, `prettier` (already configured)

---

## 3. Directory Structure (`backend/src/`)

```text
backend/
├── src/
│   ├── main.ts                          # Bootstrap, /api/v1 prefix, global pipes/filters/interceptors, Swagger
│   ├── app.module.ts                    # Root module wiring CoreModule, SharedModule, and Domain Modules
│   │
│   ├── core/                            # Global singleton infrastructure & cross-cutting NestJS primitives
│   │   ├── core.module.ts
│   │   ├── config/                      # @nestjs/config typed namespaces (app, db, jwt, redis, ai, map)
│   │   ├── database/                    # TypeOrmModule (PostgreSQL) & MongooseModule (MongoDB) setup
│   │   ├── cache/                       # @nestjs/cache-manager + Redis configuration
│   │   ├── decorators/                  # @Public(), @Roles(), @CurrentUser(), @ResponseMessage()
│   │   ├── filters/                     # Global AllExceptionsFilter -> standard API_DESIGN error envelope
│   │   ├── guards/                      # JwtAuthGuard, RolesGuard, OptionalJwtAuthGuard
│   │   ├── interceptors/                # TransformResponseInterceptor -> standard success/paginated envelope
│   │   ├── pipes/                       # Global ValidationPipe config & custom geo/ID pipes
│   │   └── health/                      # @nestjs/terminus HealthController (/api/v1/health)
│   │
│   ├── shared/                          # Reusable non-global building blocks imported per module
│   │   ├── constants/                   # Role enum, StoreType enum, ErrorCode enum, EventNames
│   │   ├── dto/                         # PaginationQueryDto, PaginatedResult<T>, CoordinatesDto
│   │   ├── entities/                    # BaseTimestampEntity (id, createdAt, updatedAt, deletedAt)
│   │   └── utils/                       # Geo distance helpers, slug/shareCode generators
│   │
│   └── modules/                         # Domain Feature Modules (FE01–FE07)
│       └── <module>/                    # Self-contained domain module
│           ├── <module>.module.ts       # Module wiring (controllers, providers, imports, exports)
│           ├── <module>.controller.ts   # HTTP routes, Swagger decorators, @Roles() metadata
│           ├── <module>.service.ts      # Business logic, transactions, domain events
│           ├── <module>.repository.ts   # Optional: complex PostGIS / aggregation queries
│           ├── <module>.gateway.ts      # Optional: Socket.IO gateway (for real-time modules)
│           ├── dto/                     # Request/Query DTOs (PartialType/PickType/OmitType)
│           ├── entities/                # TypeORM entities or Mongoose schemas
│           ├── guards/                  # Optional: resource ownership / policy guards
│           ├── events/                  # Optional: domain event payloads & listeners
│           └── __tests__/               # Unit tests (*.spec.ts)
└── test/
    ├── unit/                            # Shared/cross-module unit specs
    └── e2e/                             # End-to-end specs (*.e2e-spec.ts) via vitest.config.e2e.ts
```

---

## 4. Standard Module Anatomy & Boundary Rules

Every folder under `src/modules/<module>/` follows the uniform structure shown above so any domain can be navigated and extended consistently:

```text
modules/<module>/
├── <module>.module.ts
├── <module>.controller.ts
├── <module>.service.ts
├── <module>.repository.ts *(optional)*
├── dto/
│   ├── create-<resource>.dto.ts
│   ├── update-<resource>.dto.ts         # Uses PartialType(Create<Resource>Dto) from @nestjs/mapped-types
│   └── query-<resources>.dto.ts         # Extends PaginationQueryDto
├── entities/
│   └── <resource>.entity.ts             # TypeORM entity (or schemas/<resource>.schema.ts for MongoDB)
├── guards/
│   └── <resource>-owner.guard.ts        # Verifies resource ownership against currentUser.id
├── events/
│   └── <module>-domain.event.ts
└── __tests__/
    └── <module>.service.spec.ts
```

### Module Responsibility & Boundary Rules

1. **Controllers stay thin:** Parse input via DTOs + Pipes, enforce `@Roles()` / ownership Guards, delegate to a single Service method, and return plain data (wrapped automatically by `TransformResponseInterceptor`).
2. **Services own business rules:** Enforce domain invariants, manage database transactions (`DataSource.transaction`), and emit in-process domain events via `EventEmitter2`.
3. **Cross-Module Interaction Rules:**
   - **Exported Service Facades:** When Module A needs data or validation from Module B, Module A imports `BModule` and calls `BService`'s exported methods—never `B`'s TypeORM repository or Mongoose model directly.
   - **No Circular Dependencies:** Dependencies remain acyclic (`Controller -> Service -> Repository`); shared cross-cutting primitives live in `core/` or `shared/`.
   - **Event-Driven Side Effects:** Asynchronous or secondary side effects across domains (e.g., recalculating aggregate ratings, invalidating viewport caches, recording activity stats) use `@nestjs/event-emitter` (`@OnEvent(...)`) to keep modules loosely coupled within the monolith.

---

## 5. Cross-Cutting Request & WebSocket Flows

### 5.1 HTTP Request Lifecycle (`/api/v1/*`)

```text
Incoming HTTP Request
  │
  ▼
[ThrottlerGuard] ─────────► 429 RATE_LIMIT_EXCEEDED
  │
  ▼
[JwtAuthGuard] ───────────► Checks @Public(); verifies Bearer JWT ──► 401 UNAUTHORIZED
  │
  ▼
[RolesGuard] ─────────────► Checks @Roles(CUSTOMER | VENDOR | ADMIN) ► 403 FORBIDDEN
  │
  ▼
[Global ValidationPipe] ──► class-validator + whitelist + transform ──► 400 VALIDATION_ERROR
  │
  ▼
[Controller -> Service] ──► Business logic, transactions, EventEmitter2
  │
  ▼
[TransformResponseInterceptor]
  ├─► Wraps output into { success: true, message, data, meta?, timestamp }
  └─► On error: [AllExceptionsFilter] -> { success: false, statusCode, error: { code, message, details }, path, timestamp }
```

### 5.2 Real-Time Mobile Vendor Tracking (`/ws`)

Implemented in `MapGateway` (`@WebSocketGateway({ namespace: '/ws', cors: ... })` using `@nestjs/platform-socket.io`):

1. **Handshake Authentication:** Extracts JWT from `client.handshake.auth.token`; attaches user context (public subscribers are permitted for `map:subscribe`; `VENDOR` role is required for `vendor:location:update`).
2. **Viewport Room Subscriptions (`map:subscribe`):** Clients subscribe to spatial grid/bounding-box rooms (or geohash tiles) to avoid broadcasting all updates globally.
3. **Vendor GPS Updates (`vendor:location:update`):**
   - Validates store ownership and coordinates.
   - Updates latest coordinates in Redis (fast spatial cache) and throttles/persists PostgreSQL PostGIS position writes.
   - Broadcasts `store:location:changed` and `store:status:changed` to matching viewport subscribers.

---

## 6. Data Storage Strategy

Aligned with [FEATURES.md](../docs/FEATURES.md) §4 (adapted for a unified NestJS modular monolith without external message-broker microservices):

| Store | Technology | Owned Data |
| :--- | :--- | :--- |
| **PostgreSQL + PostGIS** | `@nestjs/typeorm` | Users, VendorUpgradeRequests, Stores (`GEOGRAPHY(Point, 4326)`), MenuCategories, MenuItems, OpeningHours, Reviews, ReviewReplies, Favorites, FoodTours, TourStops |
| **MongoDB** | `@nestjs/mongoose` | AI chat sessions (`cht_*`), conversation message history, AI prompt/response metadata & audit logs |
| **Redis** | `@nestjs/cache-manager` | Refresh token blacklist/allowlist, OTP codes, viewport map markers cache, live mobile vendor coordinates, Throttler distributed storage |

---

## 7. Implementation Conventions (Repo-Specific)

1. **ESM Module Resolution:** `package.json` uses `"type": "module"` and `tsconfig.json` uses `"module": "nodenext"`. All relative TypeScript imports **must** include the `.js` extension (e.g., `import { StoresService } from './stores.service.js';`).
2. **DTO Reuse:** Use `PartialType`, `PickType`, and `OmitType` from `@nestjs/mapped-types` (and `@nestjs/swagger`) to avoid duplicating validation rules.
3. **Configuration Safety:** Never access `process.env` directly inside domain services; inject typed `ConfigService` or registered `ConfigType<typeof ...>` tokens from `@nestjs/config`.
4. **Testing Targets (from `FEATURES.md`):**
   - **Unit Tests (`vitest run`):** `≥ 80%` coverage on services, guards, pipes, and domain helpers using `@nestjs/testing` with mocked repositories.
   - **Integration / E2E Tests (`vitest run --config ./vitest.config.e2e.ts`):** `≥ 90%` coverage across Auth, Store/Menu, Map/GPS, Reviews/Favorites, Food Tours, AI, and Admin endpoints using `supertest`.
5. **Linting & Formatting:** Run `oxlint src/ test/` and Prettier formatting before every commit.
