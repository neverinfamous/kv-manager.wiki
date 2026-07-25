# R2 Backup and Restore

Safeguard your data effortlessly with this definitive guide to seamless, cloud-native backups and rapid restoration using Cloudflare R2 storage.

## Overview

R2 Backup provides cloud-based backup and restore for KV namespaces:
- **No file downloads** - Data stays in Cloudflare's network
- **Organized storage** - `backups/{namespaceId}/{timestamp}.json`
- **List backups** - View all available backups with metadata
- **Batch operations** - Back up or restore multiple namespaces at once
- **Same format** - JSON/NDJSON like Import/Export
- **Progress tracking** - Real-time status via HTTP polling

## Prerequisites

### R2 Bucket Required

R2 backup features require an R2 bucket configured in `wrangler.toml`:

```toml
[[r2_buckets]]
binding = "R2_BUCKET"
bucket_name = "kv-manager-backups"
```

**Create R2 bucket:**
```bash
wrangler r2 bucket create kv-manager-backups
```

**Note:** If R2 is not configured, backup buttons won't appear in UI.

## Backup to R2

### Single Namespace Backup

**Steps:**
1. Click **Backup to R2** on namespace card
2. Select format (JSON or NDJSON)
3. Click **Start Backup**
4. Progress dialog shows real-time status
5. Backup stored automatically in R2

**Backup location:**
```
backups/{namespaceId}/{timestamp}.json
```

**Example:**
```
backups/a1b2c3d4e5f6g7h8/1700000000000.json
```

### Batch Namespace Backup

Back up multiple namespaces in one operation.

**Steps:**
1. Check checkboxes on multiple namespace cards
2. Toolbar appears with **Batch Backup to R2** button
3. Click **Batch Backup to R2**
4. Dialog shows:
   - List of selected namespaces
   - Format selection (JSON/NDJSON)
5. Click **Start Batch Backup**
6. Progress dialog tracks all backups
7. View status for each namespace

**What happens:**
- One backup job per namespace
- All run in parallel
- Individual progress tracking
- Overall completion status

### What Gets Backed Up

**Always included:**
- All keys in namespace
- Key names and values
- TTL/expiration times

**Metadata (if exists):**
- KV native metadata
- D1 custom metadata
- Tags

**Format same as Export:**
```json
[
  {
    "name": "user:123",
    "value": "John Doe",
    "ttl": 3600,
    "metadata": {...},
    "custom_metadata": {...},
    "tags": ["production"]
  }
]
```

### Backup Progress

Monitor real-time progress:
- Total keys to backup
- Keys backed up
- Current key
- Percentage complete
- Error count

**Speeds:**
- Same as Export operations
- 100-200 keys/second typical
- Depends on key sizes

## Restore from R2

### Viewing Available Backups

**Steps:**
1. Click **Restore from R2** on namespace card
2. Dialog shows list of backups:
   - Timestamp (when backup was created)
   - File size
   - Upload date/time
   - File path in R2

**Backups sorted by:**
- Most recent first
- Timestamp descending

### Single Namespace Restore

**Steps:**
1. Click **Restore from R2** on namespace card
2. View list of available backups
3. Select backup to restore
4. Click **Restore**
5. Confirm in dialog (shows key count if available)
6. Progress dialog shows real-time status

### Batch Namespace Restore

Restore multiple namespaces from their latest backups.

**Steps:**
1. Check checkboxes on multiple namespace cards
2. Toolbar shows **Batch Restore from R2** button
3. Click **Batch Restore from R2**
4. Dialog shows:
   - List of selected namespaces
   - Latest backup for each (if available)
   - Warning if no backup exists
5. Click **Start Batch Restore**
6. Progress dialog tracks all restores

**What happens:**
- Restores latest backup for each namespace
- All run in parallel
- Individual progress tracking
- Skips namespaces with no backups

### Restore Behavior

**Always overwrites:**
- Existing keys are replaced
- No skip or fail options
- Same as Import with overwrite strategy

**Process:**
1. Fetch backup from R2
2. Parse JSON/NDJSON
3. Write each key to KV
4. Update D1 metadata
5. Create audit log entries

### Restore Progress

Monitor real-time progress:
- Total keys to restore
- Keys restored
- Current key
- Percentage complete
- Error count

