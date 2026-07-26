# Progress Tracking

Gain crystal-clear visibility into your bulk operations. KV Manager's advanced real-time progress tracking ensures you are always informed, providing precise, up-to-the-second updates on your most intensive tasks.

## Overview

KV Manager uses **HTTP polling** for progress tracking instead of WebSockets for simplicity and reliability:
- **No persistent connections** - No WebSocket overhead
- **Simple implementation** - Standard HTTP requests
- **Reliable** - Works through all proxies and firewalls
- **Real-time updates** - 1-second polling interval
- **Job persistence** - Progress survives page refreshes

## How It Works

### Architecture

```
┌──────────┐                    ┌─────────────┐
│ Browser  │                    │   Worker    │
│          │                    │             │
│ ┌──────┐ │                    │ ┌─────────┐ │
│ │ UI   │ │  1. Start bulk op  │ │  API    │ │
│ │      │─┼───────────────────>│ │  Route  │ │
│ │      │ │                    │ │         │ │
│ │      │ │  2. Return job_id  │ │         │ │
│ │      │<┼────────────────────│ └────┬────┘ │
│ │      │ │                    │      │      │
│ │      │ │                    │      v      │
│ │      │ │                    │ ┌─────────┐ │
│ │      │ │                    │ │ Durable │ │
│ │      │ │                    │ │ Object  │ │
│ │      │ │                    │ │         │ │
│ └───┬──┘ │                    │ │ Process │ │
│     │    │                    │ │  Keys   │ │
│  ┌──v───┐│                    │ │         │ │
│  │Poll  ││  3. GET job status │ │    ▼    │ │
│  │Timer ││───────────────────>│ │ Update  │ │
│  │      ││    (every 1s)      │ │   D1    │ │
│  │      ││                    │ └─────────┘ │
│  │      ││  4. Return progress│      │      │
│  │      ││<───────────────────│<─────┘      │
│  └──────┘│   {processed: 250} │             │
│          │                    │             │
└──────────┘                    └─────────────┘
```

### Step-by-Step Flow

1. **User starts bulk operation**
   - Click button (export, import, bulk delete, etc.)
   - Operation details sent to API

2. **Worker creates job**
   - Generate unique job_id
   - Insert row in `bulk_jobs` table (D1)
   - Status: "queued"

3. **Immediate response**
   - Return job_id to client
   - Client opens progress dialog
   - Start polling timer

4. **Durable Object processes**
   - Pick up job from queue
   - Update status to "running"
   - Process keys in batches
   - Update progress every 100 keys

5. **Client polls for updates**
   - GET `/api/jobs/:jobId` every 1 second
   - Receive current progress
   - Update progress bar and details

6. **Job completes**
   - Final status update (completed/failed)
   - Stop polling
   - Show completion message
   - Option to view Job History

## Polling Implementation

### Frontend (React)

```typescript
// useJobProgress.ts
function useJobProgress(jobId: string) {
  const [progress, setProgress] = useState<JobProgress | null>(null);
  
  useEffect(() => {
    if (!jobId) return;
    
    // Poll every 1 second
    const interval = setInterval(async () => {
      const response = await fetch(`/api/jobs/${jobId}`);
      const data = await response.json();
      
      setProgress(data.data);
      
      // Stop polling when complete
      if (['completed', 'failed'].includes(data.data.status)) {
        clearInterval(interval);
      }
    }, 1000);
    
    return () => clearInterval(interval);
  }, [jobId]);
  
  return progress;
}
```

### Backend (Worker)

```typescript
// GET /api/jobs/:jobId
async function getJobStatus(jobId: string, db: D1Database) {
  const job = await db
    .prepare('SELECT * FROM bulk_jobs WHERE job_id = ?')
    .bind(jobId)
    .first();
  
  return {
    success: true,
    data: {
      job_id: job.job_id,
      status: job.status,
      total_keys: job.total_keys,
      processed_keys: job.processed_keys,
      error_count: job.error_count,
      current_key: job.current_key,
      percentage: job.percentage
    }
  };
}
```

## Progress Updates

### Update Frequency

