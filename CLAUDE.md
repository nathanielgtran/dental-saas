# Dental SaaS

Multi-tenant practice management for Australian dental practices: one Go API, a React web app, Postgres with row-level security. Phase 0 (foundation) done; nothing deployed. Overview and roadmap: README.md. Diagrams: docs/diagrams.md.

## Stack
- Backend `backend/`: Go 1.26, stdlib `net/http`, pgx + sqlc, goose migrations, `log/slog`; one binary `cmd/dentalctl` (`serve | migrate | seed | org create`).
- Frontend `frontend/`: React 19, Vite, TypeScript (pinned 5.x for openapi-typescript), TanStack Router + Query, Tailwind + shadcn/ui, React Hook Form + Zod, Vitest.
- Contract `api/openapi.yaml` is the source of truth; `task gen` writes Go server code, TS types and sqlc code.
- Infra (local only): `docker-compose.yml` Postgres 17 (:5433 dev, :5434 test), SeaweedFS (unused until Phase 6), Mailpit (:8025).

## Commands (Task)
- `task up`, `task migrate`, `task seed`, `task dev` (API :8080, web :5173). Demo logins in README.
- `task gen` after editing `api/openapi.yaml` or `backend/queries/*.sql` (needs Docker for sqlc).
- `task test`: `go test ./...` (real Postgres via `TESTDB_ADMIN_URL`, else testcontainers) then `npm test`.
- `task lint`: gofmt, `go vet`, ESLint.

## Layout
- `backend/internal/api` router, middleware wiring, thin handlers; `api/gen` and `store` are generated, never edit.
- `backend/internal/{tenancy,identity,access,auditlog}` services (rules live here); `platform/` db, httpx, audit, mail, config.
- `backend/migrations`, `backend/queries`, `db/init` (the three DB roles).
- `frontend/src/{routes,components,lib,api}`; `api/schema.gen.ts` and `routeTree.gen.ts` are generated.
- `openspec/`: `specs/` current behaviour, `changes/` in progress. Config and proposal rules in `openspec/config.yaml`.

## Rules enforced by tests
- Every query runs in `db.InTenantTx` / `db.InAuthTx`; the raw pool is not exported.
- Every table with `org_id` needs `ENABLE` + `FORCE ROW LEVEL SECURITY` and a policy: `TestRLSGuard` (`platform/db/db_test.go`) fails otherwise. New tenant tables need an isolation test.
- Changes to practice data call `audit.Record` in the same transaction.
- Permissions checked by name in the service: `access.Require(ctx, access.PermX)`.
- New endpoints: edit `api/openapi.yaml` first, then `task gen`.
- Conventions: UUIDv7 via `ids.New()`, money as integer cents, UTC timestamps, soft deletes, clinical records amended never overwritten.

## Workflow
- Plan changes with OpenSpec (`/openspec-propose`); `openspec validate <id> --strict` before code; archive in the change's final PR.
- Before any real patient data: MFA is required (not built).