## Backup File Format

### JSON Format

```json
[
  {
    "name": "key1",
    "value": "value1",
    "ttl": 3600,
    "metadata": {
      "type": "example"
    },
    "custom_metadata": {
      "extended": "data"
    },
    "tags": ["production"]
  }
]
```

### NDJSON Format

```json
{"name":"key1","value":"value1","ttl":3600}
{"name":"key2","value":"value2","tags":["production"]}
```

**Choosing format:**
- **JSON:** Easier to read/edit, better for smaller namespaces
- **NDJSON:** More efficient, better for large namespaces (>10,000 keys)

## Backup Organization

### Directory Structure

```
R2 Bucket: kv-manager-backups/
└── backups/
    ├── namespace-id-1/
    │   ├── 1700000000000.json
    │   ├── 1700086400000.json
    │   └── 1700172800000.json
    ├── namespace-id-2/
    │   ├── 1700000000000.json
    │   └── 1700086400000.json
    └── namespace-id-3/
        └── 1700000000000.ndjson
```

### Backup Naming

**Format:**
```
backups/{namespace_id}/{unix_timestamp_ms}.{json|ndjson}
```

**Example:**
```
backups/a1b2c3d4e5f6g7h8/1732233600000.json
```

**Timestamp:**
- Unix timestamp in milliseconds
- Represents when backup was created
- Used for sorting and identification

## Backup Strategies

### Manual Backups

**Before major changes:**
- Bulk deletions
- Schema migrations
- Bulk updates
- Namespace deletions

**Click button:**
- Quick and easy
- On-demand protection
- No scheduling needed

### Automated Backups

**Via API:**
```bash
# Backup specific namespace
curl -X POST https://your-domain.com/api/r2-backup/:namespaceId?format=json

# Returns job_id for tracking
```

**Schedule with cron:**
```bash
# Daily backup at 2 AM
0 2 * * * curl -X POST https://your-domain.com/api/r2-backup/:namespaceId
```

**Via CI/CD:**
```yaml
# GitHub Actions example
- name: Backup KV Namespace
  run: |
    curl -X POST https://your-domain.com/api/r2-backup/${{ secrets.NAMESPACE_ID }} \
      -H "cf-access-jwt-assertion: ${{ secrets.CF_TOKEN }}"
```

### Retention Policy

**Manage backup retention:**

R2 Lifecycle Rules (configure in Cloudflare dashboard):
```
Delete backups older than 30 days:
- Prefix: backups/
- Days: 30
- Action: Delete
```

**Or manual cleanup:**
```bash
# List old backups
wrangler r2 object list kv-manager-backups --prefix backups/

# Delete old backup
wrangler r2 object delete kv-manager-backups backups/namespace/old-timestamp.json
```

### Backup Frequency Recommendations

**Critical data:**
- Daily backups
- Retain 30 days
- Test restore monthly

**Important data:**
- Weekly backups
- Retain 90 days
- Test restore quarterly

**Non-critical data:**
- Monthly backups
- Retain 1 year
- Test restore as needed

## Comparison: R2 vs Export

| Feature | R2 Backup | Export (Download) |
|---------|-----------|-------------------|
| Storage | R2 cloud | Local file |
| Download | Not required | Required |
| Restore | Direct from R2 | Upload file needed |
| Automation | Easy via API | Requires file handling |
| Cost | R2 storage | Local storage |
| List backups | Yes, in UI | Manual tracking |
| Batch ops | Yes | No |
| Best for | Regular backups | One-time exports, sharing |

## R2 Costs

**Storage:**
- First 10 GB/month: Free
- Beyond 10 GB: $0.015/GB/month

**Operations:**
- Class A (write): $4.50/million requests
- Class B (read): $0.36/million requests

**Typical costs:**
- 1,000 keys backup: <$0.01
- Daily backups (1,000 keys): <$0.30/month
- 100,000 keys backup: <$0.50
- Storage (100 MB): <$0.002/month

