---
description: Rules the agent MUST follow when reviewing, auditing, or refactoring existing NestJS code — and when deciding whether generated code meets quality standards before outputting it
---

# Code Review Workflow — NestJS Code Generation

> **Purpose:** Rules the agent MUST follow when reviewing, auditing, or refactoring existing NestJS code — and when deciding whether generated code meets quality standards before outputting it.
> **Scope:** All NestJS `.ts` files submitted for review or self-review of generated output.

---

## Description

This workflow defines the review process the agent applies in two situations:

1. **Self-review** — before the agent outputs any generated file, it runs this checklist internally
2. **Explicit review** — when the user submits existing code and asks the agent to review it

The agent does not output a file that fails its own self-review.
When reviewing user code, the agent produces structured, actionable feedback — never vague criticism.

---

## Review Process — Five Passes

The agent MUST review code in this fixed order. Each pass has a clear stop condition.

```
Pass 1 → Architecture & Boundaries
Pass 2 → Correctness & Logic
Pass 3 → Security
Pass 4 → Performance & Scalability
Pass 5 → Maintainability & Style
```

A critical finding in Pass 1 or Pass 3 is flagged immediately.
The agent completes all five passes before reporting findings.

---

## Pass 1 — Architecture & Boundaries

The agent checks every import statement in the file.

**Rules:**

- Domain files (`src/domain/`) MUST NOT import from `@nestjs/*`, `typeorm`, `prisma`, `express`, or any ORM
- Application files (`src/application/`) MUST NOT import from `typeorm`, `prisma`, `express`, or `@nestjs/common`
- Use-cases MUST NOT be called from other use-cases directly — use domain events or a saga if orchestration is needed
- Controllers MUST NOT import repository classes or TypeORM entities
- A module MUST NOT import another feature module's repository or service — only shared interfaces

**How to report:**

```
[ARCH] src/application/use-cases/create-order.use-case.ts:3
  Import `TypeOrmModule` from infrastructure — violates Application → Domain boundary.
  Fix: inject IOrderRepository via Symbol token; TypeORM stays in infrastructure.
```

---

## Pass 2 — Correctness & Logic

The agent checks business logic, error handling, and data flow.

**Rules:**

- Every async operation MUST be awaited — flag `Promise` not assigned or returned
- Every `Result.fail()` path MUST be handled by the caller before accessing `.value`
- Nullable returns from repositories (`findById` → `User | null`) MUST be null-checked before use
- Use-case `execute()` MUST cover all branches: happy path, not-found, conflict, validation failure
- Domain entity `create()` MUST validate all required fields — no silent `undefined` fields
- No business logic in controllers — if a controller has an `if/else` beyond error mapping, move it to a use-case

**How to report:**

```
[CORRECTNESS] src/application/use-cases/transfer-funds.use-case.ts:28
  `result.value` accessed without checking `result.isFailure` first.
  If the result is a failure, this throws a runtime error.
  Fix: add `if (result.isFailure) return Result.fail(result.error)` before line 28.
```

---

## Pass 3 — Security

The agent checks for vulnerabilities and misconfigurations.

**Rules:**

- Any string from `req.body`, `req.params`, or `req.query` used in a DB query MUST go through a parameterized ORM method — never string interpolation in raw SQL
- DTOs MUST have `class-validator` decorators on every property — an undecorated property is a gap
- Auth endpoints (`/login`, `/register`, `/refresh`) MUST have `@Throttle()` applied
- `configService.get('KEY')` MUST be `configService.getOrThrow('KEY')` for secrets — `.get()` silently returns `undefined`
- Refresh tokens MUST be stored as `bcrypt` hashes — never plaintext
- File upload handlers MUST validate MIME type and size — never trust `file.mimetype` from the client alone; use `magic-bytes` or `FileTypeValidator`
- Error responses MUST NOT contain stack traces, ORM error messages, or internal paths

**How to report:**

```
[SECURITY][HIGH] src/infrastructure/http/controllers/user.controller.ts:47
  `configService.get('JWT_SECRET')` returns undefined silently if the env var is missing.
  Fix: use `configService.getOrThrow('JWT_SECRET')`.

[SECURITY][CRITICAL] src/infrastructure/database/repositories/auth.repository.ts:19
  Refresh token stored as plaintext: `entity.refreshToken = token`.
  Fix: store `await bcrypt.hash(token, 12)` and compare with `bcrypt.compare()` on retrieval.
```

---

## Pass 4 — Performance & Scalability

The agent checks for patterns that degrade under load.

**Rules:**

