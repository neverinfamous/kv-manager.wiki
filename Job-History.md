# Job History

Take full control of your bulk operations with comprehensive tracking. This guide shows you how to easily view, filter, and manage your job history to maintain optimal visibility over your data workflows.

## Overview

Job History provides complete visibility into all your bulk operations:
- **All operations** - Export, import, bulk delete, copy, TTL, tags, R2 backup/restore
- **Real-time status** - View running jobs and their progress
- **Event timeline** - Milestone tracking (started, 25%, 50%, 75%, completed)
- **Advanced filtering** - Filter by status, operation, namespace, date, job ID, errors
- **Multi-column sorting** - Sort by any column, ascending or descending
- **User-specific** - Only see your own jobs (based on email from JWT)

## Accessing Job History

Click **Job History** in the main navigation bar.

The Job History page displays all your bulk operations in reverse chronological order (most recent first).

## Job Cards

Each job is displayed as a card showing:

**Header:**
- **Operation type** - Export, Import, Bulk Delete, etc.
- **Status badge** - Color-coded status indicator
- **Timestamp** - When job started

**Details:**
- **Job ID** - Unique identifier
- **Namespace** - Which namespace was affected
- **Progress** - Percentage complete
- **Keys** - Total keys and processed count
- **Errors** - Error count (if any)
- **Duration** - How long job took (if completed)

**Actions:**
- **Click card** - View detailed event timeline
- **View History** button - For recently completed jobs

## Job Status Values

Jobs can have the following statuses:

### Queued
- Job created but not yet started
- Waiting for Durable Object to pick up
- Usually transitions quickly

### Running
- Job is actively processing
- Progress updates every second
- Can see current key being processed

### Completed
- Job finished successfully
- All keys processed
- May have some errors (partial success)

### Failed
- Job failed completely
- Processing stopped due to critical error
- View event timeline for error details

## Advanced Filtering

Job History includes powerful filtering capabilities to find specific jobs quickly.

### Status Filter

Filter by job status:
- **All** (default) - Show all jobs
- **Completed** - Successfully finished jobs
- **Failed** - Jobs that failed
- **Running** - Currently processing
- **Queued** - Waiting to start

**Use case:** Find all failed jobs to investigate errors

### Operation Type Filter

Filter by operation:
- **All** (default) - Show all operation types
- **Export** - Namespace exports
- **Import** - Key imports
- **Bulk Copy** - Copy between namespaces
- **Bulk Delete** - Mass key deletions
- **Bulk TTL Update** - TTL updates
- **Bulk Tag** - Tag operations
- **R2 Backup** - Backups to R2
- **R2 Restore** - Restores from R2
- **Batch R2 Backup** - Multi-namespace R2 backups
- **Batch R2 Restore** - Multi-namespace R2 restores

**Use case:** View all R2 backup operations

### Namespace Filter

Filter jobs by namespace:
- Dropdown shows all your namespaces
- Select specific namespace
- Or "All Namespaces" (default)

**Use case:** See all operations on production namespace

### Date Range Filter

Filter by when jobs were started:

**Presets:**
- **Last 24 hours**
- **Last 7 days**
- **Last 30 days** (default)
- **Custom range**

**Custom range:**
- Click "Custom" to show date pickers
- Select start date and end date
- Filter applied automatically

**Use case:** Find jobs from last week's deployment

### Job ID Search

Search for specific jobs by ID:
- Enter partial or full job ID
- Searches using LIKE (finds partial matches)
- Case-insensitive

**Example:**
- Search "job_abc" finds "job_abc123", "job_abc456"

**Use case:** Find job mentioned in error report

### Min Errors Filter

Filter jobs with minimum error count:
- Enter number (e.g., 5)
- Shows jobs with error_count >= threshold
- Useful for finding problematic operations

**Use case:** Find jobs that had significant errors

## Sorting

Click any column header to sort by that column. Click again to reverse order.

### Sort Options

**Started At** (default)
- When job was created
- Useful for chronological view

**Completed At**
- When job finished
- Useful for finding recently completed jobs

**Total Keys**
- Number of keys in operation
- Useful for finding large operations

**Error Count**
- Number of errors
- Useful for finding problematic jobs

**Progress Percentage**
- Completion percentage
- Useful for tracking running jobs

### Sort Order

- **Descending** (default) - Most recent/highest first
- **Ascending** - Oldest/lowest first

Toggle by clicking column header again.

## Job Event Timeline

Click any job card to view its detailed event timeline.

### Milestone Events

Each job tracks key milestones:

1. **Started** - Job began processing
   - Timestamp
   - Initial status
   - Total keys count

2. **Progress 25%** - Quarter complete
   - Processed count
   - Error count
   - Current speed

3. **Progress 50%** - Half complete
   - Processed count
   - Error count
   - Estimated completion

4. **Progress 75%** - Three-quarters complete
   - Processed count
   - Error count
   - Almost done

5. **Completed / Failed** - Final status
   - Total processed
   - Final error count
   - Duration
   - Success/failure details

### Event Details

Each event shows:
- **Timestamp** - When event occurred
- **Event type** - started, progress_XX, completed, etc.
- **Metadata** - Additional details (processed count, errors, etc.)

### Timeline View

Events displayed chronologically:
```
[Started] 10:00:00 AM
  ↓ 
[25%] 10:05:00 AM - 250 keys processed
  ↓
[50%] 10:10:00 AM - 500 keys processed
  ↓
[75%] 10:15:00 AM - 750 keys processed
  ↓
[Completed] 10:20:00 AM - 1000 keys processed, 2 errors
```

