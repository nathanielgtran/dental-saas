# operator-cli Specification

## Purpose
The `dentalctl` command-line program: running the API, migrations, demo seed data, and creating organisations.

## Requirements
### Requirement: Single operator binary
The system SHALL provide one backend program, `dentalctl`, with the subcommands `serve`, `migrate`, `seed` and `org create`. Running it with no arguments, `help`, `-h` or `--help` SHALL print usage and exit successfully. Configuration SHALL come from environment variables, with local-development defaults.

#### Scenario: No arguments
- **WHEN** `dentalctl` is run with no arguments
- **THEN** it prints the usage text and exits with status 0

#### Scenario: Unknown subcommand
- **WHEN** `dentalctl` is run with an unrecognised subcommand
- **THEN** it prints the usage text, reports the unknown command on stderr and exits non-zero

### Requirement: Serve the API
`dentalctl serve` SHALL run the HTTP API on the configured address and shut down gracefully on interrupt or SIGTERM, allowing in-flight requests up to 10 seconds to finish. It SHALL connect as the runtime database role, which is subject to row-level security.

#### Scenario: Graceful shutdown
- **WHEN** the serving process receives SIGTERM
- **THEN** it stops accepting connections and exits after in-flight requests finish or 10 seconds pass

### Requirement: Run migrations as the schema owner
`dentalctl migrate [up|down|reset|status]` SHALL apply the embedded migrations using the schema-owner database role, never the runtime role. The default command SHALL be `up`. `reset` SHALL roll back every migration. `status` SHALL list each migration as applied or pending.

#### Scenario: Default is up
- **WHEN** `dentalctl migrate` is run without a direction
- **THEN** all pending migrations are applied

#### Scenario: Unknown direction
- **WHEN** `dentalctl migrate sideways` is run
- **THEN** it fails with an error listing the valid commands

### Requirement: Idempotent demo seed
`dentalctl seed` SHALL create a demo organisation with two locations, an owner user and a front desk user restricted to one location, using fixed identifiers. Re-running it SHALL leave existing records unchanged.

#### Scenario: Seed twice
- **WHEN** `dentalctl seed` is run twice against the same database
- **THEN** the second run creates nothing new and reports no error

### Requirement: Create an organisation
`dentalctl org create --name NAME --owner-email EMAIL [--abn ABN]` SHALL create an organisation and send its first owner an invitation, printing the organisation identifier and the invitation link. Both `--name` and `--owner-email` SHALL be required.

#### Scenario: Missing owner email
- **WHEN** `dentalctl org create --name "Acme Dental"` is run without `--owner-email`
- **THEN** it fails with an error that both flags are required and creates nothing

#### Scenario: Invitation fails after creation
- **WHEN** the organisation is created but the owner invitation cannot be created
- **THEN** the error names the created organisation identifier so the operator can retry the invitation

