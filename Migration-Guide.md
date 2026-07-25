# Migration Guide

Effortlessly transition your KV Manager database to the latest version. This comprehensive guide ensures a smooth, reliable upgrade path, keeping your deployment at the cutting edge of performance and functionality. Upgrading to the latest version unlocks proactive observability and automated alerting capabilities.

## Automated In-App Migrations (Recommended)

KV Manager includes an **automated migration system** with an in-app upgrade banner:

1. **Launch the app** - When schema updates are available, a yellow banner appears at the top of the page
2. **Click "Upgrade Now"** - The system automatically applies all pending migrations
3. **Done!** - A green success banner confirms the upgrade completed

The automated system:
- Detects legacy installations and handles them automatically
- Tracks applied migrations in a `schema_version` table
- Is idempotent (safe to run multiple times)
- Shows detailed error messages if something goes wrong

## Do I Need to Migrate?

If you deployed KV Manager **from an older deployment**, you may need to run migrations. The in-app upgrade banner will automatically detect this.

If you're installing KV Manager for the first time, **no migration is needed** - just use the main `schema.sql`.

## Manual Migration (Alternative)

If you prefer to run migrations manually via command line, or if the in-app upgrade isn't accessible:

```bash
wrangler d1 execute kv-manager-metadata --remote --file=worker/migrations/apply_all_migrations.sql
```

This script is **idempotent** and safe to run multiple times. If tables/columns already exist, the migration will handle it gracefully.

## What Gets Migrated?

The migration system tracks five migrations:

### Version 1: Initial Schema

Base schema with namespaces, key_metadata, audit_log, and bulk_jobs tables.

### Version 2: Job Audit Events

Adds the `job_audit_events` table for tracking job lifecycle events (started, progress milestones, completed, etc.). This powers the Job History UI's event timeline feature.

### Version 3: Webhooks

Adds the `webhooks` table for external observability notifications.

### Version 4: Namespace Colors

Adds the `namespace_colors` table for visual namespace organization with color tags.

### Version 5: Key Colors

Adds the `key_colors` table for visual key organization with color tags.

### Version 6: Webhooks Add Name

Adds the `name` column to the `webhooks` table to better identify configured webhooks.

### Version 7: Monitoring Tables

Adds monitoring tables to unlock proactive observability and automated alerting capabilities.

---

For detailed SQL of each migration, see `worker/utils/migrations.ts` in the source code.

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

Check the schema_version table to see applied migrations:

```bash
wrangler d1 execute kv-manager-metadata --remote --command="SELECT * FROM schema_version"
```

You should see entries for each applied migration version (1-5).

## Troubleshooting

### Banner not showing when expected

- Refresh the page to re-check migration status
- Check the browser console for API errors

### "Upgrade Now" fails

- Check the error message displayed in the banner
- Verify D1 database binding is correctly configured
- Try the manual migration command as a fallback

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

| Version | Name | Description |
|---------|------|-------------|
| 1 | initial_schema | Base schema with namespaces, key_metadata, audit_log, bulk_jobs |
| 2 | job_audit_events | Job lifecycle event tracking |
| 3 | webhooks | External observability notifications |
| 4 | namespace_colors | Visual namespace organization |
| 5 | key_colors | Visual key organization |
| 6 | webhooks_add_name | Add name column to webhooks |
| 7 | monitoring_tables | Proactive observability and automated alerting capabilities |

*Note: This table reflects the core initial migrations. Additional migrations may be applied automatically.*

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

