# Configuration

Master your KV Manager deployment with comprehensive configuration options. Tailor your environment for development or production with enterprise-grade security and precision.

## Environment Variables

### Development (.env)

For local development, create a `.env` file in the project root:

```env
VITE_WORKER_API=http://localhost:8787
```

This tells the frontend where to find the worker API.

### Production (Wrangler Secrets)

Production configuration uses Wrangler secrets for sensitive data:

| Secret | Description | Required |
|--------|-------------|----------|
| `ACCOUNT_ID` | Cloudflare Account ID | Yes |
| `API_KEY` | Cloudflare API Token | Yes |
| `TEAM_DOMAIN` | Cloudflare Access team domain | Yes |
| `POLICY_AUD` | Cloudflare Access AUD tag | Yes |

Set secrets with:

```bash
wrangler secret put SECRET_NAME
```

## Wrangler Configuration

### Development (wrangler.dev.toml)

```toml
name = "kv-manager-dev"
main = "worker/index.ts"
compatibility_date = "2024-11-01"

[[d1_databases]]
binding = "DB"
database_name = "kv-manager-metadata-dev"
database_id = "local-dev-database"

[[r2_buckets]]
binding = "R2_BUCKET"
bucket_name = "kv-manager-backups-dev"

[durable_objects]
bindings = [
  { name = "BULK_JOB_ORCHESTRATOR", class_name = "BulkJobOrchestrator" }
]

[triggers]
crons = ['0 * * * *']
```

### Production (wrangler.toml)

```toml
name = "kv-manager"
main = "worker/index.ts"
compatibility_date = "2024-11-01"

[build]
command = "npm run build"
cwd = "./"

[[d1_databases]]
binding = "DB"
database_name = "kv-manager-metadata"
database_id = "YOUR_DATABASE_ID"  # From wrangler d1 create

[[r2_buckets]]
binding = "R2_BUCKET"
bucket_name = "kv-manager-backups"

[durable_objects]
bindings = [
  { name = "BULK_JOB_ORCHESTRATOR", class_name = "BulkJobOrchestrator" }
]

[[migrations]]
tag = "v1"
new_classes = ["BulkJobOrchestrator"]

[triggers]
crons = ['0 * * * *']

routes = [
  { pattern = "kv.yourdomain.com/*", zone_name = "yourdomain.com" }
]
```

## Cloudflare Access Configuration

### Get Your Credentials

**Account ID:**
1. Go to [Cloudflare Dashboard](https://dash.cloudflare.com)
2. Find in URL: `dash.cloudflare.com/{ACCOUNT_ID}/...`

**API Token:**
1. Go to [API Tokens](https://dash.cloudflare.com/profile/api-tokens)
2. Create Custom Token with:
   - **Workers KV Storage** → Edit
   - **D1** → Edit
   - **R2** → Edit (optional)

**Team Domain:**
- Format: `https://yourteam.cloudflareaccess.com`
- Find in [Zero Trust Settings](https://one.dash.cloudflare.com/)

**Policy AUD:**
1. Create Access Application
2. Copy Application Audience (AUD) Tag from application settings

See **[[Authentication]]** for detailed Cloudflare Access setup.

## Optional Configuration

### R2 Bucket (Optional)

R2 backup features require an R2 bucket:

```bash
wrangler r2 bucket create kv-manager-backups
```

Update `bucket_name` in `wrangler.toml`.

**Note:** KV Manager works without R2 configured. Backup features will be disabled.

### Custom Domain

Add custom domain route in `wrangler.toml`:

```toml
routes = [
  { pattern = "kv.yourdomain.com/*", zone_name = "yourdomain.com" }
]
```

Update Cloudflare Access application to use custom domain.

## CORS Configuration

CORS is configured in `worker/utils/cors.ts`:

**Development:**
```typescript
const allowedOrigins = [
  'http://localhost:5173',
  'http://localhost:3000'
];
```

**Production:**
```typescript
const allowedOrigins = [
  'https://kv.yourdomain.com'
];
```

## Next Steps

- **[[Installation]]** - Set up for development
- **[[Production Deployment]]** - Deploy to production
- **[[Authentication]]** - Configure Cloudflare Access
- **[[Docker Deployment]]** - Docker environment variables

