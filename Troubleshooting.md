# Troubleshooting

Quickly resolve issues and minimize downtime with our comprehensive troubleshooting guide. Keep your KV Manager deployment running smoothly with these proven solutions.

## Table of Contents

- [Installation Issues](#installation-issues)
- [Authentication Problems](#authentication-problems)
- [Worker Issues](#worker-issues)
- [Database Errors](#database-errors)
- [Frontend Connection Issues](#frontend-connection-issues)
- [Import/Export Problems](#importexport-problems)
- [Search Not Working](#search-not-working)
- [Progress Tracking Issues](#progress-tracking-issues)
- [Docker Issues](#docker-issues)
- [Performance Issues](#performance-issues)

## Installation Issues

### Worker Not Starting

**Symptom:** `wrangler dev` fails to start

**Error:** `wrangler: command not found`

**Solution:** Install Wrangler globally:

```bash
npm install -g wrangler
```

**Error:** `Node version too old`

**Solution:** Update to Node.js 24+:

```bash
node --version  # Check current version
# Install latest LTS from https://nodejs.org
```

**Error:** `Cannot find module`

**Solution:** Clear cache and reinstall:

```bash
rm -rf node_modules package-lock.json
npm install
```

### Wrangler Cache Issues

**Symptom:** Unexpected behavior, old code running

**Solution:** Clear Wrangler cache:

**Linux/Mac:**
```bash
rm -rf ~/.wrangler
```

**Windows:**
```powershell
Remove-Item -Recurse -Force $env:USERPROFILE\.wrangler
```

## Authentication Problems

### Redirect Loops

**Symptom:** Continuous redirects between app and Cloudflare Access

**Causes:**
- Incorrect `TEAM_DOMAIN`
- Wrong `POLICY_AUD`
- User not allowed in Access policy

**Solution 1:** Verify Team Domain

```bash
# Should be: https://yourteam.cloudflareaccess.com
echo $TEAM_DOMAIN
```

Must include `https://` protocol.

**Solution 2:** Verify AUD Tag

1. Go to [Cloudflare Zero Trust](https://one.dash.cloudflare.com/)
2. Navigate to Access → Applications
3. Click on your KV Manager application
4. Copy the **Application Audience (AUD) Tag**
5. Ensure it matches `POLICY_AUD` secret

**Solution 3:** Check Access Policy

Ensure your user is allowed:
1. Open Access Application
2. Check policies
3. Verify your email/identity provider is included

### 401 Unauthorized

**Symptom:** API returns 401 errors

**Causes:**
- Missing JWT token
- Expired token
- Invalid API credentials

**Solution:** Check API credentials:

```bash
curl -X GET "https://api.cloudflare.com/client/v4/accounts/${ACCOUNT_ID}/storage/kv/namespaces" \
  -H "Authorization: Bearer ${API_KEY}" \
  -H "Content-Type: application/json"
```

Should return list of namespaces. If not, API token is invalid.

### 403 Forbidden

**Symptom:** API returns 403 errors

**Cause:** User authenticated but not authorized

**Solution:** Check Access Policy allows your user.

## Worker Issues

### Worker Crashes on Start

**Symptom:** Worker starts then immediately crashes

**Check logs:**

```bash
wrangler tail
```

**Common causes:**
- Syntax errors in worker code
- Missing environment variables
- D1 binding not configured

**Solution:** Check `wrangler.toml` has correct bindings:

```toml
[[d1_databases]]
binding = "DB"
database_name = "kv-manager-metadata-dev"
database_id = "local-dev-database"

[[r2_buckets]]
binding = "R2_BUCKET"
bucket_name = "kv-manager-backups-dev"
```

### Worker Returns 500 Errors

**Symptom:** API endpoints return 500 Internal Server Error

**Solution:** Check worker logs:

```bash
wrangler tail
```

Look for error stack traces.

**Common issues:**
- D1 query errors
- Invalid API responses from Cloudflare
- Missing secrets in production

## Database Errors

### D1 Database Not Found

**Error:** `no such table: key_metadata`

**Solution:** Initialize the database:

**Development:**
We advise running the provided migration scripts to initialize or upgrade the database properly, rather than relying solely on `schema.sql`:
```bash
npx wrangler d1 migrations apply kv-manager-metadata-dev --local
```

**Production:**
```bash
npx wrangler d1 migrations apply kv-manager-metadata --remote
```

### D1 Binding Error

**Error:** `database binding not found`

**Solution:** Check `wrangler.toml` (or `wrangler.dev.toml` for development):

```toml
[[d1_databases]]
binding = "DB"  # Must be "DB"
database_name = "kv-manager-metadata-dev"
database_id = "local-dev-database"
```

### Migration Errors

See **[[Migration Guide]]** for detailed migration troubleshooting.

**Error:** `duplicate column name`

This is harmless - column already exists. Migration is complete.

**Verify:**
```bash
wrangler d1 execute kv-manager-metadata --remote --command="PRAGMA table_info(bulk_jobs)"
```

## Frontend Connection Issues

### Frontend Can't Connect to Worker

**Symptom:** "Failed to fetch" errors in browser console

**Check 1:** Verify environment variable

```bash
cat .env
# Should show: VITE_WORKER_API=http://localhost:8787
```

**Check 2:** Ensure worker is running

Visit http://localhost:8787/api/namespaces - should return JSON.

**Check 3:** CORS configuration

Verify `worker/utils/cors.ts` allows `http://localhost:5173`.

**Solution:** Restart both dev servers:

```bash
# Terminal 1
npm run dev

# Terminal 2
npx wrangler dev --config wrangler.dev.toml --local
```

### Port Already in Use

**Error:** `Port 5173 already in use`

**Solution (Linux/Mac):**
```bash
lsof -ti:5173 | xargs kill -9
```

**Solution (Windows):**
```powershell
netstat -ano | findstr :5173
taskkill /PID <PID> /F
```

**Alternative:** Use different port:
```bash
npm run dev -- --port 3000
```

Update `.env`:
```env
VITE_WORKER_API=http://localhost:8787
```

## Import/Export Problems

### Import Fails

**Symptom:** Import job fails immediately

**Causes:**
- Invalid JSON/NDJSON format
- File too large
- Invalid metadata

**Solution 1:** Validate JSON

Use a JSON validator like https://jsonlint.com/

**Solution 2:** Check file format

**Valid JSON:**
```json
[
  {"name": "key1", "value": "value1"},
  {"name": "key2", "value": "value2"}
]
```

**Valid NDJSON:**
```json
{"name": "key1", "value": "value1"}
{"name": "key2", "value": "value2"}
```

**Solution 3:** Check error in Job History

1. Go to Job History
2. Find failed job
3. View error details

### Export Incomplete

**Symptom:** Export finishes but missing keys

**Causes:**
- Keys created during export
- Pagination issues

**Solution:** Re-run export. KV list is eventually consistent.

### Large File Import Slow

**Symptom:** Import takes very long

**Explanation:** Normal for large files. Bulk operations process 10,000 keys per batch.

**Solution:** Monitor progress in Job History. Be patient.

## Search Not Working

### No Search Results

**Symptom:** Search returns no results even though keys exist

**Causes:**
- Keys not indexed in D1
- Keys created outside UI
- No metadata exists

**Solution 1:** Sync keys to search index

```bash
curl -X POST https://your-domain.com/api/admin/sync-keys/{namespaceId}
```

**Solution 2:** Verify keys have metadata

Check that keys have metadata in D1:

```bash
wrangler d1 execute kv-manager-metadata --remote --command="SELECT COUNT(*) FROM key_metadata"
```

Should return count > 0.

**Solution 3:** Create keys through UI

Keys created through UI are automatically indexed.

### Tag Search Not Working

**Symptom:** Filtering by tags returns no results

**Cause:** Keys don't have tags

**Solution:** Add tags to keys via UI or metadata API.

## Progress Tracking Issues

### Progress Not Updating

**Symptom:** Bulk operation starts but progress stays at 0%

**Causes:**
- Browser polling stopped
- Job failed silently
- Network issues

**Solution 1:** Refresh page and check Job History

**Solution 2:** Check browser console for errors

**Solution 3:** Verify job status via API:

```bash
curl https://your-domain.com/api/jobs/{jobId}
```

### Job Stuck in "Running"

**Symptom:** Job never completes

**Causes:**
- Durable Object error
- Very large operation
- Database lock

**Solution:** Check Job History for details. If stuck >10 minutes, operation may have failed silently - check worker logs.

## Scheduled Threshold Monitoring Issues

### Threshold Webhooks Not Firing

**Symptom:** Metric clearly exceeds threshold but no webhook is received.

**Causes:**
- Misconfigured trigger condition (e.g., wrong metric name)
- Webhook URL is unreachable or returning 4xx/5xx errors
- The hourly cron trigger for the monitoring job is failing or paused
- API token is missing Account Analytics Read permissions required to fetch metrics

**Solution:** Check worker logs for scheduled event errors and verify your webhook endpoint is accessible from Cloudflare's network.

## Docker Issues

### Container Won't Start

**Check logs:**

```bash
docker logs kv-manager
```

**Common errors:**

**Error:** `Missing required environment variable: ACCOUNT_ID`

**Solution:** Ensure all required env vars are set:

```bash
docker inspect kv-manager | grep -A 10 Env
```

**Error:** `Port already in use`

**Solution:** Stop conflicting container or use different port:

```bash
docker run -p 3000:8787 ...
```

### Authentication Fails in Docker

**Symptom:** Redirect loops or 401 errors

**Solution:** Verify environment variables:

```bash
docker exec kv-manager env | grep -E "TEAM_DOMAIN|POLICY_AUD"
```

Ensure `TEAM_DOMAIN` includes `https://`.

### Container Restarts Constantly

**Check health status:**

```bash
docker ps
```

Look at STATUS column.

**Check health endpoint:**

```bash
curl http://localhost:8787/health
```

Should return `{"status": "ok", ...}`.

## Performance Issues

### Slow Loading

**Symptom:** UI takes long to load

**Causes:**
- Many namespaces
- Large namespaces
- Network latency

**Solution:** Performance is dependent on Cloudflare API response times. Normal for accounts with many namespaces.

### Bulk Operations Slow

**Symptom:** Bulk operations take very long

**Explanation:** Normal. Operations process 10,000 keys per batch with rate limiting.

**Estimate:** ~100-200 keys/second depending on operation type.

### High Memory Usage (Docker)

**Check stats:**

```bash
docker stats kv-manager
```

**Solution:** Set memory limit:

```bash
docker run --memory="512m" --memory-swap="512m" ...
```

## Mock Data Issues

### Mock Data Not Appearing

**Symptom:** No namespaces shown in local development

**Cause:** `ACCOUNT_ID` and `API_KEY` are set (even if invalid)

**Solution:** Remove from environment:

```bash
unset ACCOUNT_ID
unset API_KEY
```

Restart worker. You should see mock namespaces.

**Verify:** Console shows `[Auth] Localhost detected, skipping JWT validation`.

## Getting Help

If you can't resolve your issue:

1. **Check GitHub Issues:** https://github.com/neverinfamous/kv-manager/issues
2. **Open New Issue:** Include:
   - Error messages
   - Steps to reproduce
   - Environment (Node version, OS, Docker version)
   - Logs (worker logs, browser console)
3. **Discussions:** https://github.com/neverinfamous/kv-manager/discussions
4. **Email:** admin@adamic.tech

## Next Steps

- **[[User Guide]]** - Learn how to use KV Manager
- **[[Installation]]** - Set up from scratch
- **[[Production Deployment]]** - Deploy to production
- **[[Migration Guide]]** - Upgrade database schema

