# Authentication

Protect your data with seamless, enterprise-grade Zero Trust security. KV Manager's Cloudflare Access integration delivers robust protection without sacrificing user experience.

## Overview

KV Manager uses **Cloudflare Access** for enterprise-grade authentication:
- **Zero Trust security** - No VPN required
- **Multiple identity providers** - GitHub, Google, Azure AD, Okta, etc.
- **JWT-based** - Secure token validation
- **SSO support** - Single sign-on
- **Fine-grained policies** - Control who can access
- **Audit trail** - Track all logins

## How It Works

### Authentication Flow

```
1. User visits KV Manager URL
   ↓
2. Cloudflare Access intercepts request
   ↓
3. User not authenticated?
   ↓
4. Redirect to login page
   ↓
5. User chooses identity provider
   (GitHub, Google, etc.)
   ↓
6. User authenticates with provider
   ↓
7. Cloudflare Access validates identity
   ↓
8. User matches access policy?
   ↓
9. JWT token issued
   ↓
10. User redirected to KV Manager
    ↓
11. KV Manager validates JWT
    ↓
12. Access granted
```

### JWT Token

**Header:**
```
cf-access-jwt-assertion: eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Payload:**
```json
{
  "email": "user@example.com",
  "aud": ["abc123def456..."],
  "iss": "https://yourteam.cloudflareaccess.com",
  "iat": 1732233600,
  "exp": 1732320000
}
```

**Validation:**
- Signature verified with Cloudflare's public key
- Audience (AUD) matches configured POLICY_AUD
- Issuer matches TEAM_DOMAIN
- Token not expired

## Setting Up Cloudflare Access

### Prerequisites

- Cloudflare account
- Domain (or workers.dev subdomain)
- Cloudflare Zero Trust plan (free tier available)

### Step 1: Enable Zero Trust

1. Go to [Cloudflare Zero Trust](https://one.dash.cloudflare.com/)
2. Create new team (if first time)
3. Choose team name (becomes part of team domain)
4. Complete setup wizard

**Your team domain:**
```
https://yourteam.cloudflareaccess.com
```

Save this - you'll need it for `TEAM_DOMAIN` secret.

### Step 2: Configure Identity Provider

**Supported providers:**
- GitHub
- Google
- Microsoft Azure AD
- Okta
- OneLogin
- LinkedIn
- Facebook
- Custom OIDC
- Custom SAML

**Example: GitHub SSO**

1. Go to **Settings → Authentication**
2. Click **Add new** under Login methods
3. Select **GitHub**
4. Create GitHub OAuth app:
   - Go to https://github.com/settings/developers
   - Click **New OAuth App**
   - Application name: `KV Manager (Cloudflare Access)`
   - Homepage URL: Your KV Manager URL
   - Authorization callback URL: `https://yourteam.cloudflareaccess.com/cdn-cgi/access/callback`
5. Copy Client ID and Client Secret to Cloudflare
6. Click **Save**
7. Test the integration

**Example: Google SSO**

1. Go to **Settings → Authentication**
2. Click **Add new**
3. Select **Google**
4. Create Google OAuth credentials:
   - Go to https://console.cloud.google.com/apis/credentials
   - Create OAuth 2.0 Client ID
   - Authorized redirect URI: `https://yourteam.cloudflareaccess.com/cdn-cgi/access/callback`
5. Copy Client ID and Client Secret to Cloudflare
6. Click **Save**

### Step 3: Create Access Application

1. Go to **Access → Applications**
2. Click **Add an application**
3. Select **Self-hosted**
4. Configure application:

**Application Configuration:**
```
Application name: KV Manager
Session Duration: 24 hours
Application domain: 
  - kv.yourdomain.com
  OR
  - kv-manager.yourteam.workers.dev
```

**Identity Requirements:**
- Require at least one identity provider

**Additional Settings:**
- Enable **HTTP-Only Cookie**
- Enable **Same Site Attribute** (Lax)
- CORS settings: Allow your domain

5. Click **Next**

### Step 4: Configure Access Policies

Create policies to control who can access.

**Example Policy 1: Allow Team Members**
```
Policy name: Team Members
Action: Allow
Rule type: Include
Selector: Emails ending in
Value: @yourcompany.com
```