**In D1 database:**
- Every 100 keys processed
- At milestone percentages (25%, 50%, 75%)
- On errors
- On completion

**Client polling:**
- Every 1 second
- Automatically adjusts to actual update frequency
- Stops when job completes

### Progress Data

Each poll returns:

```json
{
  "success": true,
  "data": {
    "job_id": "job_abc123",
    "status": "running",
    "operation_type": "export",
    "namespace_id": "a1b2c3d4...",
    "total_keys": 1000,
    "processed_keys": 250,
    "error_count": 2,
    "current_key": "user:250",
    "percentage": 25,
    "started_at": "YYYY-MM-DDTHH:MM:SS.000Z",
    "completed_at": null
  }
}
```

### Status Values

- **queued** - Job created, waiting to start
- **running** - Currently processing
- **completed** - Finished successfully
- **failed** - Failed with errors

## UI Components

### Progress Dialog

Displays during operation:

```
┌─────────────────────────────────────┐
│ Exporting Namespace                 │
├─────────────────────────────────────┤
│                                     │
│ ████████████░░░░░░░░░░  50%         │
│                                     │
│ Processed: 500 / 1000 keys          │
│ Errors: 2                           │
│ Current: user:500                   │
│                                     │
│                  ┌─────────────────┐│
│                  │  View History   ││
│                  └─────────────────┘│
└─────────────────────────────────────┘
```

**Components:**
- **Progress bar** - Visual percentage
- **Status text** - Current operation state
- **Key counts** - Processed / Total
- **Error count** - Number of failures
- **Current key** - Key being processed
- **Percentage** - Numeric completion
- **Actions** - View history when complete

### Progress Bar States

**Queued:**
```
░░░░░░░░░░░░░░░░░░░░ 0%
Status: Queued
```

**Processing:**
```
████████████░░░░░░░░ 50%
Status: Processing
Processed: 500 / 1000 keys
```

**Completed:**
```
████████████████████ 100%
Status: Completed
Processed: 1000 / 1000 keys (2 errors)
```

**Failed:**
```
████████░░░░░░░░░░░░ 35%
Status: Failed
Error: Operation failed after 350 keys
```

## Event Logging

### Milestone Events

Jobs log events at key milestones:

**Started (0%):**
```json
{
  "event_type": "started",
  "timestamp": "YYYY-MM-DDTHH:MM:SSZ",
  "metadata": {
    "total_keys": 1000
  }
}
```

**Progress 25%:**
```json
{
  "event_type": "progress_25",
  "timestamp": "YYYY-MM-DDTHH:MM:SSZ",
  "metadata": {
    "processed": 250,
    "total": 1000,
    "errors": 0
  }
}
```

**Progress 50%:**
```json
{
  "event_type": "progress_50",
  "timestamp": "YYYY-MM-DDTHH:MM:SSZ",
  "metadata": {
    "processed": 500,
    "total": 1000,
    "errors": 1
  }
}
```

**Progress 75%:**
```json
{
  "event_type": "progress_75",
  "timestamp": "YYYY-MM-DDTHH:MM:SSZ",
  "metadata": {
    "processed": 750,
    "total": 1000,
    "errors": 2
  }
}
```

**Completed (100%):**
```json
{
  "event_type": "completed",
  "timestamp": "YYYY-MM-DDTHH:MM:SSZ",
  "metadata": {
    "processed": 1000,
    "total": 1000,
    "errors": 2,
    "duration_ms": 1200000
  }
}
```

### Event Timeline

View in Job History:
```
[10:00:00] Started - 0%
    ↓ 5 min
[10:05:00] 25% - 250 keys processed
    ↓ 5 min
[10:10:00] 50% - 500 keys processed (1 error)
    ↓ 5 min
[10:15:00] 75% - 750 keys processed (2 errors)
    ↓ 5 min
[10:20:00] Completed - 1000 keys (2 errors)

Duration: 20 minutes
```

## Performance Metrics

### Polling Overhead

**Network impact:**
- 1 request per second
- ~500 bytes per request/response
- ~30 KB per minute
- ~1.8 MB per hour

