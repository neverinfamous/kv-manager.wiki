# Database Schema

This document outlines the architecture of KV Manager's D1 (SQLite) database. The schema is designed for metadata storage, audit logging, and bulk job tracking.

## Overview

KV Manager uses Cloudflare D1 (SQLite) to store:

- Custom metadata and tags
- Audit logs
- Bulk job tracking
- Job lifecycle events
- Namespace statistics

**Database Name:** `kv-manager-metadata`

## Tables

### key_metadata

Stores custom metadata and tags for keys.

```sql
CREATE TABLE key_metadata (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  namespace_id TEXT NOT NULL,
  key_name TEXT NOT NULL,
  custom_metadata TEXT,
  tags TEXT,
  created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(namespace_id, key_name)
);

CREATE INDEX idx_key_metadata_namespace ON key_metadata(namespace_id);
CREATE INDEX idx_key_metadata_key ON key_metadata(key_name);
CREATE INDEX idx_key_metadata_tags ON key_metadata(tags);
```

**Columns:**

- `id` - Auto-increment primary key
- `namespace_id` - Cloudflare KV namespace ID
- `key_name` - Key name (up to 512 bytes)
- `custom_metadata` - JSON string (unlimited size)
- `tags` - JSON array of tags
- `created_at` - When metadata was created
- `updated_at` - When metadata was last modified

**Example Row:**

```sql
INSERT INTO key_metadata VALUES (
  1,
  'a1b2c3d4e5f6g7h8',
  'user:123',
  '{"email":"user@example.com","role":"admin"}',
  '["production","active"]',
  '2025-11-22T10:00:00.000Z',
  '2025-11-22T10:00:00.000Z'
);
```

**Usage:**

- Search by key name
- Filter by tags
- Query custom metadata
- Track metadata changes

### audit_log

Tracks all operations performed in KV Manager.

```sql
CREATE TABLE audit_log (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  timestamp TEXT NOT NULL,
  user_email TEXT NOT NULL,
  namespace_id TEXT NOT NULL,
  key_name TEXT,
  operation TEXT NOT NULL,
  details TEXT,
  job_id TEXT
);

CREATE INDEX idx_audit_log_timestamp ON audit_log(timestamp);
CREATE INDEX idx_audit_log_user ON audit_log(user_email);
CREATE INDEX idx_audit_log_namespace ON audit_log(namespace_id);
CREATE INDEX idx_audit_log_operation ON audit_log(operation);
CREATE INDEX idx_audit_log_job ON audit_log(job_id);
```

**Columns:**

- `id` - Auto-increment primary key
- `timestamp` - When operation occurred (ISO 8601)
- `user_email` - Email from JWT token
- `namespace_id` - Affected namespace
- `key_name` - Affected key (NULL for namespace ops)
- `operation` - Operation type (create, update, delete, etc.)
- `details` - JSON string with operation details
- `job_id` - Link to bulk_jobs table (NULL for individual ops)

**Example Row:**

```sql
INSERT INTO audit_log VALUES (
  1,
  '2025-11-22T10:00:00.000Z',
  'user@example.com',
  'a1b2c3d4e5f6g7h8',
  'user:123',
  'create',
  '{"ttl":3600,"has_metadata":true}',
  NULL
);
```

**Operation Types:**

- `create` - Key created
- `update` - Key modified
- `delete` - Key deleted
- `bulk_delete` - Bulk deletion
- `bulk_copy` - Bulk copy
- `bulk_ttl_update` - Bulk TTL update
- `bulk_tag` - Bulk tag operation
- `import` - Import operation
- `export` - Export operation
- `r2_backup` - R2 backup
- `r2_restore` - R2 restore
- `namespace_create` - Namespace created
- `namespace_rename` - Namespace renamed
- `namespace_delete` - Namespace deleted
- `threshold_create` - Threshold created
- `threshold_update` - Threshold updated
- `threshold_delete` - Threshold deleted

### bulk_jobs

Tracks bulk operation progress and status.

```sql
CREATE TABLE bulk_jobs (
  job_id TEXT PRIMARY KEY,
  user_email TEXT NOT NULL,
  namespace_id TEXT NOT NULL,
  operation_type TEXT NOT NULL,
  status TEXT NOT NULL,
  total_keys INTEGER NOT NULL DEFAULT 0,
  processed_keys INTEGER NOT NULL DEFAULT 0,
  error_count INTEGER NOT NULL DEFAULT 0,
  current_key TEXT,
  percentage INTEGER NOT NULL DEFAULT 0,
  started_at TEXT NOT NULL,
  completed_at TEXT,
  metadata TEXT
);

CREATE INDEX idx_bulk_jobs_user ON bulk_jobs(user_email);
CREATE INDEX idx_bulk_jobs_namespace ON bulk_jobs(namespace_id);
CREATE INDEX idx_bulk_jobs_status ON bulk_jobs(status);
CREATE INDEX idx_bulk_jobs_started ON bulk_jobs(started_at);
```

