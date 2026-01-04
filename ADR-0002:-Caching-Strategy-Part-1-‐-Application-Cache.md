# ADR 0002: Caching Strategy Part 1 - Application Cache

**Status**: Accepted

**Date**: 2026-01-02

**Author**: Anderson Arruda

## Context

Laravel Page Builder requires optimal performance for page rendering in production environments. Pages are read-heavy and rarely change, making them ideal for aggressive caching. Without caching, database queries and rendering overhead impact response times significantly.

This ADR covers the first layer of caching: application-level cache using Redis or Laravel's built-in cache system. For CDN and edge caching strategy, see ADR 0004.

## Decision

Implement application-level caching with two options:

### Option 1: Redis Cache (Recommended for Production)
- Cache rendered pages with Laravel's cache facade using Redis driver
- Store for 1 hour with tag-based invalidation
- Invalidate on page updates/deletes
- Key format: `lpb:page:{slug}:rendered`
- Cache configuration blocks, components, and query results

### Option 2: Laravel File/Database Cache (Development/Small Sites)
- Use Laravel's file or database cache driver
- Same invalidation strategy as Redis
- Suitable for development or low-traffic sites
- No additional infrastructure required

**Redis Benefits**:
- Fast in-memory storage (sub-millisecond reads)
- Tag support for selective invalidation
- Atomic operations for concurrent requests
- Persistence for cache warmth across deploys
- Horizontal scaling capability

**Cache Strategy**:
- **Rendered Pages**: Full HTML output cached after first render
- **Blocks Data**: Individual block data cached separately
- **Database Queries**: Query results cached with relationships
- **Tag-based Invalidation**: Use tags like `lpb:page:{id}`, `lpb:block:{id}`

## Consequences

**Positive**:
- Sub-10ms response times for cached pages
- Reduced database load by 95%+
- Tag-based invalidation prevents stale content
- Graceful degradation if Redis unavailable (fallback to database)
- Flexible: can use file/database cache without Redis

**Negative**:
- Redis infrastructure dependency (for production)
- Cache invalidation complexity
- Additional monitoring required
- Potential cache stampede on cold starts

**Mitigation**:
- Implement cache locks to prevent stampede
- Monitor cache hit rates and invalidation patterns
- Fallback to database if cache unavailable
- Warm cache on deployment
- Use Laravel's cache:prune for file/database drivers