See [Cloudflare R2 Pricing](https://developers.cloudflare.com/r2/pricing/) for current rates.

## Advanced Features

### Backup Verification

**After backup, verify:**
```bash
# Get backup info
curl https://your-domain.com/api/r2-backup/NAMESPACE_ID/list

# Check file exists in R2
wrangler r2 object get kv-manager-backups backups/namespace/timestamp.json
```

### Cross-Account Restore

1. **Export from R2 bucket** (account A)
```bash
wrangler r2 object get kv-manager-backups backups/ns/time.json --file backup.json
```

2. **Import to KV** (account B)
```bash
# Upload to account B via Import feature
```

### Backup Metadata

Backup files contain full metadata:
- File size indicates data volume
- Timestamp shows when backup was created
- Can download from R2 for inspection

### Manual R2 Management

**List all backups:**
```bash
wrangler r2 object list kv-manager-backups --prefix backups/
```

**Download specific backup:**
```bash
wrangler r2 object get kv-manager-backups backups/ns/timestamp.json --file backup.json
```

**Delete old backup:**
```bash
wrangler r2 object delete kv-manager-backups backups/ns/old-timestamp.json
```

**Upload external backup:**
```bash
wrangler r2 object put kv-manager-backups backups/ns/timestamp.json --file my-backup.json
```

## Error Handling

*Note: All backup and restore failures automatically trigger webhook notifications if webhooks are configured for the `job_failed` event.*

### Backup Errors

**Common issues:**

**R2 bucket not configured:**
```
Error: R2 bucket not available
```
Solution: Configure R2 binding in wrangler.toml

**Permission denied:**
```
Error: Insufficient permissions to write to R2
```
Solution: Check R2 permissions in API token

**Storage full:**
```
Error: R2 storage quota exceeded
```
Solution: Delete old backups, upgrade R2 storage

### Restore Errors

**Backup not found:**
```
Error: Backup file not found in R2
```
Solution: Verify backup exists, check namespace ID

**Invalid backup format:**
```
Error: Failed to parse backup file
```
Solution: Verify JSON format, check file corruption

**Restore conflict:**
```
Error: Some keys failed to restore
```
Solution: Check Job History for specific errors

## Troubleshooting

### Backup Button Not Visible

**Cause:** R2 not configured

**Solution:**
1. Create R2 bucket
2. Add R2 binding to wrangler.toml
3. Redeploy worker

### Backup List Empty

**Causes:**
- No backups created yet
- Wrong namespace ID
- R2 bucket empty

**Solution:** Create first backup, verify namespace ID

### Restore Fails

**Causes:**
- Backup file corrupted
- Network issues
- Permission problems

**Solution:**
- Try different backup
- Check Cloudflare status
- Verify R2 permissions

## Best Practices

### Regular Backups

**Schedule:**
- Critical namespaces: Daily
- Important namespaces: Weekly
- Development namespaces: Monthly

**Retention:**
- Keep 30+ days for production
- Keep 7 days for development
- Archive critical backups long-term

### Before Operations

**Always backup before:**
- Bulk delete operations
- Namespace deletion
- Major data transformations
- Production deployments

### Testing

**Monthly restore test:**
1. Create test namespace
2. Restore from backup
3. Verify data integrity
4. Delete test namespace

**Benefits:**
- Confirms backups are valid
- Verifies restore process works
- Estimates recovery time
- Builds team confidence

### Documentation

**Track your backups:**
- Backup schedule
- Retention policy
- Restore procedures
- Test results
- Responsible team members

## API Reference

### Backup to R2

```bash
POST /api/r2-backup/:namespaceId?format=json
```

**Query parameters:**
- `format` - `json` or `ndjson` (default: `json`)

**Response:**
```json
{
  "success": true,
  "data": {
    "job_id": "job_abc123",
    "status": "queued"
  }
}
```

### List R2 Backups

```bash
GET /api/r2-backup/:namespaceId/list
```

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "path": "backups/namespace123/1700000000000.json",
      "timestamp": 1700000000000,
      "size": 1048576,
      "uploaded": "2025-11-15T10:00:00.000Z"
    }
  ]
}
```

### Restore from R2

```bash
POST /api/r2-restore/:namespaceId
Content-Type: application/json

{
  "backupPath": "backups/namespace123/1700000000000.json"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "job_id": "job_abc123",
    "status": "queued"
  }
}
```

## Next Steps

- **[[Import and Export]]** - File-based backups and migration
- **[[Bulk Operations]]** - Understanding bulk processing
- **[[Job History]]** - View backup/restore history
- **[[Configuration]]** - R2 bucket configuration