**Example Policy 2: Allow GitHub Org**
```
Policy name: GitHub Organization
Action: Allow
Rule type: Include
Selector: GitHub organization membership
Value: your-github-org
```

**Example Policy 3: Allow Specific Users**
```
Policy name: Admins
Action: Allow
Rule type: Include
Selector: Emails
Value: admin@example.com, user@example.com
```

**Combination:**
You can combine multiple rules with AND/OR logic.

6. Click **Next** → **Add application**

### Step 5: Get Application AUD Tag

After creating the application:

1. Click on your application in the list
2. Navigate to **Overview** tab
3. Copy the **Application Audience (AUD) Tag**

**Example AUD:**
```
abc123def456ghi789jkl012mno345pqr678stu901vwx234yz5
```

Save this - you'll need it for `POLICY_AUD` secret.

## Configuring KV Manager

### Required Secrets

Set these secrets in your Worker:

```bash
# Your Cloudflare Account ID
wrangler secret put ACCOUNT_ID
# Enter: a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6

# Your Cloudflare API Token
wrangler secret put API_KEY
# Enter: your_api_token_here

# Your Cloudflare Access team domain
wrangler secret put TEAM_DOMAIN
# Enter: https://yourteam.cloudflareaccess.com

# Your Access Application AUD tag
wrangler secret put POLICY_AUD
# Enter: abc123def456ghi789jkl012mno345pqr678stu901vwx234yz5
```

### Updating wrangler.toml

```toml
name = "kv-manager"
main = "worker/index.ts"
compatibility_date = "<YYYY-MM-DD>"

# Your secrets are set via 'wrangler secret put'
# Don't put them in wrangler.toml!

# Optional: Custom domain
routes = [
  { pattern = "kv.yourdomain.com/*", zone_name = "yourdomain.com" }
]
```

## JWT Validation in Worker

### Validation Process

```typescript
async function validateAuth(request: Request, env: Env) {
  // 1. Skip for localhost
  const url = new URL(request.url);
  if (url.hostname === 'localhost' || url.hostname === '127.0.0.1') {
    return { email: 'dev@localhost', isLocal: true };
  }
  
  // 2. Extract JWT from header
  const jwt = request.headers.get('cf-access-jwt-assertion');
  if (!jwt) {
    throw new Error('No JWT token provided');
  }
  
  // 3. Fetch Cloudflare's public keys
  const certsUrl = `${env.TEAM_DOMAIN}/cdn-cgi/access/certs`;
  const certsResponse = await fetch(certsUrl);
  const certs = await certsResponse.json();
  
  // 4. Verify JWT signature
  const isValid = await verifyJWT(jwt, certs, env.POLICY_AUD);
  if (!isValid) {
    throw new Error('Invalid JWT token');
  }
  
  // 5. Decode and extract email
  const payload = decodeJWT(jwt);
  
  // 6. Verify AUD claim
  if (!payload.aud.includes(env.POLICY_AUD)) {
    throw new Error('Invalid audience');
  }
  
  // 7. Verify not expired
  if (payload.exp < Date.now() / 1000) {
    throw new Error('Token expired');
  }
  
  return {
    email: payload.email,
    aud: payload.aud,
    iat: payload.iat,
    exp: payload.exp
  };
}
```

### User Context

After validation, user email is available in all API routes:

```typescript
// Example: Create key with user attribution
async function createKey(request: Request, env: Env, user: User) {
  // user.email available for audit logging
  await logAudit({
    operation: 'create',
    user_email: user.email,
    timestamp: new Date().toISOString()
  });
}
```

## Local Development

### Bypassing Authentication

For localhost, authentication is automatically bypassed:

```typescript
if (url.hostname === 'localhost') {
  return { email: 'dev@localhost' };
}
```

**No setup required:**
- Works out of the box
- No credentials needed
- Mock data returned (if no API_KEY)

### Internal Cron Triggers

Internal scheduled tasks (Cron Triggers) bypass standard Cloudflare Access JWT validation since they run securely within the Edge context and do not originate from external client requests. The `user` context for these operations is typically attributed to a system identifier.

### Testing with Real Auth

To test authentication locally:

1. Deploy to staging environment
2. Configure Access for staging domain
3. Test full authentication flow

## User Management

### User Attribution

All operations track user email:

