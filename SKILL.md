---
name: db-migrate
description: Detect and execute database schema migrations for Railway Postgres. Use this skill whenever the codebase has schema changes (new tables, dropped tables, altered columns) that need to be applied to the deployed database, when the user mentions "migrate", "migration", "schema drift", "sync the db", or "update the database schema". Also trigger when you notice CREATE TABLE or DROP TABLE statements in init_db() that differ from what's deployed.
---

# Database Migration Skill

Detect schema drift between the codebase and a deployed Railway Postgres database, then execute migrations with user confirmation.

## Prerequisites

- Railway CLI installed and authenticated (`railway whoami`)
- The `use-railway` skill must be available (it provides `railway ssh` and `psql` connectivity patterns)
- The project must be linked (`railway status`) or the user provides a Railway URL

## Workflow

### Step 1: Discover deployed schema

Connect to the Railway Postgres database and dump the current schema. Use `railway ssh` to run psql, following the same pattern as the `use-railway` skill's `dal.py`:

```bash
railway ssh --service Postgres --native -- "PAGER='' psql \$DATABASE_URL -P pager=off -t -A -c \"SELECT table_name FROM information_schema.tables WHERE table_schema = 'public' ORDER BY table_name\"" 2>/dev/null
```

For each table, also fetch its column definitions:

```bash
railway ssh --service Postgres --native -- "PAGER='' psql \$DATABASE_URL -P pager=off -t -A -c \"SELECT column_name, data_type, is_nullable, column_default FROM information_schema.columns WHERE table_schema = 'public' AND table_name = '<TABLE>' ORDER BY ordinal_position\"" 2>/dev/null
```

Record the full deployed schema: tables, columns, types, defaults, constraints.

### Step 2: Discover expected schema from codebase

Search the codebase for schema definitions:
- Look for `CREATE TABLE` statements (in `init_db()`, migration files, SQL files, etc.)
- Look for ORM model definitions (SQLAlchemy, Django, etc.) if applicable
- Parse the expected tables, columns, types, and constraints

Build a side-by-side comparison of deployed vs expected.

### Step 3: Compute migration diff

Compare deployed and expected schemas. Categorize changes:

- **Tables to create**: exist in code but not in the database
- **Tables to drop**: exist in the database but not in code
- **Columns to add**: exist in code's table definition but not in the deployed table
- **Columns to drop**: exist in the deployed table but not in code's definition
- **Columns to alter**: type or constraint mismatches

Present the diff to the user in a clear format:

```
Migration Plan:
  + CREATE TABLE users (id, name, ...)
  - DROP TABLE profile_snapshots
  ~ ALTER TABLE health_records ADD COLUMN new_col TEXT
```

### Step 4: Check for data loss

For any destructive operations (DROP TABLE, DROP COLUMN), query row counts:

```bash
railway ssh --service Postgres --native -- "PAGER='' psql \$DATABASE_URL -P pager=off -t -A -c \"SELECT COUNT(*) FROM <table>\"" 2>/dev/null
```

If a table or column being dropped contains data, **stop and warn the user**:

```
WARNING: Table "profile_snapshots" has 42 rows. Dropping it will delete all data.
Do you want to proceed?
```

Use AskUserQuestion to get explicit confirmation before proceeding with any data-destructive operation. If the table is empty, note it but proceed without blocking.

### Step 5: Execute migration

Generate the SQL migration statements and execute them one by one via `railway ssh`. Use a single transaction where possible:

```bash
railway ssh --service Postgres --native -- "PAGER='' psql \$DATABASE_URL -P pager=off -c \"BEGIN; <SQL>; COMMIT;\"" 2>/dev/null
```

For multi-statement migrations, wrap in a transaction:

```sql
BEGIN;
DROP TABLE IF EXISTS profile_snapshots;
CREATE TABLE IF NOT EXISTS users (...);
COMMIT;
```

If any statement fails, the transaction rolls back automatically. Report the error to the user.

### Step 6: Verify

After execution, re-run the schema discovery from Step 1 and confirm that deployed schema now matches expected schema. Report the result.

## Railway Auth Fallback

The agent's shell session may have a stale OAuth token even when the user is logged in on their end. If any `railway` command fails with "Unauthorized" or "failed to refresh OAuth token":

1. **Do NOT attempt `railway login`** — it requires interactive input that the agent cannot provide.
2. **Fall back to user execution**: show the user the exact commands to run prefixed with `!` so they execute in the same session. For example:

```
I can't authenticate with Railway from my shell. Please run these commands:

! railway ssh --service Postgres --native -- "PAGER='' psql \$DATABASE_URL -P pager=off -c 'BEGIN; DROP TABLE IF EXISTS old_table; CREATE TABLE new_table (...); COMMIT;'"
```

3. After the user runs the command, verify the result by asking them to run the schema check query too.

## Important Safety Rules

1. **Never drop tables with data without explicit user confirmation**
2. **Always use transactions** so failed migrations roll back cleanly
3. **Show the full SQL** before executing so the user can review
4. **Re-verify after execution** to confirm the migration succeeded
