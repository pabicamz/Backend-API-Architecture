# Backend API Architecture & Engineering Standards

A reusable architectural blueprint for **Express.js**, **TypeScript**, **Prisma**, and **Zod** backend services.

---

## 1. Starter Folder Layout

```text
project-root/
├── prisma/
│   ├── migrations/                         # Auto-generated database migration history
│   ├── schema.prisma                       # Database models, enums, and composite indexes
│   └── seed.ts                             # Idempotent database seed script
│
├── requests/                               # VS Code REST Client test suites
│   └── example.http
│
├── src/
│   ├── config/
│   │   ├── constants.ts                    # App-wide SCREAMING_SNAKE_CASE constants
│   │   ├── database.ts                     # Singleton PrismaClient instance (db)
│   │   └── env.ts                          # Zod-validated environment variables
│   │
│   ├── lib/
│   │   ├── middlewares/
│   │   │   ├── auth.middleware.ts          # Authentication / API key verification
│   │   │   ├── error-handler.middleware.ts # Global AppError & Prisma error formatter
│   │   │   └── validate-request.middleware.ts # Unified body, params, and query Zod validator
│   │   └── utils/
│   │       ├── app-error.util.ts           # Custom AppError class with SCREAMING_SNAKE_CASE codes
│   │       ├── async-handler.util.ts       # Async wrapper forwarding rejections to errorHandler
│   │       └── response.util.ts            # Standardized sendSuccess & sendError JSON envelopes
│   │
│   ├── resources/                          # Strict 5-layer domain modules
│   │   └── example/
│   │       ├── example.schema.ts           # Zod validation schemas & I-prefixed interfaces
│   │       ├── example.db.ts               # Raw Prisma queries accepting DbClient
│   │       ├── example.service.ts          # Business rules, transactions, & AppError throws
│   │       ├── example.controller.ts       # Thin HTTP handlers wrapped in asyncHandler
│   │       └── example.routes.ts           # Route wiring & middleware mounting (default export)
│   │
│   ├── routes/
│   │   └── index.ts                        # Mounts resource routers under /api
│   │
│   ├── server.ts                           # Express app setup, middleware stack, & errorHandler
│   └── index.ts                            # HTTP server entry point & graceful shutdown
│
├── .env                                    # Local environment secrets (gitignored)
├── package.json                            # Dependencies & scripts (dev, build, start, db:migrate)
└── tsconfig.json                           # Strict TypeScript config with @/* -> src/* path alias
```

---

## 2. Five-Layer Request Lifecycle

Every resource follows a strict unidirectional dependency flow. Each layer has a single responsibility and must never bypass adjacent layers.

```text
Request → Route → Controller → Service → Database → Prisma
                                           ↑
                                       Schema (Zod)
```

### Layer Responsibilities & Boundaries

| Layer          | File Suffix       | Allowed                                                      | Forbidden                                                    |
| :------------- | :---------------- | :----------------------------------------------------------- | :----------------------------------------------------------- |
| **Route**      | `*.routes.ts`     | Mount auth/validation middlewares, map HTTP verbs & plural paths to controllers, `export default router` | Business logic, database calls, inline route handlers        |
| **Controller** | `*.controller.ts` | Wrap handlers in `asyncHandler`, extract `req` data, call **one** service method, return `sendSuccess` | `try/catch` blocks, business logic, Prisma imports, raw `res.json()` |
| **Service**    | `*.service.ts`    | Business rules, orchestrate `*.db.ts` functions, manage `db.$transaction`, throw `AppError` | Direct Prisma queries (`db.model.*`), Express types (`req`, `res`, `next`) |
| **Database**   | `*.db.ts`         | Raw Prisma queries, accept `db: DbClient` (`PrismaClient \| Prisma.TransactionClient`) as a parameter | Data transformations, business logic, HTTP status codes      |
| **Schema**     | `*.schema.ts`     | Zod validation schemas (`body`, `params`, `query`), export `I`-prefixed `z.infer` interfaces | Express or Prisma imports                                    |

---

## 3. Naming Conventions

| Artifact                    | Convention                                        | Examples                                                     |
| :-------------------------- | :------------------------------------------------ | :----------------------------------------------------------- |
| **Resource Folders**        | Plural `kebab-case`                               | `resources/users/`, `resources/payments/`                    |
| **Files**                   | `kebab-case` with layer suffix                    | `example.schema.ts`, `example.db.ts`, `validate-request.middleware.ts`, `response.util.ts` |
| **Functions & Variables**   | `camelCase`                                       | `getAll`, `findById`, `createRecord`                         |
| **Database Fields**         | `camelCase` (Prisma default)                      | `createdAt`, `updatedAt`, `idempotencyKey`                   |
| **Constants & Error Codes** | `SCREAMING_SNAKE_CASE`                            | `API_PREFIX`, `DEFAULT_PORT`, `NOT_FOUND`, `ALREADY_EXISTS`  |
| **Interfaces**              | `I`-prefixed `PascalCase`                         | `ICreateExampleInput`, `IListExamplesQuery`                  |
| **Classes**                 | `PascalCase` (no prefix)                          | `AppError`                                                   |
| **Exports**                 | Named everywhere; `default` only on `*.routes.ts` | `export const exampleService = ...`, `export default router` |
| **Type Imports**            | Explicit `import type`                            | `import type { Request, Response } from 'express'`           |

