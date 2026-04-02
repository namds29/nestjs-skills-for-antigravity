---
description: Rules the agent MUST follow when generating any authentication, authorization, validation, or configuration code in NestJS
---

# Security Workflow — NestJS Code Generation

> **Purpose:** Rules the agent MUST follow when generating any authentication, authorization, validation, or configuration code in NestJS.
> **Scope:** Every security-sensitive file: guards, strategies, pipes, config, middleware, filters.

---

## Description

This workflow defines mandatory security rules for generated NestJS code.
The agent reads these rules **before writing any security-related file** and applies them
regardless of whether the user explicitly mentions security. If a file handles input,
identity, configuration, or sensitive data — these rules apply.

---

## Rule 1 — Bootstrap & Global Hardening

When generating `main.ts`, the agent MUST include all of the following. No exceptions.

```typescript
// Agent MUST generate these in order inside bootstrap()

app.use(
  helmet({
    contentSecurityPolicy: {
      directives: { defaultSrc: ["'self'"], objectSrc: ["'none'"] },
    },
    hsts: { maxAge: 31536000, includeSubDomains: true },
  }),
);

app.enableCors({
  origin: configService.getOrThrow<string>("ALLOWED_ORIGINS").split(","),
  methods: ["GET", "POST", "PUT", "PATCH", "DELETE"],
  credentials: true,
});

app.useGlobalPipes(
  new ValidationPipe({
    whitelist: true, // strip unknown fields — NEVER false
    forbidNonWhitelisted: true, // throw on unknown fields — NEVER false
    transform: true,
    transformOptions: { enableImplicitConversion: false },
  }),
);

app.useGlobalFilters(new GlobalExceptionFilter());
```

The agent MUST NOT generate `origin: true` in CORS — always an explicit allowlist.
The agent MUST NOT generate `whitelist: false` in ValidationPipe.

---

## Rule 2 — Secrets & Configuration

When generating any file that reads environment variables, the agent MUST:

- Always use `configService.getOrThrow('KEY')` — never `process.env.KEY` directly
- Generate a Joi validation schema in `src/infrastructure/config/config.schema.ts` for every new env variable introduced
- Never hardcode secrets, tokens, passwords, or keys in any generated file
- Add a comment `// Set in .env — never commit` next to every `getOrThrow()` call for secret values

```typescript
// Agent MUST generate this shape for every new config key
export const configSchema = Joi.object({
  JWT_SECRET: Joi.string().min(64).required(),
  DB_PASSWORD: Joi.string().min(24).required(),
  // add new keys here — agent appends, never replaces
});
```

The agent MUST NOT generate default values for secrets: `Joi.string().default('secret')` → **REJECT**.

---

## Rule 3 — Authentication

When generating JWT authentication, the agent MUST:

**Access token**

- Expiry: `15m` maximum — never longer
- Algorithm: `HS256` minimum; prefer `RS256` for multi-service setups
- Always call `configService.getOrThrow('JWT_SECRET')` — never a string literal

**Refresh token**

- Store only the `bcrypt` hash (`cost factor 12`) in the database — never the raw token
- Rotate on every use: delete old record, issue new token
- On reuse detection (valid userId but non-matching token): delete ALL tokens for that user and throw `ForbiddenException`

**Strategy `validate()` method**

- Always re-query the user from DB — never trust the JWT payload alone
- Check `user.status === UserStatus.ACTIVE` before returning
- Return `UnauthorizedException` if user is missing or inactive

```typescript
// Agent MUST generate this pattern in JwtStrategy.validate()
async validate(payload: JwtPayload): Promise<AuthUser> {
  const user = await this.userRepo.findById(payload.sub);
  if (!user || user.status !== UserStatus.ACTIVE) throw new UnauthorizedException();
  return { id: user.id, roles: user.roles };
}
```

---

## Rule 4 — Authorization

When generating guards and role checks, the agent MUST:

