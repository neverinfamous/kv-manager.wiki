# API Reference

Unlock the full potential of your key-value storage with our comprehensive, high-performance API. Effortlessly integrate and scale your applications with KV Manager's robust endpoints.

## Base URL

- **Production:** Your Worker URL (e.g., `https://kv-manager.yourteam.workers.dev`)
- **Development:** `http://localhost:8787`

## Authentication

All production API requests require a valid Cloudflare Access JWT token.

**Header:**
```
cf-access-jwt-assertion: YOUR_JWT_TOKEN
```

**Note:** Authentication is bypassed for `localhost` requests in development.

## Response Format

### Success Response

```json
{
  "success": true,
  "data": { ... }
}
```

### Error Response

```json
{
  "success": false,
  "error": "Error message"
}
```

## Endpoints

### Namespaces

#### List Namespaces

```http
GET /api/namespaces
```

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": "a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6",
      "title": "my-namespace",
      "supports_url_encoding": true
    }
  ]
}
```

#### Create Namespace

```http
POST /api/namespaces
```

**Body:**
```json
{
  "title": "my-new-namespace"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "...",
    "title": "my-new-namespace"
  }
}
```

#### Delete Namespace

```http
DELETE /api/namespaces/:id
```

**Response:**
```json
{
  "success": true
}
```

#### Rename Namespace

```http
PATCH /api/namespaces/:id/rename
```

**Body:**
```json
{
  "title": "new-namespace-name"
}
```

**Response:**
```json
{
  "success": true
}
```

#### Get Namespace Info

```http
GET /api/namespaces/:id/info
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "...",
    "title": "my-namespace",
    "keyCount": 1234,
    "firstAccessed": "2025-11-01T12:00:00.000Z",
    "lastAccessed": "2025-11-21T15:30:00.000Z"
  }
}
```

### Keys

#### List Keys

```http
GET /api/keys/:namespaceId/list?limit=100&cursor=optional
```

**Query Parameters:**
- `limit` (optional) - Number of keys to return (default: 100, max: 1000)
- `cursor` (optional) - Pagination cursor from previous response

**Response:**
```json
{
  "success": true,
  "data": {
    "keys": [
      {
        "name": "user:123",
        "expiration": 1735689600,
        "metadata": {
          "type": "user"
        }
      }
    ],
    "cursor": "next_page_cursor",
    "list_complete": false
  }
}
```

#### Get Key

```http
GET /api/keys/:namespaceId/:keyName
```

**Response:**
```json
{
  "success": true,
  "data": {
    "value": "John Doe",
    "metadata": {
      "type": "user"
    }
  }
}
```

#### Create/Update Key

```http
PUT /api/keys/:namespaceId/:keyName
```

**Body:**
```json
{
  "value": "New value",
  "ttl": 3600,
  "metadata": {
    "type": "example"
  }
}
```

**Fields:**
- `value` (required) - Key value (string)
- `ttl` (optional) - Time-to-live in seconds (minimum 60)
- `expiration` (optional) - Unix timestamp for absolute expiration
- `metadata` (optional) - KV Native Metadata (max 1024 bytes)

**Response:**
```json
{
  "success": true
}
```

#### Delete Key

```http
DELETE /api/keys/:namespaceId/:keyName
```

**Response:**
```json
{
  "success": true
}
```

#### Bulk Delete

```http
POST /api/keys/:namespaceId/bulk-delete
```

**Body:**
```json
{
  "keys": ["key1", "key2", "key3"]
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

**Note:** Use polling endpoint `/api/jobs/:jobId` to track progress.

#### Bulk Copy

```http
POST /api/keys/:namespaceId/bulk-copy
```

**Body:**
```json
{
  "keys": ["key1", "key2"],
  "targetNamespaceId": "target_namespace_id"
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

#### Bulk TTL Update

```http
POST /api/keys/:namespaceId/bulk-ttl
```

**Body:**
```json
{
  "keys": ["key1", "key2"],
  "ttl": 3600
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

### Metadata & Tags

#### Get Metadata and Tags

```http
GET /api/metadata/:namespaceId/:keyName
```

**Response:**
```json
{
  "success": true,
  "data": {
    "custom_metadata": {
      "email": "user@example.com",
      "extended_info": "..."
    },
    "tags": ["production", "active"]
  }
}
```

#### Update Metadata and Tags

```http
PUT /api/metadata/:namespaceId/:keyName
```

**Body:**
```json
{
  "custom_metadata": {
    "email": "user@example.com"
  },
  "tags": ["production", "active", "premium"]
}
```

**Response:**
```json
{
  "success": true
}
```

#### Bulk Tag Operation

```http
POST /api/metadata/:namespaceId/bulk-tag
```

**Body:**
```json
{
  "keys": ["key1", "key2"],
  "tags": ["production", "v2"],
  "operation": "add"
}
```

**Operations:**
- `add` - Add tags to existing tags
- `remove` - Remove specified tags
- `replace` - Replace all tags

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

### Search

#### Search Keys

```http
GET /api/search?query=user&namespaceId=...&tags=production,cache
```

**Query Parameters:**
- `query` (optional) - Key name pattern (partial match)
- `namespaceId` (optional) - Filter to specific namespace
- `tags` (optional) - Comma-separated tags (all must match)

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "namespace_id": "...",
      "key_name": "user:123",
      "custom_metadata": {...},
      "tags": ["production", "active"]
    }
  ]
}
```

**Note:** Only searches keys with metadata in D1. External keys must be indexed first.

### Import/Export

#### Export Namespace

```http
GET /api/export/:namespaceId?format=json
```

**Query Parameters:**
- `format` (optional) - `json` or `ndjson` (default: `json`)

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

#### Import to Namespace

```http
POST /api/import/:namespaceId?collision=overwrite
```

**Query Parameters:**
- `collision` (optional) - `skip`, `overwrite`, or `fail` (default: `skip`)

**Body:** JSON or NDJSON array of key objects

**Example:**
```json
[
  {
    "name": "key1",
    "value": "value1",
    "ttl": 3600,
    "metadata": {"type": "example"},
    "custom_metadata": {"extended": "data"},
    "tags": ["production"]
  }
]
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

