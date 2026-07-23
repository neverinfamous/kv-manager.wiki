# Import and Export

Seamlessly move your data with our powerful import and export capabilities. This guide empowers you to effortlessly transfer KV data, preserving all critical metadata, tags, and TTLs.

## Overview

Import and Export operations allow you to:
- **Back up** entire namespaces to files
- **Migrate** data between accounts or namespaces
- **Bulk create** keys from external data
- **Share** datasets with team members
- **Restore** from file-based backups

## Export Operations

### Supported Formats

**JSON** - Standard JSON array
```json
[
  {
    "name": "key1",
    "value": "value1",
    "ttl": 3600
  },
  {
    "name": "key2",
    "value": "value2"
  }
]
```

**NDJSON** - Newline-delimited JSON
```json
{"name":"key1","value":"value1","ttl":3600}
{"name":"key2","value":"value2"}
```

### Starting an Export

**Steps:**
1. Click **Export** on namespace card
2. Select format (JSON or NDJSON)
3. Click **Start Export**
4. Progress dialog appears
5. Download file when complete

**What's exported:**
- All keys in namespace
- Key values
- TTL/expiration (if set)
- KV native metadata
- D1 custom metadata
- Tags

### Export Progress

Monitor real-time progress:
- Total keys to export
- Keys processed
- Current key being exported
- Percentage complete
- Error count

**Typical speeds:**
- 100-200 keys/second
- 1,000 keys: ~5-10 seconds
- 10,000 keys: ~50-100 seconds
- 100,000 keys: ~8-17 minutes

### Download Options

After export completes:
- **Download** button appears
- File named: `{namespace}_export_{timestamp}.json`
- File contains all exported data
- Available for 24 hours

**Via API:**
```bash
GET /api/jobs/:jobId/download
```

### Export File Structure

**Full export with all metadata:**
```json
[
  {
    "name": "user:123",
    "value": "{\"name\":\"John Doe\"}",
    "ttl": 3600,
    "expiration": <unix_timestamp>,
    "metadata": {
      "type": "user",
      "version": "1.0"
    },
    "custom_metadata": {
      "email": "john@example.com",
      "profile": {
        "firstName": "John",
        "lastName": "Doe"
      }
    },
    "tags": ["production", "active"]
  }
]
```

**Minimal export (values only):**
```json
[
  {
    "name": "config:api",
    "value": "https://api.example.com"
  }
]
```

### Export Best Practices

**When to export:**
- Before major operations (bulk delete, bulk update)
- Before namespace deletion
- For regular backups (weekly/monthly)
- Before schema changes
- For data migration

**File handling:**
- Store backups securely
- Use version control for config exports
- Compress large exports
- Test restore process periodically

**Format choice:**
- **JSON:** Better for viewing/editing, smaller namespaces (<10,000 keys)
- **NDJSON:** Better for streaming, large namespaces (>10,000 keys)

## Import Operations

### File Requirements

**Format:**
- JSON array or NDJSON lines
- Each entry must have `name` and `value`
- Optional fields: `ttl`, `expiration`, `metadata`, `custom_metadata`, `tags`

**Size limits:**
- Browser memory dependent
- Recommend <100 MB per file
- For larger imports, split into chunks

### Starting an Import

**Steps:**
1. Click **Import** on namespace card
2. Click **Choose File**
3. Select JSON or NDJSON file
4. Choose collision strategy (skip/overwrite/fail)
5. Click **Start Import**
6. Progress dialog appears
7. Review results when complete

### Collision Strategies

When imported key already exists in namespace:

**Skip:**
- Existing key unchanged
- Import continues with next key
- No error logged
- Use for: Additive imports, partial restores

**Overwrite:**
- Existing key replaced with imported version
- Old value lost (unless backed up)
- Import continues
- Use for: Full restores, data synchronization

**Fail:**
- Import stops immediately
- No keys imported after collision
- Error logged with key name
- Use for: New namespace population, safety-first imports

### Import Progress

