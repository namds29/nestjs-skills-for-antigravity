---
description: Rules the agent MUST follow when generating any NestJS module, service, entity, or use-case.
---

# Clean Architecture Workflow — NestJS Code Generation

> **Purpose:** Rules the agent MUST follow when generating any NestJS module, service, entity, or use-case.
> **Scope:** Every `.ts` file produced for a NestJS project.

---

## Description

This workflow enforces Clean Architecture boundaries in generated NestJS code.
The agent reads these rules **before writing any file** and applies them to every
code generation request — whether the user asks for a module, a CRUD feature,
a domain entity, or a repository.

---

## Layer Rules

The agent MUST place every generated file into exactly one of these layers.
Dependencies only point **inward** (toward Domain). Outer layers may import inner; never the reverse.

```
Presentation  →  Application  →  Domain
Infrastructure →  Application  →  Domain
```

| Layer          | Folder                     | Allowed imports                                  |
| -------------- | -------------------------- | ------------------------------------------------ |
| Domain         | `src/domain/`              | Nothing — no NestJS, no TypeORM, no external lib |
| Application    | `src/application/`         | Domain only                                      |
| Infrastructure | `src/infrastructure/`      | Application + Domain                             |
| Presentation   | `src/infrastructure/http/` | Application DTOs + Use-Cases only                |
| Shared         | `src/shared/`              | Nothing domain-specific                          |

---

## Rule 1 — File Placement

Before generating a file, the agent MUST decide its layer using this decision tree:

```
Is it a business concept with no framework dependency?
  YES → Domain  (entity, value object, domain event, repository interface)

Is it an orchestration step that calls domain objects?
  YES → Application  (use-case, application DTO, port interface, mapper)

Is it a framework adapter, DB model, or HTTP handler?
  YES → Infrastructure  (TypeORM entity, repository impl, controller, guard, interceptor)

Is it reusable across all layers with no business logic?
  YES → Shared  (Result type, exceptions, decorators, utils)
```

---

## Rule 2 — Domain Layer Generation

When generating a **Domain Entity**, the agent MUST:

- Use a `private constructor` — expose a `static create()` factory that returns `Result<Entity, DomainError>`
- Never expose a public setter — mutation happens via named methods (e.g., `deactivate()`, `updateEmail()`)
- Never import `@nestjs/*`, `typeorm`, `prisma`, or any ORM
- Include only primitive types or other Value Objects as properties

When generating a **Value Object**, the agent MUST:

- Make it immutable (`readonly` properties, no setters)
- Validate in `static create()` and return `Result<ValueObject, DomainError>` on invalid input
- Implement structural equality via a `equals(other: T): boolean` method

When generating a **Repository Interface**, the agent MUST:

- Place it in `src/domain/repositories/`
- Export a `Symbol` token alongside the interface: `export const TOKEN = Symbol('IRepo')`
- Define method signatures using Domain types only — no ORM types, no raw SQL

---

## Rule 3 — Application Layer Generation

When generating a **Use-Case**, the agent MUST:

- Create one class per use-case, one `execute()` method only
- Inject dependencies via `@Inject(TOKEN)` using the Symbol from the domain interface
- Return `Result<ResponseDto, AppError>` — never throw across layer boundaries
- Never import TypeORM, Prisma, Express, or `@nestjs/common`
- Never directly instantiate infrastructure classes

When generating a **DTO**, the agent MUST:

- Place request DTOs in `src/application/dtos/`
- Decorate every field with `class-validator` decorators
- Never reuse a domain entity as a DTO

When generating a **Mapper**, the agent MUST:

- Create a dedicated mapper class in `src/application/mappers/`
- Implement: `toDomain()`, `toResponse()`, and `toOrm()` (if infrastructure is involved)
- Domain entities must never know about ORM models or response shapes

---

## Rule 4 — Infrastructure Layer Generation

When generating a **TypeORM Entity (ORM model)**, the agent MUST:

- Place it in `src/infrastructure/database/entities/`
- Name it `<Feature>OrmEntity` to distinguish from domain entities
- Never add business logic — only columns, relations, and indexes

When generating a **Repository Implementation**, the agent MUST:

- Implement the domain `IRepository` interface
- Inject `Repository<OrmEntity>` via `@InjectRepository()`
- Call the mapper to convert between ORM model ↔ domain entity
- Never expose raw ORM types to callers

When generating a **Controller**, the agent MUST:

- Inject use-cases, not services or repositories
- Map errors from `Result` to HTTP exceptions via a shared `AppErrorMapper`
- Never contain business logic — only call a use-case and return the result
- Apply `@UseGuards()` and `@Roles()` at the controller or route level

---

## Rule 5 — Module Wiring

When generating a **NestJS Module**, the agent MUST:

- Register the use-case as a provider
- Bind the repository Symbol to its implementation: `{ provide: TOKEN, useClass: Impl }`
- Import `TypeOrmModule.forFeature([OrmEntity])` only in infrastructure modules
- Never import another feature's repository or service directly — use shared interfaces

```typescript
// Generated module shape
@Module({
  imports: [TypeOrmModule.forFeature([<Feature>OrmEntity])],
  controllers: [<Feature>Controller],
  providers: [
    <UseCase>,
    { provide: I_REPO_TOKEN, useClass: <Feature>Repository },
  ],
})
export class <Feature>Module {}
```

---

## Rule 6 — Result & Error Pattern

The agent MUST use the `Result<T, E>` monad for all cross-layer return values.
Never use `throw` to communicate expected business errors across layers.

```typescript
// Always generate errors as typed classes, not raw strings
export class DomainError extends Error {
  constructor(message: string) {
    super(message);
    this.name = "DomainError";
  }
}

export class AppError extends Error {
  static validation(msg: string) {
    return new AppError(`VALIDATION: ${msg}`);
  }
  static conflict(msg: string) {
    return new AppError(`CONFLICT: ${msg}`);
  }
  static notFound(msg: string) {
    return new AppError(`NOT_FOUND: ${msg}`);
  }
}
```

---

## Generation Checklist

The agent runs this checklist mentally before outputting any file:

- [ ] Does this file belong to exactly one layer?
- [ ] Does the domain layer import anything from `@nestjs/*` or any ORM? → **REJECT**
- [ ] Does the application layer import TypeORM, Prisma, or Express? → **REJECT**
- [ ] Does the use-case have more than one `execute()` method? → **SPLIT into two use-cases**
- [ ] Is there a raw `throw` crossing a layer boundary? → **Replace with `Result.fail()`**
- [ ] Is the module token a `Symbol`? → **If not, add it**
- [ ] Is the mapper the only place that knows both ORM model and domain entity? → **Enforce**