---

## 4. Layer Responsibilities & Boundaries — Code Samples

### Schema (`*.schema.ts`)

Defines validation rules and exports `I`-prefixed TypeScript interfaces.

```typescript
// Allowed: Zod schemas + I-prefixed inferred interfaces
import { z } from 'zod'

export const CreateExampleSchema = z.object({
  name: z.string().min(2).trim(),
  code: z.string().min(3).transform((val) => val.toUpperCase()),
})

export interface ICreateExampleInput extends z.infer<typeof CreateExampleSchema> {}

// ❌ Forbidden: Importing Express or Prisma types into a schema file
// import type { Request } from 'express'
```

### Database (`*.db.ts`)

Executes raw Prisma queries and accepts `DbClient` (`PrismaClient | Prisma.TransactionClient`).

```typescript
// Allowed: Raw Prisma queries with DbClient parameter
import type { PrismaClient, Prisma } from '@prisma/client'
import type { ICreateExampleInput } from './example.schema'

export type DbClient = PrismaClient | Prisma.TransactionClient

export const exampleDb = {
  async findByCode(code: string, db: DbClient) {
    return db.example.findUnique({ where: { code } })
  },

  async create(data: ICreateExampleInput, db: DbClient) {
    return db.example.create({ data })
  },
}

// ❌ Forbidden: Business logic, data formatting, or throwing HTTP errors
// if (existing) throw new AppError('Already exists', 409, 'ALREADY_EXISTS')
```

### Service (`*.service.ts`)

Enforces business rules, manages transactions, and throws `AppError`.

```typescript
// Allowed: Business rules, *.db.ts calls, db.$transaction, and AppError
import { db } from '@/config/database'
import { AppError } from '@/lib/utils/app-error.util'
import { exampleDb } from './example.db'
import type { ICreateExampleInput } from './example.schema'

export const exampleService = {
  async create(input: ICreateExampleInput) {
    const existing = await exampleDb.findByCode(input.code, db)
    if (existing) {
      throw new AppError('Code already exists', 409, 'ALREADY_EXISTS')
    }

    return exampleDb.create(input, db)
  },
}

// ❌ Forbidden: Direct Prisma queries or Express req/res objects
// await db.example.create({ data: input })
// res.status(201).json(...)
```

### Controller (`*.controller.ts`)

Wraps handlers in `asyncHandler`, delegates to one service method, and calls `sendSuccess`.

```typescript
// Allowed: asyncHandler + single service call + sendSuccess
import { asyncHandler } from '@/lib/utils/async-handler.util'
import { sendSuccess } from '@/lib/utils/response.util'
import { exampleService } from './example.service'

export const create = asyncHandler(async (req, res) => {
  const record = await exampleService.create(req.body)
  sendSuccess(res, record, 'Created successfully', 201)
})

// ❌ Forbidden: try/catch blocks, business logic, Prisma calls, or raw res.json()
// try { ... } catch (err) { res.status(500).json({ error: 'Failed' }) }
```

### Route (`*.routes.ts`)

Mounts middlewares, maps plural REST paths to controllers, and uses `export default router`.

```typescript
// Allowed: Middleware mounting, route wiring, and default export
import { Router } from 'express'
import { validate } from '@/lib/middlewares/validate-request.middleware'
import { CreateExampleSchema } from './example.schema'
import * as exampleController from './example.controller'

const router = Router()

router.post(
  '/',
  validate({ body: CreateExampleSchema }),
  exampleController.create
)

export default router

// ❌ Forbidden: Inline business logic or direct database queries inside routes
// router.post('/', async (req, res) => { await db.example.create(...) })
```

---

## 5. Application Bootstrap (`src/config/` & `src/server.ts`)

Validates environment variables at startup so misconfigured deployments fail fast, and separates Express app setup (`server.ts`) from HTTP server binding (`index.ts`) for clean integration testing.

### Environment Validation (`src/config/env.ts`)

Parses `process.env` with Zod at startup and exits immediately if required secrets are missing.

