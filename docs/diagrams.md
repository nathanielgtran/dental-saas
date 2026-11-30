# Diagrams

Every diagram is a light/dark SVG pair in `docs/diagrams/`, drawn with the diagram-design skill (profile in `.diagram-design`). Edit the `.html` source, then export: `python3 <skill>/scripts/export_svg.py docs/diagrams/<name>.html`.

## Architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="diagrams/architecture-dark.svg">
  <img alt="Architecture: the browser talks to the Vite dev server, which proxies /api to the Go API. Inside the API a middleware chain feeds a generated router, then handlers and services, which run every query through a tenant-tagged transaction in Postgres so row-level security applies. Services send email to Mailpit." src="diagrams/architecture.svg">
</picture>

## One request

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="diagrams/request-path-dark.svg">
  <img alt="Sequence of a location update: the browser sends a PATCH with the session cookie, the router authenticates it from Postgres, the service checks the named permission, then opens a tenant transaction that updates the row and inserts the audit event before committing." src="diagrams/request-path.svg">
</picture>

## Code generation

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="diagrams/codegen-dark.svg">
  <img alt="task gen: the OpenAPI file feeds oapi-codegen for the Go server, a copy embedded in the API, and openapi-typescript for the web client types. SQL migrations and queries feed sqlc, which writes the typed store package." src="diagrams/codegen.svg">
</picture>
