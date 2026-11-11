# Production Deployment

Unlock the full potential of KV Manager by deploying it to Cloudflare Workers. This guide walks you through the steps to achieve a highly available, globally distributed production environment with unparalleled performance.

## Prerequisites

- Cloudflare account
- Domain (optional, can use workers.dev subdomain)
- Cloudflare Access configured
- Wrangler CLI installed (`npm install -g wrangler`)

## Deployment Steps

### 1. Create Production Configuration

Copy the example Wrangler configuration:

```bash
cp wrangler.toml.example wrangler.toml
```

Edit `wrangler.toml` with your settings:

```toml
name = "kv-manager"
main = "worker/index.ts"
compatibility_date = "2025-01-01"
compatibility_flags = ["nodejs_compat"]
workers_dev = false  # Keep false when using a custom domain, or cover *.workers.dev with Cloudflare Access
preview_urls = false # Keep false unless preview URLs are also covered by Cloudflare Access

[build]
command = "npm run build"

[assets]
directory = "./dist"
binding = "ASSETS"

[[d1_databases]]
binding = "METADATA"
database_name = "kv-manager-metadata"
database_id = "YOUR_DATABASE_ID"  # Replace after creating D1 database

[[r2_buckets]]
binding = "BACKUP_BUCKET"
bucket_name = "kv-manager-backups"  # Optional: for R2 backup features

[[durable_objects.bindings]]
name = "BULK_OPERATION_DO"
class_name = "BulkOperationDO"
script_name = "kv-manager"

[[durable_objects.bindings]]
name = "IMPORT_EXPORT_DO"
class_name = "ImportExportDO"
script_name = "kv-manager"

[triggers]
crons = ["0 * * * *"] # Essential for Scheduled Threshold Monitoring via Cloudflare Analytics API

[[migrations]]
tag = "v1"
new_classes = ["BulkOperationDO", "ImportExportDO"]
```

### 2. Login to Wrangler

Authenticate with Cloudflare:

```bash
wrangler login
```

This opens a browser window for authentication.

### 3. Create D1 Database

Create the production metadata database:

```bash
wrangler d1 create kv-manager-metadata
```

**Output:**
```
✅ Successfully created DB 'kv-manager-metadata'!

[[d1_databases]]
binding = "DB"
database_name = "kv-manager-metadata"
database_id = "a1b2c3d4-e5f6-g7h8-i9j0-k1l2m3n4o5p6"
```

Copy the `database_id` to your `wrangler.toml` file.

### 4. Initialize Database Schema

For **new installations**, run:

```bash
wrangler d1 execute kv-manager-metadata --remote --file=worker/schema.sql
```

For **existing installations** (upgrading from older versions), run:

```bash
wrangler d1 execute kv-manager-metadata --remote --file=worker/migrations/apply_all_migrations.sql
```

See **[[Migration Guide]]** for detailed upgrade instructions.

### 5. (Optional) Create R2 Bucket

If you want R2 backup features:

```bash
wrangler r2 bucket create kv-manager-backups
```

Update `bucket_name` in `wrangler.toml` to match.

**Note:** R2 backup features are optional. The app works without R2 configured.

### 6. Set Secrets

Set your Cloudflare credentials as Worker secrets:

#### Account ID
```bash
wrangler secret put ACCOUNT_ID
# Enter your Cloudflare Account ID when prompted
```

#### API Token
```bash
wrangler secret put API_KEY
# Enter your API token when prompted
```

#### Team Domain
```bash
wrangler secret put TEAM_DOMAIN
# Enter: https://yourteam.cloudflareaccess.com
```

#### Policy AUD Tag
```bash
wrangler secret put POLICY_AUD
# Enter your Cloudflare Access Application AUD tag
```

#### Allowed Origins (Optional)
```bash
# Same-origin requests are allowed by default. Set only if serving a separate frontend origin:
wrangler secret put ALLOWED_ORIGINS
# Enter comma-separated origins, e.g.: https://kv.yourdomain.com,https://admin.yourdomain.com
```

### 7. Build the Application

Build the frontend and worker:

```bash
npm run build
```

This creates:
- Optimized React bundle in `dist/`
- Compiled Worker in `worker/`

### 8. Deploy to Cloudflare

Deploy the worker:

```bash
wrangler deploy
```

**Output:**
```
✨ Built successfully!
✨ Successfully published your script to
   https://kv-manager.YOUR_SUBDOMAIN.workers.dev
```

## Getting Cloudflare Credentials

### Account ID