#### Get Job Status

```http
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
    "total_keys": 1000,
    "processed_keys": 500,
    "error_count": 0,
    "current_key": "user:500",
    "percentage": 50,
    "started_at": "2025-11-21T12:00:00.000Z",
    "completed_at": null
  }
}
```

**Status Values:**
- `queued` - Job is queued
- `running` - Job is in progress
- `completed` - Job finished successfully
- `failed` - Job failed with errors

#### Download Export

```http
GET /api/jobs/:jobId/download
```

**Response:** File download (JSON or NDJSON)

### R2 Backup & Restore

#### List R2 Backups

```http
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

#### Backup to R2

```http
POST /api/r2-backup/:namespaceId?format=json
```

**Query Parameters:**
- `format` (optional) - `json` or `ndjson` (default: `json`)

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

#### Restore from R2

```http
POST /api/r2-restore/:namespaceId
```

**Body:**
```json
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

**Note:** Restore always overwrites existing keys.

### Job History

#### List Jobs

```http
GET /api/jobs?limit=50&offset=0&status=completed&operation_type=export
```

**Query Parameters:**
- `limit` (optional) - Results per page (default: 50)
- `offset` (optional) - Pagination offset (default: 0)
- `status` (optional) - Filter by status
- `operation_type` (optional) - Filter by operation type
- `namespace_id` (optional) - Filter by namespace
- `start_date` (optional) - Filter by start date (ISO timestamp)
- `end_date` (optional) - Filter by end date (ISO timestamp)
- `job_id` (optional) - Search by job ID (partial match)
- `min_errors` (optional) - Filter jobs with error_count >= threshold
- `sort_by` (optional) - Column to sort by (default: `started_at`)
- `sort_order` (optional) - `asc` or `desc` (default: `desc`)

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

#### Get Job Events

```http
GET /api/jobs/:jobId/events
```

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "event_type": "started",
      "timestamp": "2025-11-21T12:00:00.000Z",
      "metadata": {}
    },
    {
      "event_type": "progress_25",
      "timestamp": "2025-11-21T12:05:00.000Z",
      "metadata": {
        "processed": 250,
        "total": 1000
      }
    }
  ]
}
```

**Event Types:**
- `started` - Job started
- `progress_25` - 25% complete
- `progress_50` - 50% complete
- `progress_75` - 75% complete
- `completed` - Job completed
- `failed` - Job failed

### Audit Logs

#### Get Namespace Audit Log

```http
GET /api/audit/:namespaceId?limit=100&offset=0&operation=create
```

**Query Parameters:**
- `limit` (optional) - Results per page (default: 100)
- `offset` (optional) - Pagination offset (default: 0)
- `operation` (optional) - Filter by operation type (e.g., `create`, `update`, `delete`, `threshold_create`, `threshold_update`, `threshold_delete`, `threshold_breached`, `threshold_resolved`)

**Response:**
```json
{
  "success": true,
  "result": [
    {
      "id": 123,
      "namespace_id": "...",
      "key_name": "user:123",
      "operation": "create",
      "user_email": "user@example.com",
      "timestamp": "2025-11-21T12:00:00.000Z",
      "details": "Created key with TTL"
    }
  ]
}
```

#### Get User Audit Log

```http
GET /api/audit/user/:userEmail?limit=100&offset=0
```

**Response:** Same format as namespace audit log

### Admin Utilities

#### Sync Keys to Search Index

```http
POST /api/admin/sync-keys/:namespaceId
```

Indexes all keys in a namespace for search. Useful for keys created outside the UI.

**Response:**
```json
{
  "success": true,
  "data": {
    "total_keys": 1000,
    "synced": 1000
  }
}
```

### Backup & Restore (Single Version)

#### Create Backup

```http
POST /api/backup/:namespaceId/:keyName/undo
```

Creates a backup of the current key value before modification.

**Response:**
```json
{
  "success": true
}
```

#### Check Backup Exists

```http
GET /api/backup/:namespaceId/:keyName/check
```

**Response:**
```json
{
  "success": true,
  "data": {
    "exists": true,
    "timestamp": "2025-11-21T12:00:00.000Z"
  }
}
```

### Monitoring Thresholds

**Note:** To prevent alert flapping, threshold breaches are subject to a 15-point penalty mechanism. Once a threshold is breached, the metric must recover past the threshold by 15 points (or 15%) before the state is considered resolved.

#### List Thresholds

```http
GET /api/thresholds
```

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": "thr_123",
      "namespace_id": "a1b2c3d4e5f6g7h8",
      "metric": "key_count",
      "operator": "gt",
      "value": 10000,
      "severity": "warning",
      "enabled": 1
    }
  ]
}
```

