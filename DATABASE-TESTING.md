# Database testing example (Civic Ledger)

Prepared Saturday, December 5, 2026, America/New_York.

The Multi Media posting does not name "database testing" as a required line item. This file is included because Civic Ledger has real Postgres checks, and they are a fair way to show white-box and data testing in SQL. All examples come from `Zacharon/civic-ledger` on current `main`. Fixture passwords from the test file are replaced here with placeholders.

Live Map also depends on `pg` and PGlite in `package.json` for some stored USGS work, but the examples below are the Civic Ledger role and migration tests, which are the clearest SQL assertions.

## Where this lives

- Role and privilege tests: `test-pg/roles.pgtest.ts`
- Migration tests: `test-pg/migrations.pgtest.ts`
- Related unit tests: `packages/db/test/*.test.ts` (6 files, including `migrations.test.ts`, `client-readonly.test.ts`, and `readonly-attestation.test.ts`)
- How to run: `pnpm test:pg` (root `package.json`, config `vitest.pg.config.ts`)
- Dated result, not re-run today: [PR #23](https://github.com/Zacharon/civic-ledger/pull/23) recorded `test:pg 91/91` on November 18, 2026

The tests create a temporary Postgres database, apply migrations, load the fictional dev seed, and then run SQL as different roles. They do not use production credentials.

## What is checked

### 1. A read-only role can read, and cannot write

The test installs the project's `scripts/db/roles.sql`, then creates a login role in `civic_readonly` (and a loader role in `civic_ingest`) with fixture passwords. As the reader it expects:

```sql
select count(*)::int as n from person;
select count(*)::int as n from ingest_run;
select count(*)::int as n from person_card;
select count(*)::int as n from person_card_scorecard;
```

Each count must be greater than zero on the seeded database.

These statements must fail with SQLSTATE `42501` (insufficient privilege), even after `begin read write` so that `default_transaction_read_only` is not the only guard:

```sql
insert into source (id, name, url, license, description)
  values ('x', 'x', 'https://x', 'x', 'x');
update person set full_name = 'Changed';
delete from person;
truncate person cascade;
refresh materialized view concurrently person_card;
create table scratch (id int);
drop table person cascade;
alter table person add column nope int;
select * from drizzle.__drizzle_migrations;
```

A rejected `update person set full_name = 'Changed'` must also leave the table unchanged:

```sql
select count(*)::int as n from person where full_name = 'Changed';
-- expected: n = 0
```

### 2. The ingest role can load data, but cannot change the schema

The ingest login may write rows and refresh the `person_card` read model. It must still get `42501` for:

```sql
create table scratch (id int);
drop table person cascade;
truncate person cascade;
alter table person add column nope int;
```

The login roles must not be superuser and must not have `CREATEDB` or `CREATEROLE`:

```sql
select r.rolname, r.rolsuper, r.rolcreatedb, r.rolcreaterole
  from pg_roles r
 where r.rolname in ('civic_web', 'civic_loader', 'civic_readonly', 'civic_ingest')
   and (r.rolsuper or r.rolcreatedb or r.rolcreaterole);
-- expected: no rows
```

### 3. Migrations apply cleanly and can be re-applied

From `test-pg/migrations.pgtest.ts`:

```sql
select count(*)::int as n from drizzle.__drizzle_migrations;
select matviewname as name
  from pg_matviews
 where schemaname = 'public';
```

After a full migrate, re-running migrations must not change the migration count. The public schema must include materialized views `person_card` and `person_card_scorecard`. A second test starts from the previous migration journal, inserts a fictional person (`avery-ashvale-x000001` in the test), applies the remaining migration, and checks that `person_card` can be refreshed for that slug.

## Why this matters for a QA review

These are white-box checks against the real schema and roles: can the web role read, can it write, does a failed write change data, and do migrations stay repeatable. That is closer to "database testing" than a UI-only pass, and it is still only on Zachary's own project, with fictional seed data.

[PR #23](https://github.com/Zacharon/civic-ledger/pull/23) also added a migration verification block (0009) and Postgres tests that refuse drift (wrong-column index, same-name foreign key with another definition, extra column) and leave the database unchanged. Those tests are in the `test-pg` suite; this file does not copy their full source.