**Columns:**

- `job_id` - Unique job identifier (e.g., "job_abc123")
- `user_email` - User who started the job
- `namespace_id` - Target namespace
- `operation_type` - Type of operation
- `status` - Current status (queued, running, completed, failed)
- `total_keys` - Total number of keys to process
- `processed_keys` - Number of keys processed so far
- `error_count` - Number of errors encountered
- `current_key` - Key currently being processed
- `percentage` - Progress percentage (0-100)
- `started_at` - When job started
- `completed_at` - When job finished (NULL if still running)
- `metadata` - JSON string with additional job data

**Example Row:**

```sql
INSERT INTO bulk_jobs VALUES (
  'job_abc123',
  'user@example.com',
  'a1b2c3d4e5f6g7h8',
  'export',
  'completed',
  1000,
  1000,
  2,
  'user:1000',
  100,
  '2025-11-22T10:00:00.000Z',
  '2025-11-22T10:20:00.000Z',
  '{"format":"json","fileSize":1048576}'
);
```

**Status Values:**

- `queued` - Waiting to start
- `running` - Currently processing
- `completed` - Finished successfully
- `failed` - Failed with errors

**Operation Types:**

- `export` - Export namespace
- `import` - Import keys
- `bulk_copy` - Copy keys
- `bulk_delete` - Delete keys
- `bulk_ttl_update` - Update TTLs
- `bulk_tag` - Tag operations
- `r2_backup` - R2 backup
- `r2_restore` - R2 restore
- `batch_r2_backup` - Batch R2 backup
- `batch_r2_restore` - Batch R2 restore

### job_audit_events

Tracks lifecycle events for bulk jobs.

```sql
CREATE TABLE job_audit_events (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  job_id TEXT NOT NULL,
  event_type TEXT NOT NULL,
  timestamp TEXT NOT NULL,
  user_email TEXT,
  metadata TEXT,
  FOREIGN KEY (job_id) REFERENCES bulk_jobs(job_id)
);

CREATE INDEX idx_job_audit_events_job_id ON job_audit_events(job_id);
CREATE INDEX idx_job_audit_events_user_email ON job_audit_events(user_email);
CREATE INDEX idx_job_audit_events_timestamp ON job_audit_events(timestamp);
```

**Columns:**

- `id` - Auto-increment primary key
- `job_id` - Foreign key to bulk_jobs
- `event_type` - Type of event
- `timestamp` - When event occurred
- `user_email` - User email (optional)
- `metadata` - JSON string with event details

**Example Rows:**

```sql
-- Job started
INSERT INTO job_audit_events VALUES (
  1,
  'job_abc123',
  'started',
  '2025-11-22T10:00:00.000Z',
  'user@example.com',
  '{"total_keys":1000}'
);

-- 25% progress
INSERT INTO job_audit_events VALUES (
  2,
  'job_abc123',
  'progress_25',
  '2025-11-22T10:05:00.000Z',
  'user@example.com',
  '{"processed":250,"total":1000,"errors":0}'
);

-- Job completed
INSERT INTO job_audit_events VALUES (
  3,
  'job_abc123',
  'completed',
  '2025-11-22T10:20:00.000Z',
  'user@example.com',
  '{"processed":1000,"total":1000,"errors":2}'
);
```

**Event Types:**

- `started` - Job began
- `progress_25` - 25% complete
- `progress_50` - 50% complete
- `progress_75` - 75% complete
- `completed` - Job finished successfully
- `failed` - Job failed

### namespace_metadata

Stores namespace-level statistics and metadata.

```sql
CREATE TABLE namespace_metadata (
  namespace_id TEXT PRIMARY KEY,
  first_accessed TEXT NOT NULL,
  last_accessed TEXT NOT NULL,
  key_count INTEGER DEFAULT 0,
  last_backup TEXT,
  notes TEXT
);

CREATE INDEX idx_namespace_metadata_last_accessed ON namespace_metadata(last_accessed);
```

**Columns:**

- `namespace_id` - Cloudflare KV namespace ID
- `first_accessed` - When namespace was first accessed
- `last_accessed` - When namespace was last accessed
- `key_count` - Approximate key count (cached)
- `last_backup` - When last backup was created
- `notes` - Optional notes (JSON)

**Example Row:**

```sql
INSERT INTO namespace_metadata VALUES (
  'a1b2c3d4e5f6g7h8',
  '2025-11-01T12:00:00.000Z',
  '2025-11-22T10:00:00.000Z',
  1000,
  '2025-11-22T02:00:00.000Z',
  '{"environment":"production","owner":"team@example.com"}'
);
```

