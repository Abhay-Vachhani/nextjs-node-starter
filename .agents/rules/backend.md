---
trigger: always_on
---

# Backend Development Rules

- Use `#/...` aliases for all internal imports.
- Never use long relative imports such as `../../../lib/example`.
- Keep data fetching, authentication, permissions, and business logic server-side.
- Keep route handlers thin when the project uses service or business-logic layers.
- Follow the project's existing route, service, schema, validation, error-handling, and database patterns.
- Reuse existing schemas and utilities when appropriate instead of duplicating them.
- Keep reusable backend helpers and utilities inside the appropriate `lib` directory.
- Do not expose server-only environment variables to client-side code.

## Database Changes

- Do not generate, migrate, push, reset, or otherwise modify the database unless the task requires it.
- Before applying database changes, run:
  `docker compose exec app npm run db:generate`
- After generation succeeds, run:
  `docker compose exec app npm run db:migrate`
- Never run destructive database commands unless the user explicitly approves them.