Monitor real-time progress:
- Total keys to import
- Keys imported
- Keys skipped (if using skip strategy)
- Current key being imported
- Percentage complete
- Error count

### Field Mapping

**Required fields:**
```json
{
  "name": "key-name",      // Required
  "value": "key-value"     // Required
}
```

**Optional fields:**
```json
{
  "ttl": 3600,                        // Optional: Seconds (min 60)
  "expiration": <unix_timestamp>,           // Optional: Unix timestamp
  "expiration_ttl": 3600,             // Alternative to ttl
  "metadata": {...},                  // Optional: KV native (max 1024 bytes)
  "custom_metadata": {...},           // Optional: D1 custom (unlimited)
  "tags": ["tag1", "tag2"]           // Optional: Tags array
}
```

**TTL handling:**
- If both `ttl` and `expiration` provided, `expiration` takes precedence
- `expiration_ttl` is alias for `ttl` (for compatibility)
- TTL must be ≥60 seconds
- Expiration must be future timestamp

### Import Examples

**Simple import:**
```json
[
  {
    "name": "config:api_url",
    "value": "https://api.example.com"
  },
  {
    "name": "config:timeout",
    "value": "5000"
  }
]
```

**With TTL:**
```json
[
  {
    "name": "cache:user:123",
    "value": "{\"name\":\"John\"}",
    "ttl": 3600
  }
]
```

**With all metadata:**
```json
[
  {
    "name": "user:123",
    "value": "John Doe",
    "ttl": 86400,
    "metadata": {
      "type": "user",
      "version": "2.0"
    },
    "custom_metadata": {
      "email": "john@example.com",
      "role": "admin",
      "permissions": ["read", "write"]
    },
    "tags": ["production", "active", "admin"]
  }
]
```

**NDJSON format:**
```json
{"name":"key1","value":"value1","ttl":3600}
{"name":"key2","value":"value2","tags":["production"]}
{"name":"key3","value":"value3","metadata":{"type":"config"}}
```

### Import Error Handling

**Common errors:**

**Invalid JSON:**
```
Error: Unexpected token at position 42
```
Solution: Validate JSON at https://jsonlint.com/

**Missing required field:**
```
Error: Key at index 5 missing required field 'name'
```
Solution: Ensure all entries have `name` and `value`

**TTL too small:**
```
Error: TTL must be at least 60 seconds
```
Solution: Increase TTL or remove field

**Metadata too large:**
```
Error: Metadata exceeds 1024 bytes
```
Solution: Move to `custom_metadata` instead

**Collision error (fail strategy):**
```
Error: Key 'user:123' already exists
```
Solution: Use skip/overwrite strategy, or delete existing key

### Import Best Practices

**Before importing:**
- ✅ Validate JSON format
- ✅ Backup target namespace
- ✅ Test with small sample first
- ✅ Choose appropriate collision strategy
- ✅ Verify field names match expected format

**During import:**
- Monitor progress and errors
- Don't close browser tab
- Note job ID for later reference

**After import:**
- Verify key count matches expected
- Check Job History for errors
- Sample check a few keys
- Review audit log if needed

## Format Auto-Detection

KV Manager automatically detects format:
- **JSON:** Starts with `[`
- **NDJSON:** Each line is valid JSON object

No need to specify format - just upload file.

## Large File Handling

### For files >100 MB:

**Option 1: Split file**
```bash
# Split JSON into chunks of 10,000 keys each
split -l 10000 export.json chunk_
```

**Option 2: Use NDJSON**
- Streaming-friendly format
- Lower memory usage
- Better for large datasets

**Option 3: Command-line import**
Use Wrangler CLI:
```bash
# Import via Wrangler (for very large datasets)
wrangler kv:bulk put --namespace-id=... --path=export.json
```

## Data Migration Workflows

### Between Accounts

1. **Export from source account**
   - Login to source KV Manager
   - Export namespace
   - Download file

2. **Import to destination account**
   - Login to destination KV Manager
   - Create namespace (if needed)
   - Import file with overwrite strategy

### Between Namespaces

