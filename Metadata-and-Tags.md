# Metadata and Tags

Unlock the full potential of your data with KV Manager's powerful dual metadata system and dynamic tagging capabilities. This guide will show you how to organize, search, and manage your data context with ease.

## Overview

KV Manager provides three ways to add extra information to your keys:

1. **KV Native Metadata** - Stored in Cloudflare KV (1024 byte limit)
2. **D1 Custom Metadata** - Stored in D1 database (unlimited)
3. **Tags** - Stored in D1 for organization and search

## KV Native Metadata

### What Is It?

KV Native Metadata is JSON data stored directly in Cloudflare KV alongside your key value. It's retrieved automatically when you fetch the key.

**Specifications:**
- **Storage**: Cloudflare KV
- **Size Limit**: 1024 bytes
- **Retrieval**: Included with key value (fast)
- **Searchable**: No
- **Cost**: Included in KV operations

### When to Use

Use KV Native Metadata for:
- Small, essential metadata
- Frequently accessed data
- Data that's always needed with the value
- Performance-critical metadata

**Examples:**
```json
{
  "type": "user",
  "version": "1.0",
  "cached": true,
  "lastModified": "<YYYY-MM-DDTHH:MM:SSZ>"
}
```

### Setting KV Native Metadata

**Via UI:**
1. Create or edit a key
2. Go to "Metadata & Tags" tab
3. Enter JSON in "KV Native Metadata" field
4. Click **Save**

**Via API:**
```bash
curl -X PUT https://your-domain.com/api/keys/NAMESPACE_ID/KEY_NAME \
  -H "Content-Type: application/json" \
  -d '{
    "value": "example value",
    "metadata": {
      "type": "example",
      "version": "1.0"
    }
  }'
```

### Retrieving KV Native Metadata

**Via UI:**
Open key details → "Metadata & Tags" tab → View "KV Native Metadata"

**Via API:**
```bash
curl https://your-domain.com/api/keys/NAMESPACE_ID/KEY_NAME
```

Returns:
```json
{
  "value": "example value",
  "metadata": {
    "type": "example",
    "version": "1.0"
  }
}
```

## D1 Custom Metadata

### What Is It?

D1 Custom Metadata is JSON data stored in the D1 database. It's retrieved via a separate API call and can be searched.

**Specifications:**
- **Storage**: D1 database (SQLite)
- **Size Limit**: Unlimited (practical limit ~1 MB)
- **Retrieval**: Separate API call
- **Searchable**: Yes
- **Cost**: D1 storage and query costs

### When to Use

Use D1 Custom Metadata for:
- Large metadata (>1024 bytes)
- Searchable fields
- Data that's not always needed
- Extended user profiles
- Complex nested data

**Examples:**
```json
{
  "email": "user@example.com",
  "profile": {
    "firstName": "John",
    "lastName": "Doe",
    "bio": "...long text...",
    "preferences": {
      "theme": "dark",
      "language": "en",
      "notifications": true
    }
  },
  "permissions": ["read", "write", "admin"],
  "activity": {
    "lastLogin": "<YYYY-MM-DDTHH:MM:SSZ>",
    "loginCount": 42
  }
}
```

### Setting D1 Custom Metadata

**Via UI:**
1. Create or edit a key
2. Go to "Metadata & Tags" tab
3. Enter JSON in "D1 Custom Metadata" field
4. Click **Save**

**Via API:**
```bash
curl -X PUT https://your-domain.com/api/metadata/NAMESPACE_ID/KEY_NAME \
  -H "Content-Type: application/json" \
  -d '{
    "custom_metadata": {
      "email": "user@example.com",
      "extended_info": "..."
    }
  }'
```

### Retrieving D1 Custom Metadata

**Via UI:**
Open key details → "Metadata & Tags" tab → View "D1 Custom Metadata"

**Via API:**
```bash
curl https://your-domain.com/api/metadata/NAMESPACE_ID/KEY_NAME
```

Returns:
```json
{
  "custom_metadata": {
    "email": "user@example.com",
    "extended_info": "..."
  },
  "tags": ["production"]
}
```

## Using Both Metadata Types

You can use both KV Native and D1 Custom metadata on the same key!

**Example Use Case:**

```json
{
  // KV Native (small, essential)
  "metadata": {
    "type": "user",
    "version": "2.0",
    "cached": true
  },
  
  // D1 Custom (large, searchable)
  "custom_metadata": {
    "email": "user@example.com",
    "profile": {
      "firstName": "John",
      "lastName": "Doe",
      "bio": "...very long bio..."
    },
    "settings": {
      "...": "..."
    }
  }
}
```

**When fetching the key:**
- KV Native metadata comes with the value (fast)
- D1 Custom metadata requires separate call (if needed)

## Tags

### What Are Tags?

Tags are simple labels stored in D1 that help organize and search keys.

**Specifications:**
- **Storage**: D1 database
- **Format**: Array of strings
- **Limit**: Unlimited tags per key
- **Searchable**: Yes
- **Cost**: D1 storage

### When to Use

Use tags for:
- Environment labels (`production`, `staging`)
- Categories (`cache`, `user-data`, `config`)
- Versions (`v1`, `v2`, `legacy`)
- Status (`active`, `archived`, `deprecated`)
- Features (`premium`, `beta`, `experimental`)

### Adding Tags

