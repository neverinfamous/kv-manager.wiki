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
| `ALLOWED_ORIGINS` | Comma-separated list of additional trusted origins for credentialed CORS (same-origin allowed by default) | No |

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
compatibility_date = "2025-01-01"
compatibility_flags = ["nodejs_compat"]
workers_dev = false
preview_urls = false

[build]
command = "npm run build"

[assets]
directory = "./dist"
binding = "ASSETS"

[[d1_databases]]
binding = "METADATA"
database_name = "kv-manager-metadata"
database_id = "YOUR_DATABASE_ID"  # From wrangler d1 create

[[r2_buckets]]
binding = "BACKUP_BUCKET"
bucket_name = "kv-manager-backups"

[[durable_objects.bindings]]
name = "BULK_OPERATION_DO"
class_name = "BulkOperationDO"
script_name = "kv-manager"

[[durable_objects.bindings]]
name = "IMPORT_EXPORT_DO"
class_name = "ImportExportDO"
script_name = "kv-manager"

[[migrations]]
tag = "v1"
new_classes = ["BulkOperationDO", "ImportExportDO"]

[triggers]
crons = ['0 * * * *']

[[routes]]
pattern = "kv.yourdomain.com"
custom_domain = true
zone_name = "yourdomain.com"
```

> **Security Note:** Keep `workers_dev = false` and `preview_urls = false` when using a custom domain. If you enable either setting, ensure your Cloudflare Access application policy explicitly covers those `*.workers.dev` and preview hostnames.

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

## CORS & Cross-Origin Protection

CORS and state-changing request validation are handled in `worker/utils/cors.ts`:

- **Production (Default):** Same-origin requests (`origin === url.origin`) are automatically trusted. Credentialed CORS headers (`Access-Control-Allow-Origin` and `Access-Control-Allow-Credentials: true`) are only emitted for same-origin requests or origins explicitly listed in `ALLOWED_ORIGINS`.
- **Additional Trusted Origins (`ALLOWED_ORIGINS`):** Configure a comma-separated list of origins via Wrangler secret if your frontend is hosted on a separate domain:
  ```bash
  wrangler secret put ALLOWED_ORIGINS
  # Example: https://kv.yourdomain.com,https://admin.yourdomain.com
  ```
- **Local Mock Development:** When running on `localhost` / `127.0.0.1` without production credentials or Access configuration, `http://localhost:*` and `http://127.0.0.1:*` origins (such as Vite on `http://localhost:5173`) are automatically allowed.
- **State-Changing Request Protection:** Cross-origin `POST`, `PUT`, `PATCH`, and `DELETE` requests to `/api/*` from untrusted origins are rejected with `403 Forbidden`.

## Next Steps

- **[[Installation]]** - Set up for development
- **[[Production Deployment]]** - Deploy to production
- **[[Authentication]]** - Configure Cloudflare Access
- **[[Docker Deployment]]** - Docker environment variables