#### Create Threshold

```http
POST /api/thresholds
```

**Body:**
```json
{
  "namespace_id": "a1b2c3d4e5f6g7h8",
  "metric": "key_count",
  "operator": "gt",
  "value": 10000,
  "severity": "warning",
  "enabled": 1
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "thr_abc123"
  }
}
```

#### Update Threshold

```http
PUT /api/thresholds/:id
```

**Body:**
```json
{
  "value": 15000,
  "severity": "critical"
}
```

**Response:**
```json
{
  "success": true
}
```

#### Delete Threshold

```http
DELETE /api/thresholds/:id
```

**Response:**
```json
{
  "success": true
}
```

## Rate Limits

- **Bulk Operations:** Processed in batches of 10,000 keys
- **List Keys:** Max 1000 keys per request
- **API Requests:** Subject to Cloudflare Workers rate limits

## Error Codes

| Code | Description |
|------|-------------|
| 400 | Bad Request - Invalid parameters |
| 401 | Unauthorized - Missing or invalid JWT |
| 403 | Forbidden - Access denied |
| 404 | Not Found - Resource doesn't exist |
| 500 | Internal Server Error - Worker error |

## Webhooks

KV Manager supports webhook notifications for key events and bulk operations.

### List Webhooks

```http
GET /api/webhooks
```

**Response:**
```json
{
  "success": true,
  "result": {
    "webhooks": [
      {
        "id": "whk_abc123",
        "name": "Slack Notifications",
        "url": "https://hooks.slack.com/services/...",
        "events": "[\"job_failed\",\"backup_complete\"]",
        "enabled": 1,
        "created_at": "2025-12-01T10:00:00Z",
        "updated_at": "2025-12-01T10:00:00Z"
      }
    ]
  }
}
```

### Create Webhook

```http
POST /api/webhooks
```

**Body:**
```json
{
  "name": "My Webhook",
  "url": "https://example.com/webhook",
  "secret": "optional-hmac-secret",
  "events": ["key_create", "key_delete", "job_failed"],
  "enabled": true
}
```

### Update Webhook

```http
PUT /api/webhooks/:id
```

**Body:**
```json
{
  "name": "Updated Name",
  "enabled": false
}
```

### Delete Webhook

```http
DELETE /api/webhooks/:id
```

### Test Webhook

```http
POST /api/webhooks/:id/test
```

**Response:**
```json
{
  "success": true,
  "result": {
    "success": true,
    "statusCode": 200,
    "statusText": "OK"
  }
}
```

### Supported Events

| Event | Trigger |
|-------|---------|
| `key_create` | Key created |
| `key_update` | Key updated |
| `key_delete` | Key deleted |
| `bulk_delete_complete` | Bulk delete finished |
| `bulk_copy_complete` | Bulk copy finished |
| `bulk_ttl_complete` | Bulk TTL update finished |
| `bulk_tag_complete` | Bulk tag operation finished |
| `import_complete` | Import finished |
| `export_complete` | Export finished |
| `backup_complete` | R2 backup finished |
| `restore_complete` | R2 restore finished |
| `job_failed` | Any job failed |
| `batch_complete` | Batch operation finished |

### Webhook Payload

```json
{
  "event": "key_create",
  "timestamp": "2025-12-01T10:00:00.000Z",
  "data": {
    "namespace_id": "abc123",
    "key_name": "my-key",
    "user_email": "user@example.com"
  }
}
```

### HMAC Signature

When a secret is configured, webhooks include an `X-Webhook-Signature` header:

```
X-Webhook-Signature: sha256=<hex-encoded-hmac>
```

## Centralized Error Logging

KV Manager uses a centralized error logging system with consistent format:

```
[LEVEL] [module] [CODE] message (context)
```

**Example:**
```
[ERROR] [keys] [KEY_CREATE_FAILED] Failed to create key (ns: abc123) (key: my-key)
```

### Error Code Prefixes

| Module | Prefix |
|--------|--------|
| namespaces | `NS` |
| keys | `KEY` |
| metadata | `META` |
| search | `SRC` |
| audit | `AUD` |
| backup | `BKP` |
| import_export | `IO` |
| bulk | `BLK` |
| webhooks | `WHK` |
| r2_backup | `R2` |

## Next Steps

- **[[User Guide]]** - Learn the UI
- **[[Bulk Operations]]** - Advanced bulk processing
- **[[Troubleshooting]]** - Common API issues

