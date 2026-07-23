# Key Operations

Master your data with effortless key and value management. This comprehensive guide empowers you to seamlessly create, read, update, and delete entries in Cloudflare Workers KV to ensure peak application performance.

## Overview

Keys are the individual data entries within a namespace. Each key has:
- **Name** - Unique identifier (up to 512 bytes)
- **Value** - Data content (up to 25 MiB)
- **TTL** - Optional expiration time (minimum 60 seconds)
- **KV Native Metadata** - Optional JSON metadata (up to 1024 bytes)
- **D1 Custom Metadata** - Optional unlimited metadata stored in D1
- **Tags** - Optional tags for organization (stored in D1)

## Listing Keys

Keys are displayed with cursor-based pagination (100 keys per page).

**Navigation:**
- Click **Browse Keys** on a namespace
- Use **Next** / **Previous** buttons
- Pagination cursor maintained automatically

**Display Columns:**
- Key name
- Value preview (first 100 characters)
- Expiration (if set)
- Metadata indicator
- Checkbox for bulk operations

## Creating a Key

**Steps:**
1. Browse to a namespace
2. Click **Add Key** button
3. Fill in the form:
   - **Key Name** (required) - Must be unique in namespace
   - **Value** (required) - Any string or JSON
   - **TTL** (optional) - Expiration in seconds (min 60)
4. Optionally switch to "Metadata & Tags" tab
5. Click **Save**

**Key Name Rules:**
- Up to 512 bytes
- Can contain any characters except null bytes
- Case-sensitive (`user:123` ≠ `User:123`)
- Must be unique within namespace

**Value Guidelines:**
- Max 25 MiB
- Can be plain text, JSON, or binary data
- JSON is automatically formatted in UI

**TTL Guidelines:**
- Minimum: 60 seconds
- Maximum: No limit
- Relative from current time
- Key auto-deleted when TTL expires

## Viewing a Key

**Steps:**
1. Click on any key in the list
2. View details panel showing:
   - Key name and value
   - Creation timestamp
   - Expiration info (if set)
   - KV native metadata
   - D1 custom metadata
   - Tags

**Tabs:**
- **Value** - Key value and basic info
- **Metadata & Tags** - All metadata and tags

## Editing a Key

**Steps:**
1. Click on the key to open details
2. Click **Edit** button
3. Modify value, metadata, tags, or TTL
4. Click **Save Changes**

**What can be edited:**
- ✅ Value
- ✅ TTL/expiration
- ✅ KV native metadata
- ✅ D1 custom metadata
- ✅ Tags
- ✅ Key name (via Rename feature)

**Backup:**
Previous version is automatically backed up before save (single version).

## Renaming a Key

Rename keys while preserving all associated data.

**Steps:**
1. Browse to a namespace
2. Click the **Pencil icon** next to the key you want to rename
3. Enter the new key name in the dialog
4. Click **Rename**

**What happens during rename:**
- Value is copied to new key name
- KV native metadata is preserved
- D1 custom metadata and tags are migrated
- Original key is deleted
- Audit log entry is created

**Note:** If a key with the new name already exists, it will be overwritten.

## Deleting a Key

**Single Key:**
1. Click on the key
2. Click **Delete** button
3. Confirm deletion

**Or:**
1. Check the checkbox next to the key
2. Click **Delete Selected**
3. Confirm

**Multiple Keys:**
1. Check checkboxes for multiple keys
2. Click **Delete Selected**
3. Confirm bulk deletion

See **[[Bulk Operations]]** for large-scale deletions.

## TTL and Expiration

Keys can automatically expire after a specified time.

### Setting TTL

**Via UI:**
1. Edit or create key
2. Enter TTL in seconds (minimum 60)
3. Save

**Example TTLs:**
- 60 = 1 minute
- 3600 = 1 hour
- 86400 = 1 day
- 604800 = 1 week

### Viewing Expiration

Keys with TTL show expiration timestamp in the list:
- "Expires in 5 minutes"
- "Expires in 2 hours"
- "Expires on <MMM DD, YYYY HH:MM AM/PM>"

### Removing TTL

1. Edit the key
2. Clear the TTL field
3. Save

Key will no longer expire automatically.

### Bulk TTL Update

Update TTL on multiple keys at once:

1. Select keys with checkboxes
2. Click **Update TTL**
3. Enter new TTL
4. Click **Update**

See **[[Bulk Operations]]** for details.

## Metadata Management

KV Manager supports two types of metadata:

### KV Native Metadata

**Storage:** Cloudflare KV  
**Limit:** 1024 bytes  
**Retrieval:** Retrieved with key value  
**Use case:** Small, frequently accessed metadata

**Setting KV Native Metadata:**
1. Edit or create key
2. Go to "Metadata & Tags" tab
3. Enter JSON in "KV Native Metadata" field
4. Save