### monitoring_thresholds

Defines metrics and trigger conditions for namespace monitoring.

```sql
CREATE TABLE monitoring_thresholds (
  id TEXT PRIMARY KEY,
  namespace_id TEXT NOT NULL,
  metric TEXT NOT NULL,
  operator TEXT NOT NULL,
  value INTEGER NOT NULL,
  severity TEXT NOT NULL,
  enabled INTEGER DEFAULT 1,
  created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_monitoring_thresholds_namespace ON monitoring_thresholds(namespace_id);
```

**Columns:**

- `id` - Unique threshold identifier
- `namespace_id` - Target namespace
- `metric` - Metric to monitor (e.g., storage, read_latency)
- `operator` - Comparison operator (>, <, ==)
- `value` - Threshold value
- `severity` - Alert severity (info, warning, critical)
- `enabled` - Boolean toggle (1 or 0)
- `created_at` - Creation timestamp
- `updated_at` - Last update timestamp

**Example Row:**

```sql
INSERT INTO monitoring_thresholds VALUES (
  'thresh_abc123',
  'a1b2c3d4e5f6g7h8',
  'read_latency',
  '>',
  1000,
  'critical',
  1,
  '2025-11-22T10:00:00.000Z',
  '2025-11-22T10:00:00.000Z'
);
```

### monitoring_state

Tracks the active alerts and state of each defined threshold.

```sql
CREATE TABLE monitoring_state (
  threshold_id TEXT PRIMARY KEY,
  status TEXT NOT NULL,
  last_triggered_at TEXT,
  resolved_at TEXT,
  current_value INTEGER,
  FOREIGN KEY (threshold_id) REFERENCES monitoring_thresholds(id)
);
```

**Columns:**

- `threshold_id` - Foreign key to monitoring_thresholds
- `status` - Current status (ok, triggered, resolved)
- `last_triggered_at` - Timestamp of last breach
- `resolved_at` - Timestamp of resolution
- `current_value` - Most recent metric value

**Example Row:**

```sql
INSERT INTO monitoring_state VALUES (
  'thresh_abc123',
  'triggered',
  '2025-11-22T10:05:00.000Z',
  NULL,
  1250
);
```

## Relationships

```
bulk_jobs ─────┐
               │
               ├──< job_audit_events (job_id)
               │
               └──< audit_log (job_id)

key_metadata ──< (namespace_id, key_name) unique

namespace_metadata ──< (namespace_id) unique
```

## Indexes

All indexes are created for query performance:

**key_metadata:**

- `idx_key_metadata_namespace` - Queries by namespace
- `idx_key_metadata_key` - Search by key name
- `idx_key_metadata_tags` - Filter by tags

**audit_log:**

- `idx_audit_log_timestamp` - Date range queries
- `idx_audit_log_user` - User-specific logs
- `idx_audit_log_namespace` - Namespace logs
- `idx_audit_log_operation` - Filter by operation type
- `idx_audit_log_job` - Link to jobs

**bulk_jobs:**

- `idx_bulk_jobs_user` - User's jobs
- `idx_bulk_jobs_namespace` - Namespace jobs
- `idx_bulk_jobs_status` - Filter by status
- `idx_bulk_jobs_started` - Sort by start time

**job_audit_events:**

- `idx_job_audit_events_job_id` - Job events
- `idx_job_audit_events_user_email` - User events
- `idx_job_audit_events_timestamp` - Time-based queries

**namespace_metadata:**

- `idx_namespace_metadata_last_accessed` - Recently accessed

## Common Queries

### Get Key Metadata

```sql
SELECT custom_metadata, tags
FROM key_metadata
WHERE namespace_id = ? AND key_name = ?;
```

### Search Keys by Tag

```sql
SELECT namespace_id, key_name, tags
FROM key_metadata
WHERE tags LIKE '%"production"%';
```

### Get Namespace Audit Log

```sql
SELECT *
FROM audit_log
WHERE namespace_id = ?
ORDER BY timestamp DESC
LIMIT 100 OFFSET 0;
```

### Get User's Jobs

```sql
SELECT *
FROM bulk_jobs
WHERE user_email = ?
ORDER BY started_at DESC
LIMIT 50 OFFSET 0;
```

### Get Job Events

```sql
SELECT *
FROM job_audit_events
WHERE job_id = ?
ORDER BY timestamp ASC;
```

### Get Job with Events

```sql
SELECT
  j.*,
  e.event_type,
  e.timestamp AS event_timestamp,
  e.metadata AS event_metadata
FROM bulk_jobs j
LEFT JOIN job_audit_events e ON j.job_id = e.job_id
WHERE j.job_id = ?
ORDER BY e.timestamp ASC;
```