1. Log in to [Cloudflare Dashboard](https://dash.cloudflare.com)
2. Navigate to any page
3. Copy the Account ID from the URL: `dash.cloudflare.com/{ACCOUNT_ID}/...`

### API Token

1. Go to [Cloudflare API Tokens](https://dash.cloudflare.com/profile/api-tokens)
2. Click **Create Token** → **Create Custom Token**
3. Set permissions:
   - **Account** → **Workers KV Storage** → **Edit**
   - **Account** → **D1** → **Edit**
   - **Account** → **Workers Scripts** → **Edit** (optional, for deployment)
   - **Account** → **R2** → **Edit** (optional, for R2 backups)
4. Set Account Resources to your account
5. Click **Continue to summary** → **Create Token**
6. Copy the token (shown only once)

## Setting Up Cloudflare Access

### 1. Navigate to Zero Trust Dashboard

Go to [Cloudflare Zero Trust](https://one.dash.cloudflare.com/)

### 2. Configure Identity Provider

**Settings → Authentication → Add new**

Popular options:
- **GitHub** - Authenticate with GitHub accounts
- **Google** - Authenticate with Google accounts
- **Azure AD** - Authenticate with Microsoft accounts
- **Okta** - Enterprise SSO

Example for GitHub:
1. Create GitHub OAuth app at https://github.com/settings/developers
2. Set callback URL: `https://yourteam.cloudflareaccess.com/cdn-cgi/access/callback`
3. Copy Client ID and Client Secret to Cloudflare

### 3. Create Access Application

**Access → Applications → Add an application → Self-hosted**

**Application Configuration:**
- **Application name:** KV Manager
- **Session Duration:** 24 hours (or as needed)
- **Application domain:** Your Worker URL (e.g., `kv-manager.yourteam.workers.dev`)

**Access Policy:**
- **Policy name:** Allow Team Members
- **Action:** Allow
- **Configure rules:**
  - Include: Emails ending in `@yourcompany.com`
  - OR: GitHub organization membership: `your-org`

### 4. Get Application AUD Tag

After creating the application:
1. Click on your application
2. Navigate to **Overview** tab
3. Copy the **Application Audience (AUD) Tag**
4. Use this value for the `POLICY_AUD` secret

### 5. Note Your Team Domain

Your team domain is: `https://yourteam.cloudflareaccess.com`

Find it in **Settings → Custom Pages** if unsure.

## Post-Deployment

### Verify Deployment

Visit your Worker URL (shown after `wrangler deploy`). You should be redirected to Cloudflare Access login.

### Test API Endpoints

After authenticating, test the API:

```bash
curl https://kv-manager.yourteam.workers.dev/api/namespaces \
  -H "cf-access-jwt-assertion: YOUR_JWT_TOKEN"
```

### Monitor Logs

View real-time logs:

```bash
wrangler tail
```

### Check D1 Database

Verify tables were created:

```bash
wrangler d1 execute kv-manager-metadata --remote --command="SELECT name FROM sqlite_master WHERE type='table'"
```

## Custom Domain Setup

### 1. Add Route to Worker

In `wrangler.toml`, add:

```toml
routes = [
  { pattern = "kv.yourdomain.com/*", zone_name = "yourdomain.com" }
]
```

### 2. Update Cloudflare Access

Update the Access Application to use your custom domain instead of workers.dev subdomain.

### 3. Redeploy

```bash
wrangler deploy
```

## Production Notes

### Security
- All API requests require valid Cloudflare Access JWT
- Secrets are encrypted and not exposed in logs
- CORS is restricted to your domain
- Audit logging tracks all operations

### Performance
- Workers are globally distributed on Cloudflare's edge network
- D1 is replicated across regions for low latency
- R2 storage is globally accessible
- Durable Objects handle stateful bulk operations

### Scaling
- Workers scale automatically with traffic
- D1 has limits (see [D1 documentation](https://developers.cloudflare.com/d1/platform/limits/))
- R2 has no storage limits
- Bulk operations process 10,000 keys per batch

### Monitoring
- Use `wrangler tail` for real-time logs
- Cloudflare dashboard shows analytics
- Audit log tracks all operations
- Job history shows bulk operation details

## Troubleshooting

### Deployment Fails

**Error:** `Authentication error`

**Solution:** Re-login to Wrangler:

```bash
wrangler logout
wrangler login
```

**Error:** `Database not found`

**Solution:** Verify database_id in `wrangler.toml` matches created database:

```bash
wrangler d1 list
```

### Can't Access After Deployment

**Problem:** Redirect loops or 401 errors

**Solution:** Verify Access configuration:
- Correct TEAM_DOMAIN (must include `https://`)
- Correct POLICY_AUD (from Access Application settings)
- User is allowed in Access Policy

### API Returns Empty Data

**Problem:** No namespaces shown

**Solution:** Verify API token permissions:

```bash
curl -X GET "https://api.cloudflare.com/client/v4/accounts/${ACCOUNT_ID}/storage/kv/namespaces" \
  -H "Authorization: Bearer ${API_KEY}" \
  -H "Content-Type: application/json"
```

Should return list of namespaces.

## Next Steps

- **[[User Guide]]** - Learn how to use KV Manager
- **[[Configuration]]** - Advanced configuration options
- **[[Security Best Practices]]** - Harden your deployment
- **[[Troubleshooting]]** - Common issues and solutions

