# Architecture

Discover the powerful, edge-native system design behind KV Manager. Built for uncompromising speed, scalability, and resilience across Cloudflare's global network.

## System Overview

KV Manager is built as a full-stack application deployed on Cloudflare's edge network:

```
┌─────────────┐
│   Browser   │ (React + TypeScript + Vite)
└──────┬──────┘
       │ HTTPS
       │
┌──────▼──────────────────────────────────────┐
│     Cloudflare Workers (Edge Runtime)       │
│  ┌─────────────────────────────────────┐   │
│  │    KV Manager Worker (TypeScript)    │   │
│  │  - API Routes                        │   │
│  │  - Auth Validation (Cloudflare Access)│  │
│  │  - Business Logic                    │   │
│  └─────────────────────────────────────┘   │
└──────┬──────────────────────────────────────┘
       │
       ├──── Cloudflare KV (Key-Value Storage)
       ├──── D1 Database (SQLite - Metadata)
       ├──── R2 Storage (Backups)
       ├──── Durable Objects (Orchestration)
       └──── Scheduled Tasks (Cron Triggers)
              └─ Polling Cloudflare Analytics GraphQL API
```

## Frontend Architecture

### Technology Stack

- **React** - UI framework
- **TypeScript** - Type safety
- **Vite** - Build tool and dev server
- **Tailwind CSS** - Utility-first styling
- **shadcn/ui** - Component library
- **TanStack Query** - Data fetching and caching

### Component Structure

```
src/
├── components/          # React components
│   ├── ui/             # shadcn/ui components
│   ├── layout/         # Layout components
│   ├── namespaces/     # Namespace management
│   ├── keys/           # Key operations
│   ├── search/         # Search interface
│   ├── jobs/           # Job history
│   └── audit/          # Audit logging
├── hooks/              # Custom React hooks
│   ├── useNamespaces   # Namespace data
│   ├── useKeys         # Key operations
│   ├── useJobProgress  # Progress tracking
│   └── useAuth         # Authentication
├── lib/                # Utilities
│   ├── api.ts          # API client
│   ├── utils.ts        # Helper functions
│   └── constants.ts    # Constants
└── App.tsx             # Main application
```

### State Management

**TanStack Query** for server state:
- Automatic caching
- Background refetching
- Optimistic updates
- Devtools integration

**React hooks** for local state:
- Component-level state
- Form state
- UI state (modals, dialogs)

### Routing

Client-side routing with React Router:
- `/` - Namespaces view
- `/namespace/:id` - Key list
- `/search` - Search interface
- `/jobs` - Job history
- `/audit` - Audit logging

## Backend Architecture

### Cloudflare Workers

Single Worker handles all API requests:

```typescript
// worker/index.ts
export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    // Auth validation
    const user = await validateAuth(request, env);
    
    // Route to handler
    const response = await router.handle(request, env, user);
    
    // Add CORS headers
    return corsify(response);
  },
  async scheduled(event: ScheduledEvent, env: Env, ctx: ExecutionContext) {
    // Process monitoring thresholds via Cloudflare Analytics GraphQL API
    ctx.waitUntil(processCronTriggers(event, env));
  }
}
```

### Route Structure

```
worker/
├── index.ts            # Entry point
├── router.ts           # Request routing
├── routes/             # API route handlers
│   ├── namespaces.ts   # Namespace operations
│   ├── keys.ts         # Key operations
│   ├── metadata.ts     # Metadata/tags
│   ├── search.ts       # Search functionality
│   ├── import-export.ts# Import/export
│   ├── r2-backup.ts    # R2 operations
│   ├── jobs.ts         # Job management
│   └── audit.ts        # Audit logging
├── utils/              # Utilities
│   ├── auth.ts         # Authentication
│   ├── cors.ts         # CORS handling
│   ├── kv.ts           # KV utilities
│   ├── d1.ts           # D1 utilities
│   └── r2.ts           # R2 utilities
├── durable-objects/    # Durable Objects
│   ├── ImportExportDO  # Import/export orchestration
│   └── BulkJobDO       # Bulk operation orchestration
└── types/              # TypeScript types
    └── index.ts        # Shared types
```

## Data Storage

### Cloudflare KV

**Purpose:** Primary key-value storage

**What's stored:**
- Key names and values
- KV native metadata (up to 1024 bytes)
- TTL/expiration data

**Operations:**
- `GET` - Read key value
- `PUT` - Write/update key
- `DELETE` - Remove key
- `LIST` - List keys with pagination

**Characteristics:**
- Eventually consistent
- Global replication
- Low latency reads
- Cursor-based pagination

### D1 Database (SQLite)

**Purpose:** Metadata, tags, and audit trails

**Tables:**
- `key_metadata` - Custom metadata and tags
- `audit_log` - Operation history
- `bulk_jobs` - Job tracking
- `job_audit_events` - Job lifecycle events
- `namespace_metadata` - Namespace stats
- `monitoring_thresholds` - Alert thresholds
- `monitoring_state` - Current alert states (including a 15-point penalty mechanism for threshold breaches to prevent alert flapping)

