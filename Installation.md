# Installation

This guide provides step-by-step setup instructions for launching KV Manager for local development.

## Prerequisites

- **Node.js** 24+
- **npm** or **yarn**
- **Wrangler CLI** (`npm install -g wrangler`)

Check your Node.js version:

```bash
node --version
```

## Step-by-Step Setup

### 1. Clone the Repository

```bash
git clone https://github.com/neverinfamous/kv-manager.git
cd kv-manager
```

### 2. Install Dependencies

```bash
npm install
```

This will install all frontend and worker dependencies.

### 3. Create Environment File

Copy the example environment file:

```bash
cp .env.example .env
```

The `.env` file should contain:

```env
VITE_WORKER_API=http://localhost:8787
```

### 4. Initialize Local D1 Database

Create and initialize the metadata database:

```bash
npx wrangler d1 execute kv-manager-metadata-dev --local --file=worker/schema.sql
```

This creates the D1 database with the following tables:
- `key_metadata` - Stores tags and custom metadata
- `audit_log` - Operation tracking
- `bulk_jobs` - Job progress tracking
- `job_audit_events` - Job lifecycle events
- `namespaces` - Namespace statistics
- `webhooks` - Webhook configurations
- `namespace_colors` - UI color preferences for namespaces
- `key_colors` - UI color preferences for keys
- **monitoring_thresholds** - Alert thresholds
- **monitoring_state** - Current alert states

These tables store data for the application's monitoring and alert features.

### 5. (Optional) Create R2 Bucket

If you want to test R2 backup features:

```bash
npx wrangler r2 bucket create kv-manager-backups-dev
```

**Note:** R2 features work with mock data if no bucket is configured.

### 6. Start Development Servers

You need to run two development servers simultaneously.

**Terminal 1 - Frontend (Vite):**

```bash
npm run dev
```

This starts the React frontend on http://localhost:5173

**Terminal 2 - Worker (Wrangler):**

```bash
npx wrangler dev --config wrangler.dev.toml --local
```

This starts the Cloudflare Worker on http://localhost:8787

### 7. Access the Application

Open your browser to: **http://localhost:5173**

## Local Development Notes

### Authentication
- Authentication is **bypassed** strictly in local mock development (`localhost` / `127.0.0.1` when no `ACCOUNT_ID`/`API_KEY` or `TEAM_DOMAIN`/`POLICY_AUD` secrets are configured)
- No Cloudflare credentials required for UI testing
- Console will show: `[INFO] [auth] [AUTH_CHECK_AUTH] Local development detected, skipping JWT validation`

### Mock Data
- When no `ACCOUNT_ID` and `API_KEY` are set, mock namespaces and keys are returned
- Perfect for testing UI without a Cloudflare account
- Mock data includes sample namespaces with keys, metadata, and tags

### CORS Configuration
- Configured to allow `http://localhost:5173` (frontend)
- See `worker/utils/cors.ts` for CORS settings

### Hot Reload
- Frontend has hot module replacement (HMR)
- Worker requires manual restart for some changes
- D1 schema changes require re-running the initialization command

### Scheduled Tasks
In local development, you can manually trigger the scheduled cron endpoint by making a request to `http://localhost:8787/__scheduled`.

## Verifying Installation

### Check Frontend
Visit http://localhost:5173 - you should see the KV Manager UI with mock namespaces.

### Check Worker API
Visit http://localhost:8787/api/namespaces - you should see a JSON response with mock namespaces.

### Check D1 Database
List tables:

```bash
npx wrangler d1 execute kv-manager-metadata-dev --local --command="SELECT name FROM sqlite_master WHERE type='table'"
```

You should see: `key_metadata`, `audit_log`, `bulk_jobs`, `job_audit_events`, `namespaces`, `webhooks`, `namespace_colors`, `key_colors`, `monitoring_thresholds`, `monitoring_state`

## Troubleshooting

### Worker Won't Start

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

### Frontend Not Connecting

**Problem:** Frontend shows connection errors

**Solution:** Verify environment variable:

```bash
cat .env
# Should show: VITE_WORKER_API=http://localhost:8787
```

Restart frontend dev server after changing `.env`:

```bash
# Ctrl+C to stop, then:
npm run dev
```

### D1 Database Errors

**Error:** `no such table: key_metadata`

**Solution:** Reinitialize the database:

```bash
npx wrangler d1 execute kv-manager-metadata-dev --local --file=worker/schema.sql
```

**Error:** `database binding not found`

**Solution:** Check `wrangler.dev.toml` has correct binding:

```toml
[[d1_databases]]
binding = "DB"
database_name = "kv-manager-metadata-dev"
database_id = "local-dev-database"
```

### Port Already in Use

**Error:** `Port 5173 already in use`

**Solution:** Kill the process or use a different port:

```bash
# Kill process on port 5173 (Linux/Mac)
lsof -ti:5173 | xargs kill -9

# Kill process on port 5173 (Windows)
netstat -ano | findstr :5173
taskkill /PID <PID> /F

# Or use a different port
npm run dev -- --port 3000
```

## Next Steps

- **[[User Guide]]** - Learn how to use KV Manager
- **[[Production Deployment]]** - Deploy to Cloudflare Workers
- **[[Docker Deployment]]** - Run with Docker
- **[[Configuration]]** - Configure settings and authentication