**Audit logs:**
```sql
SELECT * FROM audit_log WHERE user_email = 'user@example.com';
```

**Job history:**
```sql
SELECT * FROM bulk_jobs WHERE user_email = 'user@example.com';
```

**Benefits:**
- Accountability
- Compliance
- Security investigation
- Usage tracking

### Multi-User Support

KV Manager supports multiple users:
- Each user sees only their own jobs
- Audit logs track all users
- No user roles (everyone is admin)

**Future:**
- Role-based access control (RBAC)
- Read-only users
- Per-namespace permissions

## Session Management

### Session Duration

Configured in Access Application settings:

**Options:**
- 15 minutes
- 1 hour
- 8 hours
- 12 hours
- 24 hours (recommended)
- 1 week
- 1 month

**Recommendation:** 24 hours for convenience

### Session Expiry

When session expires:
1. JWT token becomes invalid
2. Next API request fails with 401
3. User redirected to login page
4. User re-authenticates
5. New JWT issued
6. Access restored

### Automatic Refresh

Cloudflare Access automatically refreshes tokens:
- Before expiration
- Transparent to user
- No re-login required (if session valid)

## Security Best Practices

### Access Policies

**Use specific rules:**
- ✅ Restrict to company email domain
- ✅ Use GitHub org membership
- ✅ Require MFA (if provider supports)
- ❌ Don't allow all users

**Example secure policy:**
```
Require:
  - Email ends with @yourcompany.com
  AND
  - GitHub org: your-org
  AND
  - MFA enabled
```

### API Token Security

**API token permissions:**
- Minimum required permissions
- Separate tokens for dev/prod
- Rotate regularly
- Store in Wrangler secrets (never in code)

### Audit Logging

**Monitor:**
- Failed login attempts
- Unusual access patterns
- Operations by user
- Error rates

**Review:**
- Weekly audit log review
- Monthly access policy review
- Quarterly user access review

### Network Security

**Additional layers:**
- IP restrictions (Access policies)
- Device posture checks
- Location-based access
- Time-based access

## Troubleshooting

### Redirect Loops

**Symptoms:**
- Continuous redirects
- Never reaches KV Manager

**Causes:**
- Wrong TEAM_DOMAIN
- Wrong POLICY_AUD
- User not in Access policy

**Solutions:**
1. Verify TEAM_DOMAIN includes `https://`
2. Verify POLICY_AUD matches application
3. Check user is allowed in policies
4. Check Cloudflare Access logs

### 401 Unauthorized

**Symptoms:**
- API returns 401 errors
- "Unauthorized" message

**Causes:**
- JWT validation failed
- Token expired
- Wrong AUD claim

**Solutions:**
1. Check token in browser DevTools
2. Verify secrets are set correctly
3. Re-authenticate (clear cookies)
4. Check worker logs for details

### Can't Access Application

**Symptoms:**
- "Access Denied" page
- Not redirected to identity provider

**Causes:**
- User not in Access policy
- Identity provider misconfigured
- Application not properly configured

**Solutions:**
1. Check Access policy rules
2. Test identity provider separately
3. Review Access application logs
4. Contact IT/admin

### Token Validation Fails

**Symptoms:**
- "Invalid JWT" errors in worker logs

**Causes:**
- Incorrect TEAM_DOMAIN
- Incorrect POLICY_AUD
- Certificate fetch failed

**Solutions:**
1. Verify secrets match Access application
2. Check worker can fetch certificates
3. Test certificate URL manually
4. Review worker error logs

## API Reference

### Auth Validation

**Automatic:**
- All API requests validated automatically
- No manual JWT handling needed
- User context passed to all routes

**Manual check:**
```typescript
// In any route handler
if (!user || !user.email) {
  return new Response('Unauthorized', { status: 401 });
}
```

### User Context

Available in all API routes:

```typescript
interface User {
  email: string;      // From JWT
  aud: string[];      // Audience claims
  iat: number;        // Issued at
  exp: number;        // Expires at
  isLocal?: boolean;  // True for localhost
}
```

## Next Steps

- **[[Security Best Practices]]** - Additional security measures
- **[[Production Deployment]]** - Deployment with authentication
- **[[Audit Logging]]** - Tracking user operations
- **[[Troubleshooting]]** - Authentication issues