**Characteristics:**
- Relational data
- SQL queries
- Indexes for performance
- Transactional

### R2 Storage

**Purpose:** Cloud backups

**What's stored:**
- Namespace backups (JSON/NDJSON)
- Organized by namespace and timestamp

**Structure:**
```
backups/
└── {namespace_id}/
    ├── {timestamp_1}.json
    ├── {timestamp_2}.json
    └── {timestamp_3}.ndjson
```

**Characteristics:**
- S3-compatible API
- No egress fees
- Unlimited storage
- Object versioning

### Durable Objects

**Purpose:** Stateful orchestration for bulk operations

**Classes:**
- `BulkOperationDO` - Manages bulk delete, copy, TTL, and tag operations
- `ImportExportDO` - Manages import and export operations

**Responsibilities:**
- Job queue management
- Progress tracking
- Error handling
- Event logging

**Characteristics:**
- Single-instance consistency
- Persistent state
- Event-driven
- Fault-tolerant

## Authentication Flow

### Cloudflare Access Integration

```
┌─────────┐
│ Browser │
└────┬────┘
     │
     │ 1. Request to KV Manager
     ▼
┌─────────────────┐
│ Cloudflare Edge │
└────┬────────────┘
     │
     │ 2. Check Cloudflare Access
     ▼
┌──────────────────┐
│ Access Policies  │ (GitHub SSO, Google, etc.)
└────┬─────────────┘
     │
     │ 3. JWT Token issued
     ▼
┌──────────────┐
│  KV Manager  │
│    Worker    │
└────┬─────────┘
     │
     │ 4. Validate JWT
     │ 5. Extract user email
     │ 6. Process request
     ▼
```

### JWT Validation

```typescript
// Authentication validation is handled centrally.
// See Authentication.md for the exact security implementation details.
async function validateAuth(request: Request, env: Env) {
  // ... JWT validation logic defers to security configurations ...
}
```

## Progress Tracking

### HTTP Polling Architecture

KV Manager uses HTTP polling for simplicity and reliability:

```
┌─────────┐                    ┌──────────┐
│ Browser │                    │  Worker  │
└────┬────┘                    └────┬─────┘
     │                              │
     │ 1. Start bulk operation      │
     ├─────────────────────────────>│
     │                              │
     │ 2. Return job_id immediately │
     │<─────────────────────────────┤
     │                              │
     │ 3. Poll /api/jobs/:jobId     │
     ├─────────────────────────────>│
     │     (every 1 second)         │
     │                              │
     │ 4. Return progress           │
     │<─────────────────────────────┤
     │    {processed: 100/1000}     │
     │                              │
     │ 5. Continue polling          │
     ├─────────────────────────────>│
     │                              │
     │ 6. Return final status       │
     │<─────────────────────────────┤
     │    {status: "completed"}     │
     │                              │
```

### Progress Updates

**Job status stored in D1:**
```sql
UPDATE bulk_jobs 
SET processed_keys = ?,
    current_key = ?,
    percentage = ?,
    error_count = ?
WHERE job_id = ?
```

**Polling endpoint:**
```typescript
GET /api/jobs/:jobId
```

**Response:**
```json
{
  "status": "running",
  "total_keys": 1000,
  "processed_keys": 250,
  "current_key": "user:250",
  "percentage": 25,
  "error_count": 2
}
```

## Bulk Operation Processing

### Durable Object Workflow

```
1. Client Request
   ↓
2. Create Job in D1
   ↓
3. Send to Durable Object
   ↓
4. DO Processes in Batches
   ├─ Batch 1 (1000 keys)
   ├─ Batch 2 (1000 keys)
   └─ Batch N (remaining)
   ↓
5. Update Progress in D1
   ├─ Every 100 keys
   ├─ Log events (25%, 50%, 75%)
   └─ Track errors
   ↓
6. Complete Job
   ↓
7. Final Status in D1
```

### Error Handling

**Per-key errors:**
- Continue processing
- Log error to job
- Increment error counter

**Critical errors:**
- Stop processing
- Mark job as failed
- Log detailed error

**Retries:**
- 3 automatic retries per key
- Exponential backoff
- Log retry attempts

## API Design

### RESTful Principles

- Resource-based URLs
- HTTP methods for operations
- Standard status codes
- JSON request/response

**Example:**
```
GET    /api/namespaces           # List
POST   /api/namespaces           # Create
DELETE /api/namespaces/:id       # Delete
PATCH  /api/namespaces/:id       # Update

GET    /api/keys/:ns/:key        # Read
PUT    /api/keys/:ns/:key        # Create/Update
DELETE /api/keys/:ns/:key        # Delete
```

### Response Format

**Success:**
```json
{
  "success": true,
  "data": { ... }
}
```

