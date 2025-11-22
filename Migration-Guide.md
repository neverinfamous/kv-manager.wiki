# Migration Guide

This guide helps you migrate your KV Manager database to work with the latest version.

## Do I Need to Migrate?

If you deployed KV Manager **before November 22, 2025**, you need to run the migration.

If you're installing KV Manager for the first time, **no migration is needed** - just use the main `schema.sql`.

## Quick Migration

Run the migration script:

```bash
wrangler d1 execute kv-manager-metadata --remote --file=worker/migrations/apply_all_migrations.sql
```

This script is **idempotent** and safe to run multiple times. If tables/columns already exist, the migration will handle it gracefully.

## What Gets Migrated?

The migration script (`apply_all_migrations.sql`) applies three migrations:

### Migration 001: Job Audit Events Table

Adds the `job_audit_events` table for tracking job lifecycle events (started, progress milestones, completed, etc.). This powers the Job History UI's event timeline feature.

**Details:**
- Creates table with `IF NOT EXISTS` (safe to re-run)
- Creates indexes for efficient querying by job_id and user_email

**SQL:**
```sql
CREATE TABLE IF NOT EXISTS job_audit_events (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  job_id TEXT NOT NULL,
  event_type TEXT NOT NULL,
  timestamp TEXT NOT NULL,
  user_email TEXT,
  metadata TEXT,
  FOREIGN KEY (job_id) REFERENCES bulk_jobs(job_id)
);

CREATE INDEX IF NOT EXISTS idx_job_audit_events_job_id ON job_audit_events(job_id);
CREATE INDEX IF NOT EXISTS idx_job_audit_events_user_email ON job_audit_events(user_email);
```

### Migration 002: Progress Tracking Columns

Adds `current_key` and `percentage` columns to the `bulk_jobs` table for real-time progress tracking.

**Details:**
- Adds columns if they don't exist
- Note: SQLite will error if columns already exist, but this is harmless (see Troubleshooting)

**SQL:**
```sql
ALTER TABLE bulk_jobs ADD COLUMN current_key TEXT;
ALTER TABLE bulk_jobs ADD COLUMN percentage INTEGER DEFAULT 0;
```

### Migration 003: Metadata Column for Batch Operations

Adds `metadata` column to the `bulk_jobs` table to support batch operations (e.g., batch R2 backup/restore) that need to store multiple namespace IDs.

**Details:**
- Adds the `metadata` TEXT column to store JSON data
- Required for batch namespace R2 backup and restore features

**SQL:**
```sql
ALTER TABLE bulk_jobs ADD COLUMN metadata TEXT;
```

## Step-by-Step Migration

### 1. Backup Your Data (Optional but Recommended)

Export your audit logs and job history if desired:

```bash
# Export to CSV (if you've customized the schema)
wrangler d1 execute kv-manager-metadata --remote --command="SELECT * FROM bulk_jobs" > jobs_backup.csv
```

### 2. Run the Migration

**For production:**
```bash
wrangler d1 execute kv-manager-metadata --remote --file=worker/migrations/apply_all_migrations.sql
```

**For local development:**
```bash
wrangler d1 execute kv-manager-metadata-dev --local --file=worker/migrations/apply_all_migrations.sql
```

### 3. Verify Migration Success

Check that the tables and columns exist:

```bash
# Check job_audit_events table
wrangler d1 execute kv-manager-metadata --remote --command="SELECT COUNT(*) FROM job_audit_events"

# Check bulk_jobs columns (should include current_key, percentage, and metadata)
wrangler d1 execute kv-manager-metadata --remote --command="PRAGMA table_info(bulk_jobs)"
```

You should see `current_key`, `percentage`, and `metadata` in the bulk_jobs columns list.

## Troubleshooting

### Error: "duplicate column name"

This is expected if you run migrations 002 or 003 twice. The columns already exist, and the error is harmless. The migration is complete.

**Solution:** Verify columns exist:

```bash
wrangler d1 execute kv-manager-metadata --remote --command="PRAGMA table_info(bulk_jobs)"
```

Look for `current_key`, `percentage`, and `metadata`.

### Error: "table job_audit_events already exists"

This won't happen because we use `CREATE TABLE IF NOT EXISTS`, but if you see it, the table already exists and the migration is complete.

### Windows File Handle Errors

If you encounter file handle errors on Windows when running migrations with `--file`, you can run individual migrations using `--command` instead:

```bash
wrangler d1 execute kv-manager-metadata --remote --command="ALTER TABLE bulk_jobs ADD COLUMN metadata TEXT;"
```

### Migration Doesn't Apply

**Problem:** Migration runs but changes don't appear

**Possible Causes:**
- Wrong database name
- Using `--local` instead of `--remote` (or vice versa)

**Solution:** Verify database name:

```bash
wrangler d1 list
```

Ensure you're using the correct database name and flag (`--remote` for production, `--local` for development).

## Individual Migrations

If you need to apply migrations individually:

### Migration 001 Only

```bash
wrangler d1 execute kv-manager-metadata --remote --file=worker/migrations/001_job_audit_events.sql
```

### Migration 002 Only

```bash
wrangler d1 execute kv-manager-metadata --remote --file=worker/migrations/002_progress_tracking.sql
```

### Migration 003 Only

```bash
wrangler d1 execute kv-manager-metadata --remote --file=worker/migrations/003_batch_metadata.sql
```

## Rollback (Not Recommended)

Migrations are **not reversible** without data loss. If you need to rollback:

1. Drop the new columns (will lose data):
```sql
-- Not supported in SQLite without recreating table
```

2. Or, recreate the database from scratch:
```bash
wrangler d1 execute kv-manager-metadata --remote --file=worker/schema.sql
```

**Warning:** This will delete all audit logs and job history!

## Docker Users

If you're running KV Manager in Docker:

1. The Docker container doesn't include Wrangler
2. Run migrations from your local machine with Wrangler installed
3. Restart the Docker container after migration

## Fresh Installation

If you're installing KV Manager for the first time, skip migrations and use the main schema:

```bash
wrangler d1 execute kv-manager-metadata --remote --file=worker/schema.sql
```

This includes all migrations already.

## Migration History

| Migration | Date | Description |
|-----------|------|-------------|
| 001 | 2025-11-20 | Job audit events table |
| 002 | 2025-11-21 | Progress tracking columns |
| 003 | 2025-11-22 | Batch operations metadata |

## Need Help?

If you encounter any issues with the migration, please open an issue on GitHub with:
- The error message
- Your database binding name
- Whether you're running in production (`--remote`) or development (`--local`)
- Output of `wrangler d1 list`

## Next Steps

- **[[Installation]]** - Set up KV Manager
- **[[Production Deployment]]** - Deploy to production
- **[[Troubleshooting]]** - Common issues

