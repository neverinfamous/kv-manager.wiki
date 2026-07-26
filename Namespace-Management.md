# Namespace Management

Empower your workflow with this definitive guide to organizing and managing Cloudflare Workers KV namespaces in KV Manager, ensuring unmatched scale and efficiency.

## Overview

Namespaces are the top-level containers for your KV data. Each namespace can hold millions of keys and is identified by a unique ID and title.

## Viewing Namespaces

The home page displays all your KV namespaces. You can switch between two view modes using the **Grid/List toggle** in the filter bar:

### List View (Default)

A compact table view optimized for performance when you have many namespaces:
- **Namespace name** - Click to browse keys
- **Namespace ID** - Click to copy to clipboard
- **Est. Keys** - Estimated key count in the namespace
- **Actions** - Inline icon buttons with hover tooltips: Browse, Export, Import, Backup to R2, Restore from R2, Sync Search, Rename, Delete

### Grid View

Card-based layout with full action buttons:
- **Namespace name** - The title you assigned
- **Namespace ID** - Cloudflare's unique identifier (click to copy)
- **Key count** - Total number of keys (approximate)
- **Last accessed** - When the namespace was last viewed or modified
- **Action buttons** - Quick access to all operations (Browse, Export, Import, Backup, Restore, Sync, Rename, Delete)

> **Tip:** Your view preference is automatically saved and persists across browser sessions.

## Creating a Namespace

**Steps:**
1. Click the **Create Namespace** button on the home page
2. Enter a unique namespace name
3. Click **Create**
4. The new namespace appears in the list

**Naming Rules:**
- Alphanumeric characters only (a-z, A-Z, 0-9)
- Hyphens (`-`) and underscores (`_`) allowed
- Must be unique within your Cloudflare account
- Case-sensitive
- Cannot be empty

**Example names:**
- `production-cache`
- `user_sessions`
- `api-v2-data`

## Browsing Keys

**To view keys in a namespace:**
1. Click **Browse Keys** on the namespace card
2. Keys are displayed with pagination (100 per page)
3. Use **Next** / **Previous** buttons to navigate

**Key List Display:**
- **Key name** - The key identifier
- **Value preview** - First 100 characters of the value
- **Expiration** - TTL or expiration timestamp (if set)
- **Metadata indicator** - Shows if KV native metadata exists

## Namespace Statistics

Click on a namespace card to view detailed statistics:
- Total key count
- First accessed timestamp
- Last accessed timestamp
- Storage usage (approximate)

### Threshold Monitoring

You can configure automated alerts per namespace by setting limits on key metrics. When scheduled checks run (executed via an hourly cron trigger), if the limits are breached, webhooks are triggered to notify your team and the event is recorded in the Audit Log. 

> **Note:** These checks query the Cloudflare Analytics API and will incur standard API usage for those requests.

Configurable limits include:
- **Storage Bytes**: Maximum allowed storage size before an alert is fired.
- **Operation Rate**: Threshold for read/write requests over a given period.
- **P99 Latency**: Maximum acceptable latency for the 99th percentile of operations.

## Renaming a Namespace

**Steps:**
1. Click the three-dot menu (⋮) on the namespace card
2. Select **Rename**
3. Enter the new name
4. Click **Rename**

**Note:** Renaming updates the title but doesn't affect the namespace ID or keys.

## Deleting a Namespace

⚠️ **Warning:** This action permanently deletes ALL keys in the namespace and cannot be undone!

**Steps:**
1. Click the three-dot menu (⋮) on the namespace card
2. Select **Delete**
3. Confirm deletion in the dialog
4. Type the namespace name to confirm (safety check)
5. Click **Delete Namespace**

**What happens:**
- All keys are permanently deleted from Cloudflare KV
- D1 metadata (tags, custom metadata) is removed
- Audit log entry is created
- Operation cannot be reversed

**Best Practices:**
- Export namespace before deletion (see [[Import and Export]])
- Or create R2 backup (see [[R2 Backup and Restore]])
- Double-check you're deleting the correct namespace

## Exporting a Namespace

Export all keys and metadata to a file for backup or migration.

**Quick Steps:**
1. Click **Export** on namespace card
2. Select format (JSON or NDJSON)
3. Monitor progress
4. Download file when complete

See **[[Import and Export]]** for detailed export guide.

## Importing to a Namespace

Import keys from a JSON or NDJSON file.

**Quick Steps:**
1. Click **Import** on namespace card
2. Select file
3. Choose collision strategy (skip/overwrite/fail)
4. Monitor progress

See **[[Import and Export]]** for detailed import guide.

## R2 Backup Operations

Back up namespace to R2 cloud storage or restore from backup.

**Backup:**
1. Click **Backup to R2** on namespace card
2. Select format
3. Monitor progress
4. Backup stored at `backups/{namespaceId}/{timestamp}.json`

**Restore:**
1. Click **Restore from R2** on namespace card
2. View available backups
3. Select backup to restore
4. Monitor progress

See **[[R2 Backup and Restore]]** for detailed guide.

## Batch Operations

Select multiple namespaces for batch backup or restore operations.

**Steps:**
1. Check the checkboxes on multiple namespace cards
2. Toolbar appears with batch options
3. Choose **Batch Backup to R2** or **Batch Restore from R2**
4. Monitor progress for all operations

## Namespace Audit Log

View complete operation history for a namespace.

**Access:**
1. Click **Audit Log** in navigation
2. Select namespace from dropdown
3. View all operations (create, update, delete, bulk ops)

See **[[Audit Logging]]** for detailed guide.

## Protected Namespaces

Some namespaces are hidden from the UI:
- System namespaces (internal to Cloudflare)
- Namespaces with special prefixes
- Hidden via access control

These namespaces remain accessible via Cloudflare API but are not shown in KV Manager for safety.

## Namespace Limits

Cloudflare KV has the following limits per namespace:
- **Keys**: Unlimited
- **Key size**: Max 512 bytes
- **Value size**: Max 25 MiB
- **Metadata size**: Max 1024 bytes (KV native)
- **Operations**: Subject to Workers plan limits

See [Cloudflare KV documentation](https://developers.cloudflare.com/kv/platform/limits/) for current limits.

## Best Practices

### Organization
- Use descriptive namespace names (`production-cache` not `cache1`)
- Separate environments (production, staging, development)
- Group related data in same namespace
- Use tags within keys for further organization

### Performance
- Keep namespaces under 10 million keys for best performance
- Use consistent key naming within namespaces
- Consider partitioning very large datasets across multiple namespaces

### Safety
- Always export before major changes
- Use R2 backups for important namespaces
- Test operations in staging before production
- Review audit logs regularly

### Maintenance
- Delete unused namespaces to reduce clutter
- Clean up expired keys periodically
- Monitor storage usage via Cloudflare dashboard

## Troubleshooting

### Namespace Not Appearing

**Causes:**
- Recently created (may take a moment to appear)
- Protected/system namespace
- Access permissions issue

**Solution:** Refresh page, check Cloudflare dashboard

### Cannot Delete Namespace

**Error:** "Namespace has keys"

**Solution:** Keys must be deleted first. Use bulk delete or delete namespace will remove all keys.

### Export/Import Fails

See **[[Troubleshooting]]** for detailed solutions.

## Next Steps

- **[[Key Operations]]** - Managing keys within namespaces
- **[[Bulk Operations]]** - Processing multiple keys efficiently
- **[[Import and Export]]** - Data migration and backups
- **[[Audit Logging]]** - Track namespace operations