**Error:**
```json
{
  "success": false,
  "error": "Error message",
  "details": { ... }
}
```

### CORS & Cross-Origin Protection

```typescript
// worker/utils/cors.ts
// Credentialed CORS headers are only emitted for same-origin requests,
// origins explicitly configured in ALLOWED_ORIGINS, or localhost in local mock dev:
if (origin !== '' && isAllowedOrigin(origin, url, isLocalDev, env.ALLOWED_ORIGINS)) {
  return {
    'Access-Control-Allow-Origin': origin,
    'Access-Control-Allow-Methods': 'GET, POST, PUT, DELETE, OPTIONS, PATCH',
    'Access-Control-Allow-Headers': 'Content-Type, Authorization, cf-access-jwt-assertion',
    'Access-Control-Allow-Credentials': 'true',
    Vary: 'Origin'
  };
}
return { Vary: 'Origin' };
```

## Deployment

### Build Process

```bash
# Frontend build
npm run build
# Output: dist/

# Worker build (automatic)
# TypeScript compiled to JS
# Bundled with esbuild
```

### Deployment Command

```bash
wrangler deploy
```

**What happens:**
1. Frontend files uploaded to Worker
2. Worker code compiled and bundled
3. Deployed to Cloudflare's edge network
4. Durable Objects migrated if needed
5. DNS updated (if using custom domain)

### Environment-Specific Config

**Development:**
- `wrangler.dev.toml`
- Local D1 database
- Local R2 emulation
- `--local` flag

**Production:**
- `wrangler.toml`
- Remote D1 database
- Real R2 bucket
- Secrets for credentials

## Performance Considerations

### Edge Computing Benefits

- **Global distribution** - Low latency worldwide
- **Auto-scaling** - Handles traffic spikes
- **Cold starts** - <1ms (already warm)
- **Concurrent requests** - Unlimited

### Caching Strategy

**Frontend:**
- React Query cache (5 minutes)
- Stale-while-revalidate
- Background refetch

**Worker:**
- No caching (always fresh data)
- KV is already fast (<10ms reads)

### Optimization Techniques

**Pagination:**
- List operations limited to 100-1000 keys
- Cursor-based for efficient large lists

**Batch processing:**
- Bulk operations in chunks of 1000
- Parallel processing where possible
- Progress updates every 100 keys

**Database indexes:**
- All foreign keys indexed
- Timestamp columns indexed
- Composite indexes for common queries

## Security Architecture

### Layers of Security

1. **Cloudflare Access** - Authentication and authorization
2. **JWT Validation** - Token verification
3. **CORS** - Origin restrictions
4. **Input Validation** - Request sanitization
5. **Audit Logging** - Operation tracking

### Data Protection

**In Transit:**
- HTTPS everywhere
- TLS 1.3
- Certificate pinning

**At Rest:**
- Cloudflare KV encryption
- D1 encryption
- R2 encryption

**Access Control:**
- JWT-based authentication
- User-level permissions
- Namespace-level isolation

## Monitoring and Observability

### Logging

**Worker logs:**
- All requests logged
- Errors with stack traces
- Performance metrics

**Access:**
```bash
wrangler tail
```

### Metrics

**Cloudflare Dashboard:**
- Request count
- Error rate
- Response time
- Bandwidth usage

**D1 Queries:**
- Query performance
- Storage usage
- Connection pooling

### Error Tracking

**Client-side:**
- Browser console errors
- Network errors
- API error responses

**Server-side:**
- Worker exceptions
- D1 errors
- KV operation failures

## Scalability

### Horizontal Scaling

**Automatic:**
- Cloudflare Workers scale automatically
- No configuration needed
- Handles millions of requests

**Limits:**
- Workers: Subject to Cloudflare plan limits (Generally Available)
- D1: Subject to Cloudflare plan limits (Generally Available)
- R2: Subject to Cloudflare plan limits (Generally Available)
- KV: Subject to Cloudflare plan limits (Generally Available)

### Vertical Scaling

**Not applicable:**
- Serverless architecture
- Resources allocated per request
- No VM sizing needed

### Bottlenecks

**Potential:**
- D1 database size (Subject to Cloudflare plan limits)
- Durable Object concurrency
- R2 operation rates

**Mitigations:**
- Batch operations efficiently
- Use pagination
- Archive old data
- Multiple namespaces for isolation

## Future Architecture Considerations

### Planned Enhancements

- **API rate limiting** - Per-user limits
- **Multi-region D1** - Lower latency globally
- **Advanced analytics** - Usage dashboards

### Extension Points

- **Custom metadata schemas** - Validation rules
- **Plugin system** - Custom operations
- **Third-party integrations** - Zapier, Make, etc.
- **CLI tool** - Command-line interface

## Next Steps

- **[[API Reference]]** - Complete API documentation
- **[[Database Schema]]** - D1 schema details
- **[[Security Best Practices]]** - Hardening your deployment
- **[[Troubleshooting]]** - Common issues and solutions

