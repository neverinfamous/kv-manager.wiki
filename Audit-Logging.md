# Audit Logging

Gain absolute visibility and ensure rigorous compliance with KV Manager's comprehensive audit logging. Track, analyze, and secure every operation with enterprise-grade precision.

## Overview

Audit logging provides comprehensive tracking of all operations performed in KV Manager:
- **All operations tracked** - Create, update, delete, bulk operations
- **User attribution** - Every operation links to user email (from JWT)
- **Namespace-specific** - View audit log per namespace
- **User-specific** - View all operations by user
- **CSV export** - Download logs for external analysis
- **Filtering** - Filter by operation type, date range
- **Compliance** - Meet audit and compliance requirements

## What Gets Logged

### Individual Key Operations

**Create operations:**
- Key name
- Namespace ID
- User email
- Timestamp
- Initial TTL (if set)
- Whether metadata/tags were added

**Update operations:**
- Key name
- Fields changed (value, TTL, metadata, tags)
- Old and new values (summary)
- User email
- Timestamp

**Delete operations:**
- Key name
- User email
- Timestamp
- Whether key had metadata/tags

### Bulk Operations

**Bulk delete:**
- Number of keys deleted
- Namespace ID
- User email
- Job ID (link to Job History)
- Timestamp
- Keys affected (summary)

**Bulk copy:**
- Number of keys copied
- Source and destination namespaces
- User email
- Job ID
- Timestamp

**Bulk TTL update:**
- Number of keys updated
- New TTL value
- Namespace ID
- User email
- Job ID
- Timestamp

**Bulk tag operations:**
- Number of keys affected
- Operation type (add/remove/replace)
- Tags involved
- Namespace ID
- User email
- Job ID
- Timestamp

### Import/Export Operations

**Export:**
- Namespace ID
- Format (JSON/NDJSON)
- Number of keys exported
- User email
- Job ID
- Timestamp

**Import:**
- Namespace ID
- Number of keys imported
- Collision strategy
- User email
- Job ID
- Timestamp
- Number of keys skipped/overwritten

### R2 Operations

**R2 backup:**
- Namespace ID
- Backup path in R2
- Format
- Number of keys
- User email
- Job ID
- Timestamp

**R2 restore:**
- Namespace ID
- Backup path used
- Number of keys restored
- User email
- Job ID
- Timestamp

### Namespace Operations

**Create namespace:**
- Namespace name and ID
- User email
- Timestamp

**Rename namespace:**
- Old and new names
- Namespace ID
- User email
- Timestamp

**Delete namespace:**
- Namespace name and ID
- Number of keys deleted
- User email
- Timestamp

### Threshold Operations

**Create / Update / Delete Threshold:**
- Threshold ID and configuration
- User email
- Timestamp
- Action (create, update, delete)

**Threshold Breach Detected:**
- Threshold ID and condition
- Current metric value vs threshold
- Timestamp
- State transition details

## Accessing Audit Logs

### Namespace Audit Log

View audit log for a specific namespace:

1. Click **Audit Log** in navigation
2. Select namespace from dropdown
3. View all operations on that namespace

### User Audit Log

View all operations by a specific user:

1. Click **Audit Log** in navigation
2. Switch to "User" tab
3. Enter user email
4. View all operations by that user

## Audit Log Display

Each audit entry shows:

**Header:**
- **Operation type** - Create, Update, Delete, etc.
- **Timestamp** - When operation occurred
- **User** - Who performed the operation

**Details:**
- **Key name** - Affected key (if applicable)
- **Namespace** - Which namespace
- **Operation details** - Specific changes made
- **Job ID** - Link to Job History (for bulk ops)

**Format:**
```
[2025-11-22 10:00:00] CREATE
user@example.com created key "user:123" in namespace "production-data"
Details: TTL=3600, metadata=true, tags=["production"]
```

## Filtering

### By Operation Type

Filter audit log by operation:
- **All** (default) - Show all operations
- **Create** - Key creation
- **Update** - Key modifications
- **Delete** - Key deletions
- **Bulk Delete** - Bulk key deletions
- **Bulk Copy** - Bulk copy operations
- **Bulk TTL** - Bulk TTL updates
- **Bulk Tag** - Bulk tag operations
- **Import** - Import operations
- **Export** - Export operations
- **R2 Backup** - R2 backup operations
- **R2 Restore** - R2 restore operations
- **Namespace Create** - Namespace creation
- **Namespace Delete** - Namespace deletion
- **Namespace Rename** - Namespace rename

### By Date Range

Filter by operation timestamp:
- **Last 24 hours**
- **Last 7 days**
- **Last 30 days** (default)
- **Last 90 days**
- **Custom range**

### By User

For admin views:
- Filter operations by specific user email
- View team activity
- Track individual user actions

## Pagination

Audit logs support pagination:
- **Per page:** 100 entries (default)
- **Navigation:** Previous / Next buttons
- **Total count:** Displayed in UI

**Example:**
"Showing 1-100 of 347 audit log entries"

## Export to CSV

Download audit logs for external analysis:

**Steps:**
1. View audit log (namespace or user)
2. Apply any filters desired
3. Click **Export to CSV** button
4. File downloads automatically

**CSV Format:**
```csv
Timestamp,Operation,User,Namespace,Key Name,Details
2025-11-22T10:00:00Z,CREATE,user@example.com,prod-data,user:123,"TTL=3600"
2025-11-22T10:01:00Z,UPDATE,user@example.com,prod-data,user:123,"Changed TTL"
2025-11-22T10:02:00Z,DELETE,admin@example.com,prod-data,user:123,""
```

