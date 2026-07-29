---
name: db-migrate
description: Database migrations — dbmate with plain SQL, regenerated types committed together, applied migrations are immutable
argument-hint: [migration-name]
allowed-tools: Read, Write, Bash, Grep, Glob
user-invocable: true
---

# Database Migrations

Standard: **dbmate** with plain SQL migrations; the query layer's types
(Kysely codegen or Drizzle) are regenerated from the real database and
committed **with** the migration.

## Flow

```bash
mise run db:new <name>           # or: dbmate new <name>
# edit the generated SQL (migrations/ directory)
mise run db:migrate              # apply locally
mise run db:codegen              # regenerate types (if the repo has it)
mise run test                    # nothing broke
```

The standard task set is `db:new`, `db:migrate`, `db:drop` and `db:reset`
(= drop + migrate). The destructive ones (`db:drop`, `db:reset`) call the
`require-local-db` guard **first**, which aborts when `DATABASE_URL` points
anywhere but localhost — a production URL in `mise.local.toml` must never
reach a `drop`. Put the guard in `db:reset` too, not only in the `db:drop` it
calls: `reset` tolerates a failing drop (dropping a database that does not
exist is normal), and that `|| true` would otherwise swallow the guard's
refusal and let `migrate` run against the remote database.

One migration = one logical change, named for what it does
(`add_patient_document_index`, not `changes`).

## SQL rules

- Write both `-- migrate:up` and `-- migrate:down`; if the change is truly
  irreversible, say so in the down block instead of faking it.
- **Never edit a migration that is committed or deployed** — fix forward with
  a new one. What the rule protects is *shared* state: history someone else
  already ran. A migration that is still uncommitted, or committed only to an
  unpushed branch and applied nowhere but your own local database, is not
  history yet — delete it, rewrite it, renumber it, and `mise run db:reset`.
  Shipping an insert plus a second migration that immediately deletes those
  rows is worse than one correct migration.
- Destructive statements (`DROP`, `TRUNCATE`, `DELETE`/`UPDATE` without
  `WHERE`, column removal) require explicit user approval and belong in
  their own migration, deployed only after the code stops using the object
  (expand → migrate → contract).
- Soft-delete standard: prefer `deleted_at` over hard `DELETE` where the
  project uses it.
- Indexes for the queries you are adding — check the repo layer for the
  access pattern.

## Production

- Migrations run as a deliberate step (release task/pipeline), never
  automatically on app boot without a gate.
- Before a risky migration in prod: snapshot/backup first; verify the
  schema-version health check (if the project has one) will hold traffic
  until the DB catches up.
