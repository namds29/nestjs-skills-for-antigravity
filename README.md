# NestJS Agent Workflow Index

> Agent reads the relevant workflow file **before** generating or reviewing any NestJS code.
> Each file contains a `Description`, ordered `Rules`, and a `Generation Checklist`.

---

## Workflow Files

| File                             | When to load                                                                     | Key concern                                                    |
| -------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| `clean-architecture.workflow.md` | Any module, entity, use-case, repository, or controller is being generated       | Layer boundaries, dependency direction, Result pattern         |
| `security.workflow.md`           | Any auth, config, guard, DTO, file upload, or sensitive endpoint is involved     | Secrets, JWT, RBAC, input validation, rate limiting            |
| `cicd-deploy.workflow.md`        | Dockerfile, CI YAML, K8s manifest, health check, or `main.ts` is being generated | Zero-downtime deploy, pipeline gates, graceful shutdown        |
| `code-review.workflow.md`        | User submits code for review, or agent self-reviews output before responding     | Five-pass review: Arch → Correctness → Security → Perf → Style |

---

## Loading Rules

- Load **`clean-architecture`** on every NestJS code generation request — it is the baseline
- Load **`security`** whenever the words auth, JWT, login, guard, config, secret, upload, or role appear
- Load **`cicd-deploy`** whenever the words Docker, pipeline, deploy, K8s, health, or staging appear
- Load **`code-review`** whenever the user asks to review, audit, or refactor existing code — and always as a self-review gate before final output
- Multiple workflows may be loaded simultaneously — their rules are additive, not conflicting

---

## Rule Priority

When two workflow rules appear to conflict, apply this priority order:

```
Security  >  Clean Architecture  >  CI/CD  >  Code Review style rules
```

Example: if Clean Architecture says "put business logic in the domain" but Security says
"never run bcrypt in the domain layer" — Security wins; bcrypt stays in infrastructure.