**Use CSV for:**
- Import to Excel/Google Sheets
- Analysis in BI tools
- Compliance reporting
- Long-term archival

## Audit Log Retention

### Default Retention

Audit logs are stored indefinitely in D1 database.

### Manual Cleanup

For very large audit logs (>100,000 entries), consider periodic cleanup:

```sql
-- Delete audit logs older than 1 year
DELETE FROM audit_log 
WHERE timestamp < datetime('now', '-1 year');
```

**Note:** Run via Wrangler:
```bash
wrangler d1 execute kv-manager-metadata --remote --command="DELETE FROM audit_log WHERE timestamp < datetime('now', '-1 year')"
```

### Backup Before Cleanup

**Before deleting old logs:**
1. Export to CSV
2. Archive in secure storage
3. Then delete from D1

## Use Cases

### Compliance

**Regulatory requirements:**
- Track who accessed/modified data
- Prove data handling procedures
- Provide audit trail for regulators

**Compliance reports:**
1. Export audit log to CSV
2. Filter by date range
3. Include in compliance documentation

### Security Investigation

**Track unauthorized access:**
1. Filter by user email
2. Review operations performed
3. Identify suspicious activity

**After security incident:**
1. Review audit log for timeframe
2. Identify affected keys/namespaces
3. Track data modifications

### Team Accountability

**Track team actions:**
- Who created/modified keys
- When operations were performed
- What changes were made

**Performance review:**
- Operations per user
- Error rates by user
- Activity patterns

### Debugging

**Investigate issues:**
- When was key last modified?
- Who changed the value?
- What was the old value?

**Track deletions:**
- Key accidentally deleted?
- Check audit log for deletion timestamp
- Identify who deleted it
- Restore from backup if needed

### Change Management

**Document changes:**
- Track production changes
- Link operations to tickets
- Review change history

**Rollback information:**
- What was changed?
- When was it changed?
- Who changed it?
- Can we revert?

## Integration with Job History

Audit log integrates with Job History:

**For bulk operations:**
1. Audit log entry created when job completes
2. Entry includes job ID
3. Click job ID to view in Job History
4. See detailed progress and errors

**Cross-reference:**
- Audit log: What was done
- Job History: How it was done (progress, errors, timeline)

## Best Practices

### Regular Review

**Daily:**
- Review production namespace logs
- Check for unexpected operations
- Verify critical key modifications

**Weekly:**
- Review all namespace operations
- Check for patterns or issues
- Export logs for archival

**Monthly:**
- Compliance review
- Archive old logs
- Update retention policies

### Access Control

**Limit who can:**
- View audit logs (sensitive information)
- Export audit logs
- Delete audit entries

**Use Cloudflare Access:**
- Restrict audit log access
- Require authentication
- Log access to audit logs

### Documentation

**Maintain:**
- Audit log policy document
- Retention schedule
- Review procedures
- Escalation contacts

### Archival

**Long-term storage:**
1. Monthly export to CSV
2. Store in secure location
3. Compress old archives
4. Version control for configs

## Audit Log Schema

### Database Structure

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
```

### Operation Types

Standard operation type values:
- `create` - Key created
- `update` - Key updated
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
- `threshold_breached` - Threshold breach detected
- `threshold_resolved` - Threshold condition resolved

## API Reference

### Get Namespace Audit Log

```bash
GET /api/audit/:namespaceId?limit=100&offset=0&operation=create
```

**Query parameters:**
- `limit` - Results per page (default: 100)
- `offset` - Pagination offset (default: 0)
- `operation` - Filter by operation type
- `start_date` - Start date (ISO 8601)
- `end_date` - End date (ISO 8601)

**Response:**
```json
{
  "success": true,
  "result": [
    {
      "id": 123,
      "timestamp": "2025-11-22T10:00:00.000Z",
      "user_email": "user@example.com",
      "namespace_id": "a1b2c3d4...",
      "key_name": "user:123",
      "operation": "create",
      "details": "TTL=3600, tags=[production]",
      "job_id": null
    }
  ]
}
```

### Get User Audit Log

```bash
GET /api/audit/user/:userEmail?limit=100&offset=0
```

**Query parameters:** Same as namespace audit log

**Response:** Same format as namespace audit log

### Export Audit Log

CSV export happens client-side (download from UI).

API returns JSON:
```bash
GET /api/audit/:namespaceId?limit=10000&offset=0
```

Convert to CSV in client.

## Troubleshooting

### No Audit Entries

**Causes:**
- No operations performed yet
- Wrong namespace selected
- Date range too narrow
- Database not initialized

**Solutions:**
- Perform operation
- Check namespace ID
- Expand date range
- Verify D1 database

### Missing Entries

**Causes:**
- Operation failed before logging
- Database write error
- Job not yet completed

**Solutions:**
- Check Job History
- Verify operation completed
- Retry operation

### Can't Export CSV

**Causes:**
- Too many entries (browser memory)
- Network timeout
- Browser blocking download

**Solutions:**
- Apply filters to reduce entries
- Export in smaller batches
- Check browser settings

## Next Steps

- **[[Job History]]** - Detailed job tracking
- **[[Security Best Practices]]** - Securing audit logs
- **[[API Reference]]** - Programmatic audit log access
- **[[Troubleshooting]]** - Common issues

