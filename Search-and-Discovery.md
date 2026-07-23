# Search and Discovery

Master your data with this comprehensive guide to effortlessly discovering and pinpointing keys across namespaces in KV Manager, accelerating your search capabilities.

## Overview

KV Manager's search feature allows you to find keys across all namespaces by:
- **Key name** (partial matches)
- **Tags** (multiple tag filtering)
- **Namespace** (filter to specific namespace)

**Important:** Search queries D1 metadata only. Keys must be indexed in D1 to appear in search results.

## Basic Search

### Search by Key Name

1. Click **Search** in navigation
2. Enter key name pattern in "Search" field
3. Results appear automatically (debounced)

**Examples:**
- Search "user" finds: `user:123`, `user:456`, `user_settings`
- Search "cache" finds: `cache:api`, `api_cache`, `redis_cache`
- Search "config" finds: `config:prod`, `app_config`

**Note:** Searches key NAMES, not values or namespace names.

### Filter by Namespace

1. Enter search query
2. Select namespace from dropdown
3. Results filtered to that namespace only

**Use case:** Find all cache keys in production namespace

### Filter by Tags

1. Enter tags in "Tags" field (comma-separated)
2. Leave key name empty to search by tags only
3. Or combine key name + tags

**Examples:**
- Tags: `production,cache` - finds keys with BOTH tags
- Tags: `active` - finds all keys with "active" tag
- Query: `user`, Tags: `production` - finds user keys in production

## Search Results

Each result shows:
- **Key name** - Full key name
- **Namespace** - Which namespace it's in
- **Tags** - All tags on the key
- **Custom metadata preview** - First few fields

**Actions:**
- Click result to navigate to that key
- View full metadata by opening key

## Search Limitations

### Only Indexed Keys

**Keys appear in search when:**
- Created through KV Manager UI (auto-indexed)
- Updated through KV Manager UI
- Manually synced via sync-keys endpoint

**Keys DON'T appear when:**
- Created via Cloudflare API directly
- Created via Wrangler CLI
- Not yet indexed in D1

### Syncing External Keys

To index keys created outside KV Manager:

```bash
curl -X POST https://your-domain.com/api/admin/sync-keys/:namespaceId
```

This creates D1 metadata entries for all keys in the namespace.

### Search Scope

**What's searched:**
- ✅ Key names (partial match)
- ✅ Tags (exact match, all must match)
- ✅ Custom metadata content
- ❌ Key values (not searched)
- ❌ KV native metadata (not in D1)
- ❌ Namespace names

## Advanced Search

### Combining Filters

**Example 1:** Find production cache keys
- Query: `cache`
- Tags: `production`
- Namespace: (all)

**Example 2:** Find user keys in specific namespace
- Query: `user`
- Tags: (none)
- Namespace: `production-data`

**Example 3:** Find all v2 keys
- Query: (empty)
- Tags: `v2`
- Namespace: (all)

### Tag Logic

Tags use AND logic - all specified tags must match.

**Example:**
- Tags: `production,cache,v2`
- Finds keys that have ALL three tags
- Keys with only `production,cache` won't match

## Search Performance

**Fast searches:**
- Simple key name patterns
- Single tag filters
- Specific namespace filters

**Slower searches:**
- Complex patterns
- Multiple tag combinations
- Searching custom metadata content

**Optimization:**
- Use specific search terms
- Filter by namespace when possible
- Limit tag combinations

## Search Use Cases

### Find All Cache Keys

- Query: `cache`
- Tags: (empty)
- View all cache-related keys across namespaces

### Find Production Keys Only

- Query: (empty)
- Tags: `production`
- See all production-tagged keys

### Find User Sessions

- Query: `session`
- Namespace: `user-sessions`
- Tags: `active`

### Find Expired Configurations

- Query: `config`
- Tags: `deprecated`
- Identify old configs to clean up

## Best Practices

### Tag for Searchability

Add meaningful tags to keys:
- Environment: `production`, `staging`, `development`
- Type: `cache`, `session`, `config`, `user-data`
- Version: `v1`, `v2`, `v3`
- Status: `active`, `archived`, `deprecated`

### Consistent Naming

Use consistent key naming patterns:
- `user:ID` for user data
- `cache:TYPE:ID` for cache
- `config:NAME` for configuration

Makes searching easier and more predictable.

### Index Regularly

If you create keys via API/CLI:
- Run sync-keys periodically
- Or add metadata via API to auto-index

## Troubleshooting

### No Search Results

**Causes:**
1. Keys not indexed in D1
2. Typo in search term
3. Wrong namespace selected
4. Tags don't match exactly

**Solutions:**
1. Run sync-keys endpoint
2. Check spelling
3. Try "All Namespaces"
4. Verify tag names

### Slow Search

**Causes:**
- Large number of keys
- Complex metadata
- No namespace filter

**Solutions:**
- Add namespace filter
- Use more specific search terms
- Search by tags instead of content

### Keys Missing After Update

**Cause:** D1 database issue

**Solution:** Re-sync namespace with sync-keys endpoint

## API Reference

### Search Endpoint

```bash
GET /api/search?query=KEY_PATTERN&namespaceId=NS_ID&tags=TAG1,TAG2
```

**Parameters:**
- `query` (optional) - Key name pattern
- `namespaceId` (optional) - Filter to namespace
- `tags` (optional) - Comma-separated tags (all must match)

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "namespace_id": "...",
      "key_name": "user:123",
      "custom_metadata": {...},
      "tags": ["production", "active"]
    }
  ]
}
```

### Sync Keys Endpoint

```bash
POST /api/admin/sync-keys/:namespaceId
```

**Response:**
```json
{
  "success": true,
  "data": {
    "total_keys": 1000,
    "synced": 1000
  }
}
```

## Next Steps

- **[[Metadata and Tags]]** - Add searchable metadata
- **[[Key Operations]]** - Managing individual keys
- **[[User Guide]]** - Complete usage guide
- **[[API Reference]]** - Full API documentation