## Data Types

### JSON Columns

Several columns store JSON data:

**key_metadata.custom_metadata:**

```json
{
  "email": "user@example.com",
  "role": "admin",
  "preferences": {
    "theme": "dark"
  }
}
```

**key_metadata.tags:**

```json
["production", "active", "v2"]
```

**bulk_jobs.metadata:**

```json
{
  "format": "json",
  "collision": "overwrite",
  "targetNamespaceId": "xyz789"
}
```

**job_audit_events.metadata:**

```json
{
  "processed": 500,
  "total": 1000,
  "errors": 2,
  "percentage": 50
}
```

## Schema Versioning

### Migrations

Migration scripts in `worker/migrations/`:

- `001_job_audit_events.sql` - Add job_audit_events table
- `002_progress_tracking.sql` - Add current_key, percentage columns
- `003_batch_metadata.sql` - Add metadata column to bulk_jobs

**Apply all migrations:**

```bash
wrangler d1 execute kv-manager-metadata --remote --file=worker/migrations/apply_all_migrations.sql
```

See **[[Migration Guide]]** for details.

## Database Limits

### D1 Limits

- **Database size:** Up to 10 GB (Paid Plan) / 500 MB (Free Plan)
- **Rows per table:** No limit
- **Query timeout:** 30 seconds
- **Concurrent queries:** High concurrency limits
- **Queries per second:** Scales automatically

See [Cloudflare D1 documentation](https://developers.cloudflare.com/d1/platform/limits/) for current limits.

### Practical Limits

**Recommended:**

- **key_metadata:** <1 million rows
- **audit_log:** <10 million rows (archive old entries)
- **bulk_jobs:** <100,000 rows
- **job_audit_events:** <500,000 rows

**Performance:**

- Queries with indexes: <10ms
- Full table scans: <1 second (for small tables)
- Complex joins: <100ms

## Maintenance

### Archive Old Data

**Audit logs older than 1 year:**

```sql
DELETE FROM audit_log
WHERE timestamp < datetime('now', '-1 year');
```

**Completed jobs older than 90 days:**

```sql
DELETE FROM bulk_jobs
WHERE status IN ('completed', 'failed')
AND completed_at < datetime('now', '-90 days');
```

**Orphaned job events:**

```sql
DELETE FROM job_audit_events
WHERE job_id NOT IN (SELECT job_id FROM bulk_jobs);
```

### Vacuum Database

Reclaim space after deletions:

```sql
VACUUM;
```

**Run via Wrangler:**

```bash
wrangler d1 execute kv-manager-metadata --remote --command="VACUUM"
```

### Analyze Tables

Update statistics for query optimizer:

```sql
ANALYZE;
```

## Backup and Restore

### Export Database

```bash
# Export to SQL file
wrangler d1 export kv-manager-metadata --output backup.sql
```

### Import Database

```bash
# Import from SQL file
wrangler d1 import kv-manager-metadata --file backup.sql
```

### Selective Export

```bash
# Export specific table
wrangler d1 execute kv-manager-metadata --remote --command="SELECT * FROM audit_log" > audit_log_backup.csv
```

## Best Practices

### Performance

- **Use indexes** - All foreign keys and frequently queried columns
- **Limit results** - Always use LIMIT and OFFSET for pagination
- **Avoid full scans** - Use WHERE clauses with indexed columns
- **Batch writes** - Group multiple INSERTs in transactions

### Data Integrity

- **Unique constraints** - Prevent duplicate metadata entries
- **Foreign keys** - Ensure referential integrity
- **Timestamps** - Always use ISO 8601 format
- **JSON validation** - Validate before INSERT/UPDATE

### Maintenance

- **Archive old data** - Regularly clean up audit logs and jobs
- **Monitor size** - Track database growth
- **Backup regularly** - Export database monthly
- **Test migrations** - Always test in development first

## Troubleshooting

### Table Not Found

```bash
# Verify tables exist
wrangler d1 execute kv-manager-metadata --remote --command="SELECT name FROM sqlite_master WHERE type='table'"
```

### Slow Queries

```bash
# Check query plan
wrangler d1 execute kv-manager-metadata --remote --command="EXPLAIN QUERY PLAN SELECT * FROM key_metadata WHERE namespace_id = 'abc123'"
```

### Database Full

- Archive old data
- Vacuum database
- Consider multiple databases

## Next Steps

- **[[Architecture]]** - How D1 integrates with KV Manager
- **[[Migration Guide]]** - Upgrading database schema
- **[[API Reference]]** - API endpoints that use D1
- **[[Troubleshooting]]** - Database-related issues
