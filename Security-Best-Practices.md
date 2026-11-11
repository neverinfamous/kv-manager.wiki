# Security Best Practices

Safeguard your mission-critical data with our industry-leading security practices. Build with confidence knowing your KV Manager deployment is fortified against modern threats.

## Overview

Security is critical for KV Manager since it provides direct access to your Cloudflare KV data. This guide covers best practices for:
- Authentication and authorization
- API security
- Data protection
- Network security
- Operational security
- Compliance

## Authentication Security

### Cloudflare Access Configuration

**Use strong identity providers:**
- ✅ GitHub with org membership
- ✅ Google Workspace (company domain)
- ✅ Azure AD / Microsoft 365
- ✅ Okta or other enterprise SSO
- ❌ Personal email providers

**Enable MFA:**
1. Go to Zero Trust → Settings → Authentication
2. Enable **Require authentication method**
3. Select **Require MFA**
4. Users must use 2FA to access

**Example secure policy:**
```
Policy name: Production Access
Action: Allow
Include:
  - Emails ending in @yourcompany.com
  - GitHub org: your-company
  - Require: Multi-factor authentication
Exclude:
  - Emails: contractor@external.com
```

### Session Management

**Set appropriate session duration:**
- **High security:** 1 hour
- **Balanced:** 8-12 hours
- **Convenience:** 24 hours
- **Not recommended:** >24 hours

**Enable session revocation:**
- Configure in Zero Trust settings
- Allow manual session termination
- Automatic revocation on user removal

### API Token Security

**Create dedicated token:**
```bash
# Don't use your Global API Key!
# Create scoped token with minimum permissions
```

**Required permissions only:**
- Workers KV Storage → Edit
- D1 → Edit
- R2 → Edit (if using backups)
- Account Analytics → Read (for KV metrics)

**Token rotation:**
- Rotate every 90 days
- Use different tokens for dev/staging/prod
- Document token purpose and owner

**Store securely:**
```bash
# Use Wrangler secrets (encrypted)
wrangler secret put API_KEY

# Never commit to git
# Never log or print
# Never share via email/slack
```

## Authorization and Access Control

### Principle of Least Privilege

**Limit who can access:**
- Only essential team members
- Use specific Access policies
- Remove access when no longer needed

**Access policy tiers:**

**Tier 1 - Read Only (future feature):**
- View namespaces and keys
- Search and export only
- No create/update/delete

**Tier 2 - Standard:**
- Full key operations
- Import/export
- No namespace deletion

**Tier 3 - Admin:**
- All operations
- Namespace management
- User management

### Namespace Isolation

**Use separate namespaces:**
- `production-*` - Production data
- `staging-*` - Staging environment
- `development-*` - Dev/test data

**Avoid mixing:**
- Don't store test data in production namespace
- Don't use production keys in development
- Separate by environment and purpose

## API Security

### HTTPS Enforcement

**Always use HTTPS:**
- Cloudflare provides SSL automatically
- Custom domain requires valid certificate
- Never access over HTTP

**HSTS Headers:**
```typescript
// Worker automatically includes
'Strict-Transport-Security': 'max-age=31536000; includeSubDomains'
```

### CORS & Cross-Origin Protection

**Strict origin allowlist:**
```typescript
// worker/utils/cors.ts
// Same-origin (url.origin) is trusted by default.
// Additional origins are parsed from the optional ALLOWED_ORIGINS secret:
const configuredOrigins = parseAllowedOrigins(env.ALLOWED_ORIGINS);
```

- Credentialed CORS headers (`Access-Control-Allow-Origin` and `Access-Control-Allow-Credentials: true`) are **only** emitted for same-origin requests or origins explicitly listed in `ALLOWED_ORIGINS` (plus `localhost` / `127.0.0.1` strictly in unauthenticated local mock development).
- Cross-origin state-changing API requests (`POST`, `PUT`, `PATCH`, `DELETE`) from untrusted origins are rejected with `403 Forbidden`.
- Keep `workers_dev = false` and `preview_urls = false` in `wrangler.toml` when deploying on a custom domain, or ensure your Cloudflare Access policy explicitly covers every reachable Worker hostname.

**Review regularly:**
- Remove unused entries from `ALLOWED_ORIGINS`
- Don't allow development URLs in production
- Use specific subdomains

### Rate Limiting

**Cloudflare Workers rate limits:**
- Automatic DDoS protection
- Per-IP rate limiting
- Global rate limits