1. **Use bulk copy** (faster, within same account)
   - See [[Bulk Operations]]

2. **Or export/import** (for cross-account)
   - Export from source namespace
   - Import to destination namespace

### Environment Promotion

**Staging → Production:**
1. Export staging namespace
2. Review exported data
3. Import to production with skip strategy (safe)
4. Or overwrite strategy (full sync)

## Backup Strategies

### Regular Backups

**Daily:**
- Export critical namespaces
- Store in version control or secure storage
- Automate via API

**Weekly:**
- Full account export
- Test restore process

**Monthly:**
- Archive old backups
- Verify backup integrity

### Backup Locations

**Local:**
- Download to local machine
- Store in secure location
- Version control for configs

**R2 Cloud:**
- Use R2 Backup feature
- Automatic cloud storage
- See [[R2 Backup and Restore]]

**Git:**
- Commit config exports
- Track changes over time
- Easy rollback

### Restoration Testing

**Monthly test:**
1. Create test namespace
2. Import backup
3. Verify key count and samples
4. Delete test namespace

**Ensures:**
- Backups are valid
- Import process works
- Recovery time is acceptable

## Advanced Features

### Metadata Transformation

Edit export file before import:
```json
// Original export
{"name":"key1","value":"val1","tags":["old"]}

// Transform tags before import
{"name":"key1","value":"val1","tags":["new","updated"]}
```

### Selective Import

Import only specific keys:
1. Export full namespace
2. Filter JSON to desired keys
3. Import filtered file

### Data Enrichment

Add metadata during import:
```json
// Original data (no metadata)
{"name":"key1","value":"val1"}

// Add metadata for import
{
  "name":"key1",
  "value":"val1",
  "metadata":{"source":"migration","date":"<YYYY-MM-DD>"},
  "tags":["imported","production"]
}
```

### Format Conversion

**JSON to NDJSON:**
```bash
jq -c '.[]' export.json > export.ndjson
```

**NDJSON to JSON:**
```bash
jq -s '.' export.ndjson > export.json
```

## API Reference

### Export Namespace

```bash
GET /api/export/:namespaceId?format=json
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

### Import to Namespace

```bash
POST /api/import/:namespaceId?collision=overwrite
Content-Type: application/json

[
  {"name": "key1", "value": "value1"},
  {"name": "key2", "value": "value2"}
]
```

**Query parameters:**
- `collision` - `skip`, `overwrite`, or `fail` (default: `skip`)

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

### Get Job Status

```bash
GET /api/jobs/:jobId
```

**Response:**
```json
{
  "success": true,
  "data": {
    "job_id": "job_abc123",
    "status": "completed",
    "operation_type": "export",
    "total_keys": 1000,
    "processed_keys": 1000,
    "error_count": 0,
    "percentage": 100
  }
}
```

### Download Export

```bash
GET /api/jobs/:jobId/download
```

Returns file download with appropriate content-type.

## Troubleshooting

### Import Fails to Start

**Causes:**
- Invalid JSON format
- File too large
- Missing required fields

**Solutions:**
- Validate JSON format
- Check file size (<100 MB recommended)
- Verify `name` and `value` in all entries

### Export Takes Too Long

**Expected times:**
- 1,000 keys: ~10 seconds
- 10,000 keys: ~2 minutes
- 100,000 keys: ~20 minutes

**If slower:**
- Large key values (>1 MB each)
- Network issues
- Check Job History for status

### Download Not Available

**Causes:**
- Export not yet complete
- Export failed
- Download expired (>24 hours)

**Solutions:**
- Wait for completion
- Check Job History for errors
- Re-run export if expired

### Partial Import

**Causes:**
- Some keys failed validation
- Collision with fail strategy
- Network interruption

**Solutions:**
- Check Job History for errors
- Review which keys failed
- Re-import failed keys only

## Next Steps

- **[[R2 Backup and Restore]]** - Cloud-based backups
- **[[Bulk Operations]]** - Other bulk processing options
- **[[Job History]]** - View import/export history
- **[[API Reference]]** - Programmatic import/export