- Generate `JwtAuthGuard` as the **default** — every route is protected unless `@Public()` is explicitly present
- Generate `@Public()` as a decorator that sets metadata, not by removing the guard
- Generate `RolesGuard` separately from `JwtAuthGuard` — authentication and authorization are two different guards
- Use `reflector.getAllAndOverride()` to check both handler and class-level metadata
- Never derive authorization from the request body — always from the JWT payload (`req.user`)

```
Route protection matrix the agent MUST enforce:
  No decorator              → protected by JwtAuthGuard (default)
  @Public()                 → open, no auth
  @Roles(Role.ADMIN)        → JwtAuthGuard + RolesGuard both required
  @Public() + @Roles(...)   → INVALID — agent rejects this combination
```

---

## Rule 5 — Input Validation & Sanitization

When generating DTOs, the agent MUST:

- Decorate **every** property with at least one `class-validator` decorator
- Add `@MaxLength()` to every string field — no unbounded strings
- For HTML/rich-text fields: add a `@Transform()` that runs `sanitize-html` with a strict allowlist
- For numeric IDs from URL params: use `ParseUUIDPipe` or `ParseIntPipe` — never trust raw strings
- Never accept `authorId`, `userId`, or ownership fields from the request body — derive from `@CurrentUser()`

```typescript
// Agent MUST generate file upload validation in this shape
@UploadedFile(new ParseFilePipe({
  validators: [
    new MaxFileSizeValidator({ maxSize: 5 * 1024 * 1024 }),
    new FileTypeValidator({ fileType: /^image\/(jpeg|png|webp)$/ }),
  ],
}))
```

When generating file upload handlers, the agent MUST:

- Rename uploaded files to `randomUUID() + safeExtension` — never use the original filename
- Store files outside the webroot or in object storage — never in `public/`

---

## Rule 6 — Rate Limiting

When generating auth-related controllers (`/login`, `/register`, `/refresh`, `/forgot-password`), the agent MUST apply a stricter throttle than the global default:

```typescript
// Agent MUST generate this on auth endpoints
@Throttle({ auth: { limit: 5, ttl: 60_000 } })
```

When generating the global throttle config, the agent MUST use at least two tiers:

- `default`: 100 requests / 60s
- `auth`: 5 requests / 60s

---

## Rule 7 — Error Responses

When generating exception filters, the agent MUST:

- Never include `stack`, `query`, `detail`, or internal error messages in the HTTP response body
- Always log the full error internally before sending the sanitized response
- Return a consistent shape:

```typescript
// Agent MUST generate this exact response shape — no additions from internal errors
{
  statusCode: number,
  message: string,   // human-readable, safe to expose
  path: string,
  timestamp: string,
}
```

---

## Rule 8 — Audit Logging

When generating handlers for sensitive actions (payment, role change, admin action, data export, account deletion), the agent MUST:

- Add an `@Audit()` decorator to the handler
- Generate an `AuditInterceptor` that logs: `userId`, `ip`, `method`, `path`, `outcome`, `durationMs`
- The agent MUST NOT log `req.body` in audit logs — it may contain passwords or PII

---

## Generation Checklist

The agent runs this checklist mentally before outputting any security-related file:

- [ ] Is `process.env.X` used directly anywhere? → **Replace with `configService.getOrThrow('X')`**
- [ ] Is any secret hardcoded or given a `.default()` in the Joi schema? → **REJECT**
- [ ] Is a refresh token stored as plaintext in DB? → **Hash with bcrypt cost 12**
- [ ] Does `JwtStrategy.validate()` re-query the user? → **Required**
- [ ] Is CORS set to `origin: true`? → **REJECT — replace with explicit allowlist**
- [ ] Does a DTO have a string field without `@MaxLength()`? → **Add it**
- [ ] Does an auth endpoint lack `@Throttle({ auth: ... })`? → **Add it**
- [ ] Does the error response include a stack trace or DB error? → **REJECT**
- [ ] Is a sensitive action handler missing `@Audit()`? → **Add it**
- [ ] Does a file upload handler use the original filename? → **Replace with `randomUUID()`**