**Additional protection:**
```typescript
// Optional: Custom rate limiting
const rateLimiter = new RateLimiter({
  maxRequests: 100,
  windowMs: 60000  // 100 requests per minute
});
```

### Input Validation

**Validate all inputs:**
- Key names (max 512 bytes, no null bytes)
- Values (max 25 MiB)
- Metadata (valid JSON)
- TTL (≥60 seconds)

**Sanitize user input:**
```typescript
// Example: Validate key name
function validateKeyName(name: string): boolean {
  if (!name || name.length > 512) return false;
  if (name.includes('\0')) return false;
  return true;
}
```

### SQL Injection Prevention

**Use parameterized queries:**
```typescript
// ✅ Safe - parameterized
db.prepare('SELECT * FROM audit_log WHERE user_email = ?')
  .bind(email)
  .all();

// ❌ Unsafe - string concatenation
db.prepare(`SELECT * FROM audit_log WHERE user_email = '${email}'`)
  .all();
```

## Data Protection

### Data at Rest

**Cloudflare encryption:**
- KV: Encrypted automatically
- D1: Encrypted automatically
- R2: Encrypted automatically
- AES-256 encryption

**Additional protection:**
- Encrypt sensitive values before storing
- Use Cloudflare's encryption features
- Consider client-side encryption for highly sensitive data

### Data in Transit

**TLS 1.3:**
- All connections use TLS 1.3
- Certificate validation
- Perfect forward secrecy

**API communication:**
- JWT tokens in headers (not URL)
- No sensitive data in logs
- HTTPS only

### Data Backup Security

**Secure backups:**
```bash
# R2 backups are encrypted by default
# Export downloads should be stored securely
# Don't commit backups to public repos
```

**Access control:**
- Limit who can create backups
- Limit who can restore
- Audit all backup operations

**Retention policy:**
- Define backup retention (30/90 days)
- Secure deletion after retention
- Compliance with data laws (GDPR, etc.)

## Network Security

### IP Restrictions

**Cloudflare Access policies:**
```
Policy: Office Only
Include:
  - Email ending in @company.com
  - IP ranges: 203.0.113.0/24
```

**Use cases:**
- Restrict to office/VPN IPs
- Block suspicious regions
- Geo-based access control

### DNS Security

**DNSSEC:**
- Enable for your domain
- Prevents DNS hijacking
- Cloudflare supports DNSSEC

**Domain verification:**
- Use Cloudflare nameservers
- Verify domain ownership
- Monitor DNS changes

### DDoS Protection

**Cloudflare automatic:**
- DDoS mitigation included
- Rate limiting
- Challenge pages for suspicious traffic

**Additional:**
- Enable "Under Attack" mode if needed
- Configure firewall rules
- Monitor traffic patterns

## Operational Security

### Monitoring and Alerting

**Monitor:**
- Failed authentication attempts
- High error rates
- Unusual access patterns
- Large bulk operations
- Database size growth

**Scheduled Threshold Monitoring:**
Secure your deployment with our proactive threat detection capabilities. Configure hourly background cron jobs to monitor thresholds automatically. Proactively detect abnormal error rates, unusual operation volumes, unexpected data growth, and security anomalies by tying threshold breaches directly to your incident response webhooks and comprehensive Audit Log integration.

**Set up alerts:**
```yaml
# Example alert rules
- Failed logins > 10 in 5 minutes
- Error rate > 5% for 1 minute
- Bulk operation > 100,000 keys
- Database size > 800 MB
```

**Tools:**
- Cloudflare Analytics
- Worker logs (`wrangler tail`)
- Custom alerting (email, Slack, PagerDuty)

### Audit Logging

**Log all operations:**
- Who did what, when
- Create, update, delete operations
- Login/logout events
- Failed access attempts

**Review regularly:**
- Daily: Check for anomalies
- Weekly: Review all operations
- Monthly: Compliance audit
- Quarterly: Security review

**Export and archive:**
```bash
# Monthly audit log export
curl https://kv.yourdomain.com/api/audit/export > audit-YYYY-MM.csv

# Store securely (encrypted, access-controlled)
```

### Incident Response

**Prepare incident response plan:**

1. **Detection:**
   - Monitor alerts
   - Review audit logs
   - User reports

2. **Containment:**
   - Revoke compromised tokens
   - Block malicious IPs
   - Disable affected accounts

3. **Investigation:**
   - Review audit logs
   - Identify affected data
   - Determine attack vector