## Clearing Filters

Click **Clear All Filters** button to reset all filters to defaults:
- Status: All
- Operation Type: All
- Namespace: All
- Date Range: Last 30 days
- Job ID: (empty)
- Min Errors: (empty)
- Sort: Started At, Descending

## Pagination

Job History supports pagination for large job lists:
- **Per page:** 50 jobs (default)
- **Navigation:** Previous / Next buttons
- **Total count:** Shown in UI

**Example:**
"Showing 1-50 of 237 jobs"

## Use Cases

### Finding Failed Operations

1. Set Status filter to "Failed"
2. Sort by "Started At" descending
3. Click job cards to view error details

### Tracking Recent Backups

1. Set Operation Type to "R2 Backup"
2. Set Date Range to "Last 7 days"
3. Verify all critical namespaces backed up

### Investigating Errors

1. Set Min Errors to "5" (or threshold)
2. Sort by "Error Count" descending
3. Review jobs with most errors

### Monitoring Large Operations

1. Set Sort to "Total Keys" descending
2. View largest operations
3. Check for performance issues

### Audit Recent Changes

1. Set Namespace filter to specific namespace
2. Set Date Range to "Last 24 hours"
3. Review all operations on that namespace

## Job Metadata

Each job stores comprehensive metadata:

```json
{
  "job_id": "job_abc123",
  "user_email": "user@example.com",
  "namespace_id": "a1b2c3d4...",
  "operation_type": "export",
  "status": "completed",
  "total_keys": 1000,
  "processed_keys": 1000,
  "error_count": 2,
  "current_key": "user:999",
  "percentage": 100,
  "started_at": "<YYYY-MM-DDTHH:MM:SS.000Z>",
  "completed_at": "<YYYY-MM-DDTHH:MM:SS.000Z>",
  "metadata": {
    "format": "json",
    "collision": "overwrite"
  }
}
```

## Integration with Other Features

### From Progress Dialog

After any bulk operation completes, click **View History** button in the progress dialog to jump directly to Job History filtered to that job.

### From Audit Log

Audit log entries link to associated jobs. Click job ID in audit log to view in Job History.

> **Note:** Scheduled threshold monitoring events are tracked exclusively in the Audit Log, not in Job History, as they are automated system checks rather than user-initiated operations.

### From API

Get job history programmatically:
```bash
GET /api/jobs?limit=50&offset=0&status=completed
```

See **[[API Reference]]** for details.

## Best Practices

### Regular Review

**Daily:**
- Check for failed jobs
- Review error counts
- Verify critical operations completed

**Weekly:**
- Review all operations
- Check for performance issues
- Verify backup operations

**Monthly:**
- Analyze operation trends
- Identify optimization opportunities
- Archive old job data if needed

### Error Monitoring

**Set up alerts:**
- Monitor for failed jobs
- Track high error counts
- Watch for long-running jobs

**Investigate:**
- Jobs with >5% error rate
- Repeated failures on same namespace
- Unexpected job durations

### Documentation

**Track important jobs:**
- Note job IDs for major operations
- Document error resolutions
- Record performance benchmarks

## Performance Insights

Job History helps identify performance issues:

### Slow Operations

**Indicators:**
- Jobs taking longer than expected
- Low keys/second rate
- Extended time between milestones

**Causes:**
- Large key values
- Network latency
- High system load
- Many metadata operations

### High Error Rates

**Indicators:**
- Error count >10% of total keys
- Repeated errors on same keys
- Consistent failures

**Causes:**
- Invalid data format
- Permission issues
- Rate limiting
- Key conflicts

## API Reference

### List Jobs

```bash
GET /api/jobs?limit=50&offset=0
```

**Query parameters:**
- `limit` - Results per page (default: 50)
- `offset` - Pagination offset (default: 0)
- `status` - Filter by status
- `operation_type` - Filter by operation
- `namespace_id` - Filter by namespace
- `start_date` - Filter by start date (ISO 8601)
- `end_date` - Filter by end date (ISO 8601)
- `job_id` - Search by job ID (partial match)
- `min_errors` - Filter by minimum error count
- `sort_by` - Column to sort by
- `sort_order` - Sort direction (asc/desc)

**Response:**
```json
{
  "success": true,
  "data": {
    "jobs": [...],
    "total": 100,
    "limit": 50,
    "offset": 0
  }
}
```

### Get Job Events

```bash
GET /api/jobs/:jobId/events
```

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "event_type": "started",
      "timestamp": "<YYYY-MM-DDTHH:MM:SS.000Z>",
      "metadata": {}
    },
    {
      "event_type": "progress_25",
      "timestamp": "<YYYY-MM-DDTHH:MM:SS.000Z>",
      "metadata": {
        "processed": 250,
        "total": 1000
      }
    }
  ]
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

## Troubleshooting

### Job History Empty

**Causes:**
- No operations performed yet
- Different user account
- D1 database not initialized

**Solution:**
- Perform a bulk operation
- Verify logged in with correct account
- Check D1 database tables exist

### Jobs Not Updating

**Causes:**
- Polling stopped
- Browser tab inactive
- Network issues

**Solution:**
- Refresh page
- Keep tab active
- Check network connection

### Can't Find Specific Job

**Causes:**
- Wrong filters applied
- Job older than date range
- Job belongs to different user

**Solution:**
- Clear all filters
- Expand date range
- Search by job ID

## Next Steps

- **[[Bulk Operations]]** - Understanding job creation
- **[[Audit Logging]]** - Additional operation tracking
- **[[API Reference]]** - Programmatic job access
- **[[Troubleshooting]]** - Common issues

