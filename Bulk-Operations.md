# Bulk Operations

Accelerate your workflow and save valuable time by processing multiple keys with unparalleled efficiency. This complete guide empowers you to master bulk operations for rapid data management at scale.

## Overview

Bulk operations allow you to process thousands of keys at once with:
- **Progress tracking** - Real-time HTTP polling updates
- **Job history** - Complete audit trail with event timelines
- **Error handling** - Continue processing on errors, track failures
- **Batch processing** - Handle up to 10,000 keys per operation

## Available Bulk Operations

### 1. Bulk Delete
Remove multiple keys at once

### 2. Bulk Copy
Copy keys between namespaces

### 3. Bulk TTL Update
Set expiration time on multiple keys

### 4. Bulk Tag Operations
Add, remove, or replace tags on multiple keys

### 5. Import
Import keys from JSON/NDJSON files

### 6. Export
Export namespace keys to files

### 7. R2 Backup
Back up namespaces to R2 cloud storage

### 8. R2 Restore
Restore namespaces from R2 backups

## Selecting Keys

Before starting any bulk operation, select the keys you want to process.

**Methods:**

1. **Individual Selection**
   - Check boxes next to specific keys
   - Selected keys highlighted

2. **Select All (Page)**
   - Click "Select All" checkbox
   - Selects all keys on current page (up to 100)

3. **Via Import File**
   - Import operations process all keys in file
   - No manual selection needed

**Selection Toolbar:**

When keys are selected, a toolbar appears with available actions:
- Number of selected keys
- Bulk operation buttons
- Clear selection button

## Bulk Delete

Permanently remove multiple keys from a namespace.

### Steps

1. Browse to a namespace
2. Select keys using checkboxes
3. Click **Delete Selected** button
4. Review confirmation dialog showing:
   - Number of keys to delete
   - Namespace name
   - Warning about permanent deletion
5. Click **Confirm Delete**
6. Progress dialog appears showing real-time status

### Progress Tracking

Monitor deletion progress:
- **Total keys** - Number of keys to delete
- **Processed** - Keys deleted so far
- **Errors** - Failed deletions
- **Current key** - Key currently being processed
- **Percentage** - Overall completion

### What Happens

For each key:
1. Key deleted from Cloudflare KV
2. D1 metadata removed (tags, custom metadata)
3. Audit log entry created
4. Backup created (if enabled)

### Error Handling

If a key fails to delete:
- Operation continues with remaining keys
- Error logged with key name and reason
- Error count tracked
- View errors in Job History after completion

### Best Practices

**Before bulk delete:**
- ✅ Export namespace first (backup)
- ✅ Verify correct namespace
- ✅ Double-check selection
- ✅ Review key count in confirmation

**After bulk delete:**
- Check Job History for errors
- Verify expected key count
- Review audit log if needed

## Bulk Copy

Copy keys from one namespace to another.

### Steps

1. Browse to source namespace
2. Select keys to copy
3. Click **Copy to Namespace**
4. Dialog appears:
   - Shows selected key count
   - Dropdown to select destination namespace
   - Option to include metadata and tags
5. Select destination namespace
6. Click **Copy**
7. Progress dialog shows status

### What Gets Copied

**Always copied:**
- Key name
- Key value
- TTL/expiration

**Optional (configurable):**
- KV native metadata
- D1 custom metadata
- Tags

### Collision Handling

If key already exists in destination:
- **Default behavior:** Overwrite existing key
- Original key in destination is replaced
- No confirmation per key (use with caution)

### Progress Tracking

Monitor copy progress:
- Keys processed
- Errors (if any)
- Current key being copied
- Percentage complete

### Use Cases

**Environment promotion:**
- Copy staging keys to production
- Test changes before production deployment

**Data migration:**
- Move keys to new namespace
- Reorganize data structure

**Backup strategy:**
- Copy critical keys to backup namespace
- Maintain redundant copies

### Best Practices

**Before copying:**
- Verify destination namespace is correct
- Check for name conflicts
- Consider if overwrite is acceptable
- Export destination if needed (backup)

**Limitations:**
- Source and destination must be in same account
- Keys copied with current timestamp
- No merge option (always overwrites)

## Bulk TTL Update

Set expiration time on multiple keys at once.

### Steps

1. Browse to namespace
2. Select keys
3. Click **Update TTL**
4. Dialog appears:
   - Input field for TTL in seconds
   - Preview of expiration time
   - Selected key count