**Server impact:**
- Simple SELECT query
- <5ms response time
- Cached by Cloudflare
- Minimal CPU/memory

### Update Latency

**From operation to UI:**
- Durable Object updates D1: <10ms
- Client polls: 1000ms interval
- Total latency: ~1 second

**Acceptable:**
- Most operations take minutes
- 1-second latency imperceptible
- Users can close dialog and check later

## Why HTTP Polling?

### Simplicity

- ✅ Standard REST API
- ✅ No persistent connections
- ✅ Simple implementation
- ✅ Easy debugging
- ✅ Works everywhere

### Reliability

- ✅ Works through all proxies and firewalls
- ✅ No connection drops
- ✅ Automatic retry (browser handles it)
- ✅ No timeout issues
- ✅ Survives page refreshes

### Scalability

- ✅ Stateless (cached by Cloudflare)
- ✅ No connection limits
- ✅ Load balanced automatically
- ✅ Minimal server resources
- ✅ Works with edge network

## Best Practices

### For Users

**During operations:**
- Keep browser tab open
- Don't refresh page unnecessarily
- Note job ID if closing dialog
- Monitor error count

**If tab closes:**
- Job continues in background
- Reopen KV Manager
- Check Job History for status
- Job ID preserved

### For Developers

**Polling frequency:**
- 1 second is optimal
- Don't poll faster (unnecessary load)
- Don't poll slower (poor UX)

**Error handling:**
- Retry failed polls (max 3 times)
- Show connection errors
- Fallback to Job History

**Progress updates:**
- Update every 100 keys minimum
- Log milestone events
- Track current key for debugging

## Troubleshooting

### Progress Not Updating

**Symptoms:**
- Progress stuck at same value
- Percentage not changing

**Causes:**
- Network issues
- Worker error
- Job actually stuck

**Solutions:**
1. Check browser network tab
2. Verify worker is running
3. Check Job History for errors
4. Refresh page to restart polling

### Polling Stops Prematurely

**Symptoms:**
- Progress stops before 100%
- Job shows as running in Job History

**Causes:**
- Browser tab inactive (throttled)
- Network interruption
- JavaScript error

**Solutions:**
1. Keep tab active and visible
2. Check browser console for errors
3. Manually check Job History
4. Restart polling by refreshing

### High Network Usage

**Symptoms:**
- Excessive data transfer
- Slow connection issues

**Cause:**
- Multiple jobs polling simultaneously

**Solution:**
- Normal behavior (1 req/sec per job)
- Each job uses ~30 KB/min
- Stop unnecessary jobs

## API Reference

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
    "status": "running",
    "operation_type": "export",
    "namespace_id": "a1b2c3d4...",
    "total_keys": 1000,
    "processed_keys": 500,
    "error_count": 2,
    "current_key": "user:500",
    "percentage": 50,
    "started_at": "YYYY-MM-DDTHH:MM:SS.000Z",
    "completed_at": null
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
      "timestamp": "YYYY-MM-DDTHH:MM:SS.000Z",
      "metadata": {"total_keys": 1000}
    },
    {
      "event_type": "progress_25",
      "timestamp": "YYYY-MM-DDTHH:MM:SS.000Z",
      "metadata": {"processed": 250}
    }
  ]
}
```

## Future Enhancements

### Planned Features

- **Push notifications** - Mobile/desktop notifications
- **Batch polling** - Check multiple jobs in one request
- **Progress streaming** - Server-sent events (SSE)

### Actively Supported

- **Webhook callbacks** - Webhooks are now actively supported for background jobs and scheduled threshold monitoring alerts. These threshold monitoring events are tracked via the Audit Log to maintain a distinct separation from user-initiated job history.

### Why Not Now

- HTTP polling is sufficient
- Simple and reliable
- No additional infrastructure
- Easy to implement and maintain
- Works for 99% of use cases

## Next Steps

- **[[Job History]]** - Viewing completed jobs
- **[[Bulk Operations]]** - Operations that use progress tracking
- **[[Architecture]]** - System design details
- **[[API Reference]]** - Complete API documentation