**Example:**
```json
{
  "type": "user",
  "version": "1.0",
  "cached": true
}
```

### D1 Custom Metadata

**Storage:** D1 database  
**Limit:** Unlimited  
**Retrieval:** Separate API call  
**Use case:** Large metadata, searchable fields

**Setting D1 Custom Metadata:**
1. Edit or create key
2. Go to "Metadata & Tags" tab
3. Enter JSON in "D1 Custom Metadata" field
4. Save

**Example:**
```json
{
  "email": "user@example.com",
  "preferences": {
    "theme": "dark",
    "language": "en"
  },
  "extended_profile": "...large data..."
}
```

### When to Use Each

| Feature | KV Native | D1 Custom |
|---------|-----------|-----------|
| Size limit | 1024 bytes | Unlimited |
| Retrieval speed | Fast (with value) | Moderate (separate query) |
| Searchable | No | Yes |
| Cost | Included in KV | D1 storage |
| Use case | Small, essential data | Large, searchable data |

See **[[Metadata and Tags]]** for detailed guide.

## Working with Tags

Tags help organize and find keys.

### Adding Tags

1. Edit or create key
2. Go to "Metadata & Tags" tab
3. Enter tags (comma-separated or press Enter)
4. Save

**Example tags:**
- `production`
- `cache`
- `user-data`
- `v2`

### Searching by Tags

1. Go to **Search** page
2. Enter tags in "Tags" field (comma-separated)
3. View results

See **[[Search and Discovery]]** for search guide.

### Bulk Tag Operations

Apply tags to multiple keys:

1. Select keys with checkboxes
2. Click **Apply Tags**
3. Choose operation:
   - **Add** - Add to existing tags
   - **Remove** - Remove specified tags
   - **Replace** - Replace all tags
4. Enter tags
5. Click **Apply**

See **[[Bulk Operations]]** for details.

## Backup and Restore

### Single Key Backup

KV Manager automatically backs up keys before modification.

**Restore previous version:**
1. Click on key
2. Click **Restore** button (if backup exists)
3. Confirm restore

**Note:** Only the most recent version is stored.

### Namespace-Level Backup

For backing up all keys, see:
- **[[Import and Export]]** - File-based backups
- **[[R2 Backup and Restore]]** - Cloud backups

## Advanced Operations

### Copying Keys

Copy keys between namespaces:

1. Select keys with checkboxes
2. Click **Copy to Namespace**
3. Select destination namespace
4. Click **Copy**

See **[[Bulk Operations]]** for details.

### Importing Keys

Import keys from JSON/NDJSON files:

See **[[Import and Export]]** for detailed guide.

### Exporting Keys

Export namespace keys to files:

See **[[Import and Export]]** for detailed guide.

## Key Naming Best Practices

### Hierarchical Naming

Use delimiters for organization:
- `user:123:profile`
- `cache:api:v2:users`
- `session:abc-def-ghi`

### Namespacing

Prefix keys with type or category:
- `product:*` for products
- `user:*` for users
- `cache:*` for cached data

### Versioning

Include version in key names:
- `config:v1`
- `schema:<YYYY-MM-DD>`
- `api:v2:endpoint`

### Avoid

- Random or cryptic names
- Very long keys (impacts performance)
- Special characters that need escaping

## Limits and Constraints

### Cloudflare KV Limits

- **Key name**: Max 512 bytes
- **Value size**: Max 25 MiB
- **Metadata size**: Max 1024 bytes (KV native)
- **Keys per namespace**: Unlimited
- **Operations**: Subject to Workers plan limits

### KV Manager Limits

- **List pagination**: 100 keys per page
- **Bulk operations**: 10,000 keys per batch
- **Import file size**: Browser memory limit
- **Search results**: Up to 1000 results

## Performance Tips

### Reading Keys

- Use KV native metadata for frequently accessed data
- Cache responses in your application
- Consider geographic placement of workers

### Writing Keys

- Batch writes when possible
- Use bulk operations for multiple keys
- Set appropriate TTLs to avoid manual cleanup

### Large Values

- Consider splitting large values across multiple keys
- Use compression for large text data
- Store large files in R2, reference in KV

## Troubleshooting

### Key Not Found

**Causes:**
- Key was deleted
- Key expired (TTL reached)
- Wrong namespace

**Solution:** Check namespace, verify key name, check audit log.

### Cannot Update Key

**Error:** "Key is too large"

**Solution:** Reduce value size or metadata size.

### TTL Not Working

**Cause:** TTL less than 60 seconds

**Solution:** Set TTL to 60 or greater.

## Next Steps

- **[[Metadata and Tags]]** - Deep dive into metadata systems
- **[[Bulk Operations]]** - Process multiple keys efficiently
- **[[Search and Discovery]]** - Find keys across namespaces
- **[[Import and Export]]** - Data migration