**Via UI:**
1. Create or edit a key
2. Go to "Metadata & Tags" tab
3. Enter tags (comma-separated or press Enter after each)
4. Click **Save**

**Example tags:**
```
production, cache, user-data, v2, active
```

**Via API:**
```bash
curl -X PUT https://your-domain.com/api/metadata/NAMESPACE_ID/KEY_NAME \
  -H "Content-Type: application/json" \
  -d '{
    "tags": ["production", "cache", "v2"]
  }'
```

### Searching by Tags

**Via UI:**
1. Go to **Search** page
2. Enter tags in "Tags" field (comma-separated)
3. All specified tags must match (AND logic)

**Via API:**
```bash
curl "https://your-domain.com/api/search?tags=production,cache"
```

See **[[Search and Discovery]]** for details.

### Tag Naming Best Practices

**Good tag names:**
- `production` (environment)
- `cache` (type)
- `v2` (version)
- `user-data` (category)
- `active` (status)

**Avoid:**
- Very long tags
- Special characters (except hyphens)
- Random or unclear names
- Too many tags per key (keep under 10)

## Bulk Metadata Operations

### Bulk Tag Operations

Apply tags to multiple keys at once:

**Steps:**
1. Select keys with checkboxes
2. Click **Apply Tags**
3. Choose operation:
   - **Add** - Add to existing tags
   - **Remove** - Remove specified tags
   - **Replace** - Replace all tags
4. Enter tags
5. Click **Apply**

**Example:**
- Select 100 keys
- Choose "Add"
- Enter tags: `production, v2`
- All 100 keys get these tags added

See **[[Bulk Operations]]** for details.

## Import/Export with Metadata

When importing/exporting, all metadata types are included.

**Export Format:**
```json
[
  {
    "name": "user:123",
    "value": "John Doe",
    "ttl": 3600,
    "metadata": {
      "type": "user",
      "version": "1.0"
    },
    "custom_metadata": {
      "email": "john@example.com",
      "profile": "..."
    },
    "tags": ["production", "active"]
  }
]
```

**Import:**
All metadata fields are optional. Include any combination:
- Just `metadata` (KV Native only)
- Just `custom_metadata` and `tags` (D1 only)
- All three together

See **[[Import and Export]]** for details.

## Metadata Best Practices

### Structure

**Keep KV Native metadata flat:**
```json
{
  "type": "user",
  "version": "1.0",
  "cached": true
}
```

**D1 Custom metadata can be nested:**
```json
{
  "profile": {
    "personal": {
      "name": "...",
      "bio": "..."
    },
    "settings": {
      "...": "..."
    }
  }
}
```

### Size Management

**KV Native:**
- Monitor size (max 1024 bytes)
- Use compact field names
- Avoid unnecessary whitespace
- Consider shorter values

**D1 Custom:**
- No hard limit, but keep reasonable (<1 MB)
- Large files should go in R2, not metadata
- Use compression for very large text

### Searchability

**D1 Custom metadata fields are searchable:**
```bash
# Search keys by custom metadata content
curl "https://your-domain.com/api/search?query=john@example.com"
```

**Tags are also searchable:**
```bash
# Find all production cache keys
curl "https://your-domain.com/api/search?tags=production,cache"
```

### Performance

**Fast:**
- Reading KV Native metadata (included with value)
- Searching by tags (indexed in D1)

**Slower:**
- Reading D1 Custom metadata (separate query)
- Searching custom metadata content (full scan)

## Syncing External Keys

Keys created outside KV Manager (via API, CLI, etc.) won't have D1 metadata until indexed.

**To index existing keys:**
```bash
curl -X POST https://your-domain.com/api/admin/sync-keys/NAMESPACE_ID
```

This creates D1 entries for all keys in the namespace, enabling search and tags.

## Metadata Schema Examples

### User Profile
```json
{
  // KV Native
  "metadata": {
    "type": "user",
    "version": "2.0"
  },
  
  // D1 Custom
  "custom_metadata": {
    "email": "user@example.com",
    "profile": {
      "firstName": "John",
      "lastName": "Doe"
    }
  },
  
  // Tags
  "tags": ["active", "premium"]
}
```

### API Cache
```json
{
  // KV Native
  "metadata": {
    "type": "cache",
    "endpoint": "/api/users",
    "cached_at": "<YYYY-MM-DDTHH:MM:SSZ>"
  },
  
  // Tags
  "tags": ["cache", "api", "v2"]
}
```

### Configuration
```json
{
  // KV Native
  "metadata": {
    "type": "config",
    "environment": "production"
  },
  
  // D1 Custom
  "custom_metadata": {
    "description": "Main application configuration",
    "last_updated_by": "admin@example.com",
    "changelog": "..."
  },
  
  // Tags
  "tags": ["config", "production", "critical"]
}
```

## Troubleshooting

### Metadata Too Large

**Error:** "Metadata exceeds 1024 bytes"

**Solution:** Move to D1 Custom metadata instead.

### Tags Not Searchable

**Cause:** Key created outside UI, not indexed

**Solution:** Run sync-keys endpoint (see above).

### Custom Metadata Not Saving

**Cause:** Invalid JSON format

**Solution:** Validate JSON at https://jsonlint.com/

## Next Steps

- **[[Search and Discovery]]** - Search by tags and metadata
- **[[Bulk Operations]]** - Bulk tag operations
- **[[Import and Export]]** - Include metadata in exports
- **[[API Reference]]** - Metadata API endpoints