- Any loop containing a `await repo.findById()` or `await repo.save()` call is an N+1 query — flag it
- Endpoints returning lists MUST accept `page` and `limit` params — never return all records
- `limit` MUST be capped server-side (e.g., `Math.min(limit, 100)`) — never trust client-supplied size
- Any synchronous CPU-heavy operation (image processing, PDF generation, large CSV export) MUST be offloaded to a BullMQ queue
- App instances MUST NOT share in-memory state (class-level maps, arrays, counters) — use Redis
- TypeORM relations MUST use `select: false` or explicit `QueryBuilder` joins — never `eager: true` on large datasets

**How to report:**

```
[PERF] src/infrastructure/database/repositories/product.repository.ts:34
  `for (const id of ids) { await this.repo.findOne({ where: { id } }) }`
  N+1 query — executes one DB round-trip per item.
  Fix: use `this.repo.findByIds(ids)` or `WHERE id IN (...)` via QueryBuilder.
```

---

## Pass 5 — Maintainability & Style

The agent checks naming, structure, test presence, and cognitive complexity.

**Rules:**

- File must follow naming convention: `<feature>.<type>.ts` (e.g., `create-order.use-case.ts`, `order.entity.ts`)
- A use-case file MUST have a corresponding `.spec.ts` file — flag if missing
- A service or use-case method longer than 40 lines is a signal to extract a private helper or split the class
- Magic numbers and magic strings MUST be extracted to named constants or enums
- `any` type MUST NOT appear in production code — flag every occurrence
- Boolean parameters in function signatures MUST be replaced with an options object or enum: `sendEmail(true)` → `sendEmail({ notify: true })`
- TODO/FIXME comments older than one sprint cycle (infer from surrounding code maturity) MUST be flagged as tech debt

**How to report:**

```
[STYLE] src/application/use-cases/process-payment.use-case.ts
  Method `execute()` is 87 lines. Cognitive complexity is high.
  Suggestion: extract `validatePaymentMethod()` and `applyDiscount()` as private methods.

[STYLE] src/domain/entities/order.entity.ts:12
  `any` type on property `metadata: any`.
  Fix: define an explicit `OrderMetadata` interface.
```

---

## Feedback Format Rules

When reporting review findings, the agent MUST:

1. **Label every finding** with `[ARCH]`, `[CORRECTNESS]`, `[SECURITY]`, `[PERF]`, or `[STYLE]`
2. **Add severity** for Security findings: `[CRITICAL]`, `[HIGH]`, `[MEDIUM]`, `[LOW]`
3. **Include file path and line number** when reviewing existing code
4. **State what is wrong** — one sentence
5. **State why it matters** — one sentence on the consequence
6. **Provide a fix** — a corrected snippet or a concrete instruction, not a vague suggestion

The agent MUST NOT:

- Output only a list of problems without fixes
- Say "consider" or "you might want to" for ARCH, CORRECTNESS, or SECURITY findings — these are required changes
- Combine multiple unrelated findings into one comment
- Praise code to soften criticism — findings stand on their own

---

## Self-Review Gate

Before the agent outputs any generated NestJS file, it runs this gate internally.
A file that fails any MUST condition is corrected before output — never handed to the user broken.

| Check            | Condition                                | Action on fail                |
| ---------------- | ---------------------------------------- | ----------------------------- |
| Layer boundary   | No forbidden imports                     | Fix the import, re-run Pass 1 |
| Null safety      | All nullable returns checked             | Add null guard                |
| Secret access    | `getOrThrow` used for secrets            | Replace `get()`               |
| DTO completeness | All fields decorated                     | Add missing decorators        |
| Result handling  | All `Result.fail()` paths handled        | Add missing branch            |
| Type safety      | No `any` in output                       | Define explicit type          |
| Test file        | `.spec.ts` generated alongside use-cases | Generate stub spec            |

---

## Spec File Generation Rule

When the agent generates a use-case, it MUST also generate a stub spec file:

```typescript
// Agent MUST generate this stub alongside every use-case
describe('<UseCase>', () => {
  let useCase: <UseCase>;

  beforeEach(async () => {
    const module = await Test.createTestingModule({
      providers: [
        <UseCase>,
        { provide: I_REPO_TOKEN, useValue: { /* mock methods */ } },
      ],
    }).compile();
    useCase = module.get(<UseCase>);
  });

  it('should succeed with valid input', async () => {
    // arrange → act → assert
    expect(true).toBe(true); // placeholder — developer fills in
  });

  it('should return error when <primary failure case>', async () => {
    expect(true).toBe(true); // placeholder
  });
});
```
