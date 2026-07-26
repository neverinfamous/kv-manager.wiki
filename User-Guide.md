# User Guide

Maximize your productivity with KV Manager. This complete guide provides everything you need to master daily operations and unlock the full potential of your data management workflow.

## Table of Contents

- [Navigation](#navigation)
- [Managing Namespaces](#managing-namespaces)
- [Working with Keys](#working-with-keys)
- [Bulk Operations](#bulk-operations)
- [Import and Export](#import-and-export)
- [R2 Backup and Restore](#r2-backup-and-restore)
- [Searching](#searching)
- [Job History](#job-history)
- [Audit Logs](#audit-logs)
- [Theme Settings](#theme-settings)
- [Scheduled Threshold Monitoring](#scheduled-threshold-monitoring)

## Navigation

The main navigation bar provides access to all features:

- **Namespaces** - Browse and manage KV namespaces (home view)
- **Search** - Cross-namespace key search
- **Job History** - View bulk operation history
- **Audit Log** - View operation audit trail
- **Theme Toggle** - Switch between light, dark, and system themes

## Managing Namespaces

### Viewing Namespaces

The home page displays all your KV namespaces as cards showing:
- Namespace name and ID
- Key count
- Last accessed timestamp
- Available actions

### Creating a Namespace

1. Click **Create Namespace** button
2. Enter a unique namespace name
3. Click **Create**
4. The new namespace appears in the list

**Naming Rules:**
- Alphanumeric characters, hyphens, and underscores only
- Must be unique within your account
- Cannot be changed after creation (but can be renamed via API)

### Browsing Keys

1. Click **Browse Keys** on any namespace card
2. View paginated list of keys
3. Use **Next** / **Previous** for navigation
4. See key name, value preview, and metadata

### Exporting a Namespace

See **[[Import and Export]]** for detailed export instructions.

Quick steps:
1. Click **Export** on namespace card
2. Select format (JSON or NDJSON)
3. Monitor progress
4. Download file when complete

### Importing to a Namespace

See **[[Import and Export]]** for detailed import instructions.

Quick steps:
1. Click **Import** on namespace card
2. Select JSON or NDJSON file
3. Choose collision strategy
4. Monitor progress

### Renaming a Namespace

1. Click the three-dot menu (⋮) on namespace card
2. Select **Rename**
3. Enter new name
4. Click **Rename**

### Deleting a Namespace

⚠️ **Warning:** This permanently deletes all keys in the namespace!

1. Click the three-dot menu (⋮) on namespace card
2. Select **Delete**
3. Confirm deletion in the dialog
4. Namespace and all keys are removed

## Working with Keys

### Adding a Key

1. Browse to a namespace
2. Click **Add Key** button
3. Fill in the form:
   - **Key Name** (required) - Unique identifier
   - **Value** (required) - Key value (text or JSON)
   - **TTL** (optional) - Expiration in seconds (minimum 60)
4. Optionally add metadata and tags in the "Metadata & Tags" tab
5. Click **Save**

### Viewing a Key

1. Click on any key in the list
2. View details:
   - Key name and value
   - KV Native Metadata (up to 1024 bytes)
   - D1 Custom Metadata (unlimited)
   - Tags
   - TTL/expiration info

### Editing a Key

1. Click on the key to open details
2. Modify value, metadata, tags, or TTL
3. Click **Save Changes**
4. Previous version is backed up automatically

### Setting TTL (Expiration)

Keys can expire automatically after a specified time.

**Setting TTL:**
1. Edit the key
2. Enter TTL in seconds (minimum: 60)
3. Save

**Removing TTL:**
1. Edit the key
2. Clear the TTL field
3. Save

**Note:** TTL is relative from when the key is saved. For absolute expiration, use the API's `expiration` field.

### Adding Metadata

KV Manager supports two types of metadata:

#### KV Native Metadata
- Stored directly in Cloudflare KV
- Retrieved with the key value
- **Limit:** 1024 bytes
- Fast access
- Use for frequently accessed metadata

#### D1 Custom Metadata
- Stored in D1 database
- Searchable
- **No size limit**
- Use for large metadata or searchable fields

**To add metadata:**
1. Edit the key
2. Switch to "Metadata & Tags" tab
3. Enter JSON in the appropriate field
4. Save

### Adding Tags

Tags help organize and search keys.

1. Edit the key
2. Switch to "Metadata & Tags" tab
3. Enter tags (comma-separated or press Enter after each)
4. Save

**Example tags:** `production`, `cache`, `user-data`, `v2`

### Deleting a Key

1. Select the checkbox next to the key
2. Click **Delete Selected**
3. Confirm deletion

Or:
1. Click on the key to open details
2. Click **Delete** button
3. Confirm deletion

### Restoring a Key

Keys are backed up before modification. To restore:

1. Click on the key
2. Click **Restore** button (if backup exists)
3. Previous version is restored

**Note:** Only the most recent version is stored.

## Bulk Operations

See **[[Bulk Operations]]** for detailed information.

### Selecting Multiple Keys

1. Use checkboxes next to keys
2. Or click "Select All" to select all keys on current page

### Bulk Delete

1. Select keys
2. Click **Delete Selected**
3. Confirm deletion
4. Monitor progress in job dialog

### Bulk Copy

Copy keys to another namespace:

1. Select keys
2. Click **Copy to Namespace**
3. Select destination namespace
4. Click **Copy**
5. Monitor progress

### Bulk TTL Update

Set expiration on multiple keys:

1. Select keys
2. Click **Update TTL**
3. Enter TTL in seconds (minimum 60)
4. Click **Update**
5. Monitor progress

### Bulk Tag Operations

Apply, remove, or replace tags on multiple keys:

1. Select keys
2. Click **Apply Tags**
3. Choose operation:
   - **Add** - Add tags to existing tags
   - **Remove** - Remove specified tags
   - **Replace** - Replace all tags
4. Enter tags
5. Click **Apply**
6. Monitor progress

## Import and Export

See **[[Import and Export]]** for complete documentation.

### Export Format

Both JSON and NDJSON formats are supported.

**JSON Example:**
```json
[
  {
    "name": "user:123",
    "value": "John Doe",
    "ttl": 3600,
    "metadata": {"type": "user"},
    "custom_metadata": {"email": "john@example.com"},
    "tags": ["active", "premium"]
  }
]
```

**NDJSON Example:**
```json
{"name":"user:123","value":"John Doe","ttl":3600,"tags":["active"]}
{"name":"user:456","value":"Jane Doe","ttl":3600,"tags":["active"]}
```

### Collision Strategies

When importing, choose how to handle existing keys:

- **Skip** - Don't import if key exists
- **Overwrite** - Replace existing key
- **Fail** - Stop import if any key exists

## R2 Backup and Restore

See **[[R2 Backup and Restore]]** for complete documentation.

### Creating a Backup

1. Click **Backup to R2** on namespace card
2. Select format (JSON or NDJSON)
3. Monitor progress
4. Backup is stored in R2 at `backups/{namespaceId}/{timestamp}.json`

### Restoring from Backup

1. Click **Restore from R2** on namespace card
2. View list of available backups
3. Select a backup
4. Click **Restore**
5. Monitor progress

**Note:** Restore always overwrites existing keys.

### Batch Operations

Select multiple namespaces for batch backup or restore:

1. Check checkboxes on namespace cards
2. Toolbar appears with batch options
3. Choose **Batch Backup to R2** or **Batch Restore from R2**
4. Monitor progress for all operations

## Searching

See **[[Search and Discovery]]** for complete documentation.

### Basic Search

1. Click **Search** in navigation
2. Enter key name pattern
3. Results appear automatically

**Example:** Search "user" finds "user:123", "user:456", "user_settings", etc.

### Filter by Namespace

1. Enter search query
2. Select namespace from dropdown
3. Results filtered to that namespace

### Filter by Tags

1. Enter tag names (comma-separated)
2. Leave key name empty to search by tags only
3. Or combine key name + tags

**Example:** Tags "production,cache" finds all keys with both tags.

### Search Limitations

- **Searches key names only** (not values)
- **Searches D1 metadata** (not KV values)
- **Only indexed keys appear** (keys created through UI are auto-indexed)
- External keys need manual indexing (see [[Search and Discovery]])

## Job History

See **[[Job History]]** for complete documentation.

### Viewing Jobs

1. Click **Job History** in navigation
2. View all your bulk operations
3. See status, operation type, progress, and timestamps

### Filtering Jobs

Use advanced filters:

- **Status** - completed, failed, running, queued
- **Operation Type** - export, import, bulk delete, bulk copy, bulk TTL, bulk tag
- **Namespace** - filter by specific namespace
- **Date Range** - Last 24h, Last 7 days, Last 30 days, or custom range
- **Job ID** - search by job ID (partial matches)
- **Min Errors** - filter jobs with error count >= threshold

### Sorting Jobs

Click column headers to sort by:
- Started At (default)
- Completed At
- Total Keys
- Error Count
- Progress Percentage

Toggle ascending/descending with sort direction arrow.

### Viewing Job Details

1. Click any job card
2. View detailed event timeline
3. See milestone events: started → 25% → 50% → 75% → completed

### Clearing Filters

Click **Clear All Filters** to reset to defaults.

## Audit Logs

See **[[Audit Logging]]** for complete documentation.

### Viewing Audit Logs

1. Click **Audit Log** in navigation
2. Select a namespace
3. View operation history

### Filtering Logs

- **Operation Type** - create, update, delete, bulk operations
- **Pagination** - Browse historical entries

### Exporting Logs

1. View audit log for namespace
2. Click **Export to CSV**
3. Download CSV file

**CSV includes:** timestamp, user, operation, key name, details

## Theme Settings

### Changing Theme

Click the theme toggle in the navigation bar:

- **System** - Follows OS theme preference
- **Light** - Light mode
- **Dark** - Dark mode

### Theme Persistence

Theme preference is saved in browser localStorage and persists across sessions.

## Scheduled Threshold Monitoring

KV Manager includes an enterprise-grade scheduled threshold monitoring system to ensure **uncompromising reliability and proactive problem detection**. Instead of waiting for users to report issues or manually checking metrics, you can configure thresholds that automatically notify you the moment anomalies are detected.

- **Proactive detection via Hourly Cron**: Automatically checks namespace health, API polling metrics, and operational performance on a reliable hourly schedule.
- **Alerts and Webhooks**: Triggers configurable webhooks to notify your team before problems impact users.
- **Configurable Limits & Penalty Tracking**: Set distinct thresholds for storage size, operation rates, latency per namespace, and API penalty tracking.
- **Audit Log Integration**: Correlate threshold breaches directly with your audit logs for rapid root-cause analysis.

## Tips and Best Practices

### Performance
- Use pagination for namespaces with many keys
- Bulk operations are rate-limited for stability
- Large imports/exports may take several minutes

### Organization
- Use consistent tag naming (e.g., `env:production`, `type:cache`)
- Add metadata for searchability
- Use meaningful key names (e.g., `user:123` vs. `u123`)

### Safety
- Always export before bulk delete
- Use R2 backups for important namespaces
- Review audit logs regularly
- Test imports with "Skip" collision strategy first

### Efficiency
- Use bulk operations for multiple keys
- Tag keys for easy filtering
- Use custom metadata for large data
- Monitor job history for operation status

## Next Steps

- **[[Metadata and Tags]]** - Deep dive into metadata
- **[[Bulk Operations]]** - Advanced bulk processing
- **[[API Reference]]** - Programmatic access
- **[[Troubleshooting]]** - Common issues