5. Enter TTL value (minimum 60 seconds)
6. Click **Update**
7. Progress dialog shows status

### TTL Options

**Seconds to common durations:**
- 60 = 1 minute
- 300 = 5 minutes
- 3600 = 1 hour
- 86400 = 1 day
- 604800 = 1 week
- 2592000 = 30 days

**TTL Behavior:**
- Relative from current time
- Overwrites existing TTL
- To remove TTL, use API (UI doesn't support bulk removal)

### Progress Tracking

Monitor TTL update progress:
- Keys updated
- Errors
- Current key
- Percentage complete

### Use Cases

**Cache management:**
- Set consistent expiration on cache keys
- Expire old cache entries

**Session cleanup:**
- Set expiration on session keys
- Automatic cleanup of expired sessions

**Temporary data:**
- Expire test data automatically
- Clean up temporary keys

### Best Practices

**Choose appropriate TTL:**
- Cache: 1-24 hours
- Sessions: 1-7 days
- Temporary data: 1-7 days
- Long-term: 30+ days or no TTL

**Consider:**
- Time zones (TTL is from current time)
- Application access patterns
- Storage costs vs re-generation costs

## Bulk Tag Operations

Add, remove, or replace tags on multiple keys.

### Operations

1. **Add Tags** - Add new tags to existing tags
2. **Remove Tags** - Remove specific tags, keep others
3. **Replace Tags** - Remove all tags, add new ones

### Steps

1. Browse to namespace
2. Select keys
3. Click **Apply Tags**
4. Dialog appears:
   - Operation type dropdown (Add/Remove/Replace)
   - Tag input field
   - Selected key count
5. Choose operation type
6. Enter tags (comma-separated)
7. Click **Apply**
8. Progress dialog shows status

### Operation Details

**Add Tags:**
```
Original: [production, cache]
Add: [v2, active]
Result: [production, cache, v2, active]
```

**Remove Tags:**
```
Original: [production, cache, v2, active]
Remove: [cache, v2]
Result: [production, active]
```

**Replace Tags:**
```
Original: [production, cache, v2]
Replace: [staging, active]
Result: [staging, active]
```

### Progress Tracking

Monitor tagging progress:
- Keys tagged
- Errors
- Current key
- Percentage complete

### Use Cases

**Environment tagging:**
- Tag all keys with environment label
- Bulk update when promoting between environments

**Version management:**
- Add version tags to keys
- Remove old version tags

**Feature flags:**
- Tag keys with feature labels
- Enable/disable features via tags

**Cleanup:**
- Remove deprecated tags
- Standardize tag naming

### Best Practices

**Tag naming:**
- Use consistent names
- Keep tags short and clear
- Use hyphens for multi-word tags
- Document tag meanings

**Organization:**
- Use hierarchical tags: `env:production`, `type:cache`
- Limit tags per key (5-10 max)
- Create tag standards document

## Progress Tracking

All bulk operations use HTTP polling for real-time progress updates.

### How It Works

1. **Operation starts** - Returns job ID immediately
2. **Background processing** - Durable Object processes keys
3. **Polling** - UI polls `/api/jobs/{jobId}` every second
4. **Updates** - Progress, errors, current key displayed
5. **Completion** - Final status and summary shown

### Progress Dialog

Displays:
- **Status** - queued, running, completed, failed
- **Progress bar** - Visual percentage
- **Total keys** - Number of keys to process
- **Processed** - Keys completed
- **Errors** - Failed operations
- **Current key** - Key being processed right now
- **Percentage** - Numeric completion percentage

### Job Status Values

- **queued** - Waiting to start
- **running** - Currently processing
- **completed** - Finished successfully
- **failed** - Operation failed (see errors)

### Closing Progress Dialog

You can close the progress dialog during operation:
- Operation continues in background
- View status later in Job History
- Click **View History** to see job details

## Job History

After completion, view detailed job information in Job History.

### Accessing Job History

1. Click **Job History** in navigation
2. View all your bulk operations
3. Filter by status, operation type, namespace, etc.
4. Click job card to see event timeline

### Event Timeline

Each job has milestone events:
- **Started** - Job began processing
- **25% Progress** - Quarter complete
- **50% Progress** - Half complete
- **75% Progress** - Three-quarters complete
- **Completed/Failed** - Final status

Events show:
- Timestamp
- Processed count
- Error count
- Percentage

See **[[Job History]]** for complete guide.

## Error Handling

### Common Errors

**Key not found:**
- Key was deleted before operation reached it
- Operation continues with next key

**Permission denied:**
- API token lacks required permissions
- Operation may fail entirely

**Rate limited:**
- Too many operations too quickly
- Operation pauses and retries

**Network error:**
- Temporary connectivity issue
- Operation retries automatically

### Viewing Errors

After completion:
1. Job History shows error count
2. Click job card for details
3. View which keys failed
4. See error messages

### Handling Failed Operations

**If job fails completely:**
1. Check error message in Job History
2. Verify credentials and permissions
3. Check Cloudflare API status
4. Retry operation

**If some keys fail:**
1. Note failed key names
2. Retry failed keys individually
3. Or investigate specific errors

## Batch Limits

### Per Operation

- **Maximum keys:** 10,000 per operation
- **Processing rate:** ~100-200 keys/second
- **Timeout:** 15 minutes maximum
- **Retries:** 3 automatic retries per key

### Recommendations

**For operations >10,000 keys:**
- Split into multiple batches
- Use filters to create smaller sets
- Process in stages (by prefix, date, etc.)

**For best performance:**
- Avoid very large values (>1 MB)
- Process during off-peak hours
- Monitor progress and errors

## Best Practices Summary

### Before Any Bulk Operation

1. **Backup** - Export or R2 backup first
2. **Verify** - Check selection is correct
3. **Test** - Try small batch first
4. **Review** - Confirm namespace and count

### During Operation

1. **Monitor** - Watch progress dialog
2. **Note errors** - Check error count
3. **Don't interrupt** - Let operation complete
4. **Keep window open** - Or note job ID for later

### After Operation

1. **Verify** - Check expected results
2. **Review errors** - Investigate failures
3. **Check history** - View job timeline
4. **Update documentation** - Note changes made

## Performance Tips

### Optimize Operations

**Faster:**
- Smaller key counts (<1000)
- Simple operations (delete, TTL)
- Keys with small values

**Slower:**
- Large key counts (>5000)
- Complex operations (copy with metadata)
- Keys with large values (>1 MB)

### Timing

**Best times:**
- Off-peak hours
- Low-traffic periods
- Maintenance windows

**Avoid:**
- Peak usage times
- During deployments
- With other bulk operations running

## Troubleshooting

### Operation Not Starting

**Symptoms:**
- Progress stays at 0%
- Status remains "queued"

**Solutions:**
- Refresh page
- Check browser console for errors
- Verify credentials haven't expired

### Operation Stuck

**Symptoms:**
- Progress not updating
- Same percentage for >1 minute

**Solutions:**
- Check Job History for actual status
- Verify worker is running
- Check Cloudflare status page

### High Error Rate

**Symptoms:**
- Many keys failing
- Error count increasing rapidly

**Solutions:**
- Check key names are valid
- Verify destination namespace exists (for copy)
- Check API token permissions
- Review error details in Job History

### Operation Takes Too Long

**Expected times:**
- 100 keys: ~30 seconds
- 1,000 keys: ~5 minutes
- 10,000 keys: ~50 minutes

**If slower:**
- Network issues
- Large key values
- High system load

## API Reference

### Bulk Delete
```bash
POST /api/keys/:namespaceId/bulk-delete
Body: { "keys": ["key1", "key2", ...] }
```

### Bulk Copy
```bash
POST /api/keys/:namespaceId/bulk-copy
Body: { 
  "keys": ["key1", "key2"],
  "targetNamespaceId": "target_id"
}
```

### Bulk TTL Update
```bash
POST /api/keys/:namespaceId/bulk-ttl
Body: { 
  "keys": ["key1", "key2"],
  "ttl": 3600
}
```

### Bulk Tag
```bash
POST /api/metadata/:namespaceId/bulk-tag
Body: {
  "keys": ["key1", "key2"],
  "tags": ["tag1", "tag2"],
  "operation": "add|remove|replace"
}
```

### Get Job Status
```bash
GET /api/jobs/:jobId
```

All operations return:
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

- **[[Job History]]** - View and manage bulk operation history
- **[[Import and Export]]** - Import/export as bulk operations
- **[[R2 Backup and Restore]]** - Cloud backup bulk operations
- **[[API Reference]]** - Complete API documentation