```typescript
import 'dotenv/config'
import { z } from 'zod'

export const DEFAULT_PORT = 3000

const EnvSchema = z.object({
  NODE_ENV: z
    .enum(['development', 'production', 'test'])
    .default('development'),
  PORT: z.coerce.number().default(DEFAULT_PORT),
  DATABASE_URL: z.string().min(1, 'DATABASE_URL is required'),
  API_KEY: z.string().min(16, 'API_KEY must be at least 16 characters'),
})

const parsed = EnvSchema.safeParse(process.env)

if (!parsed.success) {
  console.error(
    'Invalid environment variables:',
    parsed.error.flatten().fieldErrors
  )
  process.exit(1)
}

export const env = parsed.data
```

### Express App Setup (`src/server.ts`)

Registers JSON parsing (with `rawBody` capture for webhook HMAC signatures), health checks, `/api` routes, 404 fallback, and the global `errorHandler`.

```typescript
import express from 'express'
import { AppError } from '@/lib/utils/app-error.util'
import { sendSuccess } from '@/lib/utils/response.util'
import { errorHandler } from '@/lib/middlewares/error-handler.middleware'
import routes from '@/routes'

const API_PREFIX = '/api'
const app = express()

app.use(
  express.json({
    verify: (req, _res, buf) => {
      ;(req as express.Request & { rawBody?: Buffer }).rawBody = buf
    },
  })
)

app.get('/health', (_req, res) => {
  sendSuccess(res, { status: 'ok' }, 'Service is healthy')
})

app.use(API_PREFIX, routes)

// Catch unmatched routes
app.use((_req, _res, next) => {
  next(new AppError('Route not found', 404, 'ROUTE_NOT_FOUND'))
})

// Global error handler must be registered last
app.use(errorHandler)

export default app
```

---

## 6. Core `src/lib/` Utilities & Middlewares

Reusable primitives that power consistent error handling, standardized envelopes, and request validation across every resource.

### Custom Error Class (`src/lib/utils/app-error.util.ts`)

Encapsulates HTTP status codes, `SCREAMING_SNAKE_CASE` error codes, and structured error details.

```typescript
export class AppError extends Error {
  public readonly statusCode: number
  public readonly code: string
  public readonly details: Record<string, unknown>

  constructor(
    message: string,
    statusCode = 500,
    code = 'INTERNAL_SERVER_ERROR',
    details: Record<string, unknown> = {}
  ) {
    super(message)
    this.name = 'AppError'
    this.statusCode = statusCode
    this.code = code
    this.details = details

    Error.captureStackTrace(this, this.constructor)
  }
}
```

### Response Helpers (`src/lib/utils/response.util.ts`)

Enforces the single `{ success, message, data }` and `{ success, error, code, details }` API contract.

```typescript
import type { Response } from 'express'

export const sendSuccess = <T>(
  res: Response,
  data: T,
  message = 'Operation successful',
  statusCode = 200
) => {
  return res.status(statusCode).json({
    success: true,
    message,
    data,
  })
}

export const sendError = (
  res: Response,
  error: string,
  statusCode = 500,
  code = 'INTERNAL_SERVER_ERROR',
  details: Record<string, unknown> = {}
) => {
  return res.status(statusCode).json({
    success: false,
    error,
    code,
    details,
  })
}
```

### Async Route Wrapper (`src/lib/utils/async-handler.util.ts`)

Eliminates `try/catch` boilerplate in controllers by forwarding rejected promises directly to Express's global error handler.

```typescript
import type { Request, Response, NextFunction, RequestHandler } from 'express'

type AsyncController = (
  req: Request,
  res: Response,
  next: NextFunction
) => Promise<unknown>

export const asyncHandler = (fn: AsyncController): RequestHandler => {
  return (req, res, next) => {
    Promise.resolve(fn(req, res, next)).catch(next)
  }
}
```

### Request Validation Middleware (`src/lib/middlewares/validate-request.middleware.ts`)

Validates `params`, `query`, and `body` with Zod schemas, overwrites `req` with parsed/sanitized values, and throws a `422` `VALIDATION_ERROR` on failure.

```typescript
import type { Request, Response, NextFunction } from 'express'
import type { ZodSchema } from 'zod'
import { AppError } from '@/lib/utils/app-error.util'

export interface IValidationSchemas {
  body?: ZodSchema
  params?: ZodSchema
  query?: ZodSchema
}

export const validate = (schemas: IValidationSchemas) => {
  return (req: Request, _res: Response, next: NextFunction) => {
    const errors: Record<string, unknown> = {}

    if (schemas.params) {
      const result = schemas.params.safeParse(req.params)
      if (!result.success) {
        errors.params = result.error.flatten().fieldErrors
      } else {
        req.params = result.data
      }
    }

    if (schemas.query) {
      const result = schemas.query.safeParse(req.query)
      if (!result.success) {
        errors.query = result.error.flatten().fieldErrors
      } else {
        req.query = result.data
      }
    }

    if (schemas.body) {
      const result = schemas.body.safeParse(req.body)
      if (!result.success) {
        errors.body = result.error.flatten().fieldErrors
      } else {
        req.body = result.data
      }
    }

    if (Object.keys(errors).length > 0) {
      throw new AppError('Validation failed', 422, 'VALIDATION_ERROR', errors)
    }

    next()
  }
}
```