4. **Recovery:**
   - Restore from backups if needed
   - Reset credentials
   - Update access policies

5. **Post-mortem:**
   - Document incident
   - Update procedures
   - Implement preventions

### Secret Management

**Never expose secrets:**
```bash
# ✅ Use Wrangler secrets
wrangler secret put API_KEY

# ❌ Don't do this
export API_KEY="sk_live_..." # In shell
git add .env  # In version control
console.log(API_KEY)  # In logs
```

**Secret rotation:**
- API tokens: Every 90 days
- Access to policies: Quarterly review
- Remove unused secrets
- Document active secrets

### Software Updates

**Keep dependencies updated:**
```bash
# Regular updates
npm update
npm audit fix

# Check for vulnerabilities
npm audit
```

**Monitor security advisories:**
- Cloudflare Workers updates
- React/TypeScript updates
- Security bulletins

## Compliance

### GDPR Compliance

**Data subject rights:**
- Right to access (export user's operations)
- Right to erasure (delete audit logs)
- Right to portability (export data)

**Implement:**
```sql
-- Export user data
SELECT * FROM audit_log WHERE user_email = 'user@example.com';

-- Delete user data (after retention period)
DELETE FROM audit_log 
WHERE user_email = 'user@example.com' 
AND timestamp < datetime('now', '-1 year');
```

**Document:**
- Data retention policies
- User data handling procedures
- Privacy policy

### SOC 2 Compliance

**Requirements:**
- Access controls (✓ Cloudflare Access)
- Audit logging (✓ Comprehensive audit log)
- Encryption (✓ TLS + at-rest encryption)
- Backup and recovery (✓ R2 backups)
- Incident response (Document plan)

### HIPAA Compliance

**If handling PHI:**
- Business Associate Agreement (BAA) with Cloudflare
- Additional encryption
- Access controls
- Audit logging
- Regular security assessments

**Note:** Consult legal/compliance team

## Security Checklist

### Deployment

- [ ] Cloudflare Access configured
- [ ] Strong identity provider (GitHub/Google/Azure AD)
- [ ] MFA enabled
- [ ] Access policies restrictive (not "allow all")
- [ ] API token with minimum permissions
- [ ] All secrets set via Wrangler secrets
- [ ] HTTPS enforced
- [ ] `workers_dev = false` and `preview_urls = false` set when using a custom domain (or all hostnames covered by Cloudflare Access)
- [ ] CORS origins restricted (`ALLOWED_ORIGINS` configured only for trusted cross-origin frontends)
- [ ] Custom domain with valid SSL

### Ongoing

- [ ] Monitor audit logs weekly
- [ ] Review access policies monthly
- [ ] Rotate API tokens quarterly
- [ ] Update dependencies monthly
- [ ] Review user access quarterly
- [ ] Test backup restore quarterly
- [ ] Security audit annually

### Incident Response

- [ ] Incident response plan documented
- [ ] Team knows escalation procedures
- [ ] Emergency contacts documented
- [ ] Backup and restore tested
- [ ] Token rotation procedure documented

## Security Tools

### Recommended Tools

**Monitoring:**
- Cloudflare Analytics
- Custom alerting (email/Slack)
- Log aggregation (if needed)

**Scanning:**
- `npm audit` - Dependency vulnerabilities
- Snyk - Continuous monitoring
- OWASP ZAP - Security testing

**Access Management:**
- Cloudflare Access
- GitHub/Google admin console
- API token rotation reminders

## Reporting Security Issues

If you discover a security vulnerability:

1. **Don't** open a public GitHub issue
2. **Email** security concerns to: admin@adamic.tech
3. **Include:**
   - Description of vulnerability
   - Steps to reproduce
   - Potential impact
   - Suggested fix (if any)

**Response time:**
- Acknowledge: Within 24 hours
- Initial assessment: Within 72 hours
- Fix timeline: Based on severity

## Additional Resources

### Cloudflare Documentation

- [Zero Trust Documentation](https://developers.cloudflare.com/cloudflare-one/)
- [Workers Security](https://developers.cloudflare.com/workers/platform/security/)
- [KV Security](https://developers.cloudflare.com/kv/reference/security/)

### Security Standards

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [CIS Controls](https://www.cisecurity.org/controls)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)

## Next Steps

- **[[Authentication]]** - Detailed auth configuration
- **[[Audit Logging]]** - Tracking operations
- **[[Configuration]]** - Secure configuration
- **[[Troubleshooting]]** - Security issues

