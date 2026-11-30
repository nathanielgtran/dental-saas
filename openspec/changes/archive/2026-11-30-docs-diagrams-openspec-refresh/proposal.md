## Why

The Phase 0 foundation shipped with specs for the API, auth, tenancy, access control and audit log. Two real capabilities have no spec: the `dentalctl` operator tool and the React web app. The repo also has no CLAUDE.md, no diagrams, and no CHANGELOG, so a new reader has to reverse-engineer the request path and the tenant-isolation mechanism from code.

## What Changes

- Add a spec for the `dentalctl` operator tool (`operator-cli`).
- Add a spec for the web app's session, routing and permission behaviour (`web-app`).
- Add `docs/diagrams.md` and diagram-design diagrams for the architecture, the tenant-scoped request path, and the code generation pipeline.
- Add CLAUDE.md, CHANGELOG.md and `.diagram-design`; replace the README's ASCII diagram with the architecture diagram.
- No code or behaviour changes.

## Impact

- New capabilities: `operator-cli`, `web-app`. No existing requirement is modified or removed.
- Depends on: none. Other open changes (`add-reference-data`, `add-patients`) touch `access-control` and `audit-log`, not these capabilities.