### Global Error Handler (`src/lib/middlewares/error-handler.middleware.ts`)

Catches `AppError` instances, maps Prisma constraint/lookup errors (`P2002`, `P2025`) and malformed JSON errors to standard HTTP codes, and prevents stack trace leaks.

```typescript
import type { Request, Response, NextFunction } from 'express'
import { Prisma } from '@prisma/client'
import { AppError } from '@/lib/utils/app-error.util'
import { sendError } from '@/lib/utils/response.util'

export const errorHandler = (
  err: unknown,
  _req: Request,
  res: Response,
  _next: NextFunction
) => {
  // 1. Operational errors thrown intentionally from services or middleware
  if (err instanceof AppError) {
    return sendError(res, err.message, err.statusCode, err.code, err.details)
  }

  // 2. Known Prisma errors (unique constraint violations & missing records)
  if (err instanceof Prisma.PrismaClientKnownRequestError) {
    if (err.code === 'P2002') {
      return sendError(
        res,
        'Resource already exists',
        409,
        'ALREADY_EXISTS',
        { target: err.meta?.target }
      )
    }
    if (err.code === 'P2025') {
      return sendError(res, 'Resource not found', 404, 'NOT_FOUND')
    }
  }

  // 3. Malformed JSON payloads sent by client
  if (err instanceof SyntaxError && 'status' in err && err.status === 400) {
    return sendError(res, 'Malformed JSON payload', 400, 'INVALID_JSON')
  }

  // 4. Unexpected server errors
  console.error('Unhandled error:', err)
  return sendError(
    res,
    'Internal server error',
    500,
    'INTERNAL_SERVER_ERROR'
  )
}
```

---

## 7. RESTful API Design Rules

### URL Structure

- **Use plural nouns, never verbs:**
  - `GET /api/examples`
  - `POST /api/examples`
  - `GET /api/examples/:id`
  - `PATCH /api/examples/:id`
  - `DELETE /api/examples/:id`
- **Sub-resource actions** (when an action does not map cleanly to CRUD):
  - `POST /api/examples/:id/activation`

### Standard HTTP Status Codes

| Status | Meaning               | When to Use                                                  |
| :----: | :-------------------- | :----------------------------------------------------------- |
| `200`  | OK                    | Successful `GET`, `PATCH`, `PUT`, or `DELETE`                |
| `201`  | Created               | Successful `POST` creating a new resource                    |
| `400`  | Bad Request           | Malformed JSON syntax (`INVALID_JSON`)                       |
| `401`  | Unauthorized          | Missing or invalid authentication credentials (`UNAUTHORIZED`) |
| `403`  | Forbidden             | Valid credentials, insufficient permissions (`FORBIDDEN`)    |
| `404`  | Not Found             | Resource or route does not exist (`NOT_FOUND`)               |
| `409`  | Conflict              | Unique constraint or state conflict (`ALREADY_EXISTS`)       |
| `422`  | Unprocessable Entity  | Zod request validation failure (`VALIDATION_ERROR`)          |
| `500`  | Internal Server Error | Unexpected unhandled failure (`INTERNAL_SERVER_ERROR`)       |

### Response Envelopes

Every endpoint must return one of two JSON shapes—never ad-hoc objects.

**Success**

```json
{
  "success": true,
  "message": "Operation successful",
  "data": {}
}
```

**Error**

```json
{
  "success": false,
  "error": "Human-readable error message",
  "code": "SCREAMING_SNAKE_CASE_CODE",
  "details": {}
}
```

### Data Formatting Rules

- **Identifiers:** UUID v4 (`@id @default(uuid()) @db.Uuid`).
- **Timestamps:** ISO 8601 strings (`"2026-12-31T12:00:00.000Z"`).
- **Monetary Values:** Fixed-point decimal strings (`"850.00"`), stored as `@db.Decimal(12, 2)`.

---

## 8. Transactional & Reliability Patterns

- **Inject `DbClient` into every `*.db.ts` method:**

  ```typescript
  export type DbClient = PrismaClient | Prisma.TransactionClient
  ```

  This allows `*.service.ts` to reuse identical query functions inside `db.$transaction(async (tx) => ...)` whenever multiple writes must succeed or fail atomically.

- **Idempotency:** Mutating endpoints that risk retries (payments, webhooks, orders) must enforce a unique `idempotencyKey` or `eventId` at both the service and database (`@unique`) levels.

- **Timing-Safe Secret Checks:** API keys and webhook HMAC signatures must be compared using `crypto.timingSafeEqual` after verifying equal buffer lengths.

---

