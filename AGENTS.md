# Repository Guidelines

## SDKWORK Soul

Read `../sdkwork-specs/SOUL.md` before repository or application work. Apply specs before memory,
dictionary before context, exact sources before inference, and evidence before completion.

## Repository Scope

`sdkwork-videogen` is the video-generation application workspace. Preserve its upstream-compatible
package layout and use the repository's existing package manager, scripts, and service boundaries
when changing implementation.

## Local Dictionary

- `packages/`: reusable video-generation and rendering packages.
- `services/`: runnable service entrypoints.
- `scripts/`, `bin/`, `docs/`, `skills/`, and `test/`: development automation, documentation,
  agent metadata, and verification assets.
- `package.json` and `pnpm-workspace.yaml`: workspace dependency and script authorities.

## Agent Execution Rules

- Resolve the nearest package/service documentation before editing its implementation.
- Use canonical SDKWork standards from `../sdkwork-specs/` for application, API, configuration,
  security, database, and release work.
- Keep generated output under its owning generator and do not hand-edit generated artifacts.
- Preserve unrelated user changes and fix defects forward without rewriting published history.
- If this repository introduces authoritative relational persistence, declare its database module
  assets and follow the single-workspace-schema contract below.

<!-- SDKWORK-SINGLE-WORKSPACE-SCHEMA-STANDARD: v1 -->
## Single Workspace Schema Contract

Authority: `../sdkwork-specs/DATABASE_SPEC.md` §3.3 and
`../sdkwork-specs/DATABASE_FRAMEWORK_SPEC.md` §4.1.1, §7.4.

One deployed SDKWork workspace has one authoritative PostgreSQL database and exactly one active
business schema, whose name equals the database name. All bundled modules in that workspace share
that one schema.

- Request code, repositories, services, handlers, and workers MUST consume the current schema
  directly. They MUST NOT probe `pg_attribute`, `information_schema`, `to_regclass`, migration
  history, or equivalent metadata to choose between old and new schema generations.
- Cross-schema compatibility branches, legacy/mirror schemas, and per-request schema fallback are
  forbidden. `public` is not an alternate application schema; production keeps
  `SDKWORK_DATABASE_SCHEMA_FALLBACK_PUBLIC=false`.
- Repository SQL that references a new column, table, index, constraint, function, or type MUST
  land with the reviewed forward migration, the matching baseline end state, and the materialized
  database contract in the same change.
- Existing deployments converge only through ordered forward migrations. Fresh installs use the
  committed baseline, which MUST express the same end state as the migration chain.
- A missing or stale schema object is a migration/deployment defect. Startup and readiness MUST
  fail closed before serving traffic; request paths MUST NOT turn it into per-request 500/503
  errors or silently skip the missing SQL.
- Repository and migration tests MUST provision their schema from committed baseline and
  migration assets. Ad hoc production-column patches inside tests are forbidden because they hide
  missing migrations.
- Cross-application data access MUST use the owner's HTTP, SDK, RPC, or event contract rather
  than reading another application's database or schema.

Verification (from the repository root):

```bash
node ../sdkwork-specs/tools/sync-agent-single-schema-standard.mjs --root . --check
```
<!-- /SDKWORK-SINGLE-WORKSPACE-SCHEMA-STANDARD: v1 -->
