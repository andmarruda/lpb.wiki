# ADR 04: Caching Strategy Part 2 - CDN and Edge Caching

**Status**: Accepted

**Date**: 2026-01-03

**Author**: Anderson Arruda

## Context

After implementing application-level caching (see ADR 0001), we need a second layer to serve content from locations closer to users globally. CDN and edge caching reduce latency, bandwidth costs, and origin server load by distributing content across edge locations worldwide.

This ADR focuses exclusively on CDN/edge caching without HTTP cache headers, which have proven problematic in practice.

## Decision

Implement CDN and edge caching with two distinct strategies:

### Strategy 1: Static Asset Caching (Images, CSS, JS)

**Scope**: Cache static files only
- Images (jpg, png, webp, svg, gif)
- Stylesheets (css)
- JavaScript bundles (js)
- Fonts (woff, woff2, ttf)
- Other static assets

**Configuration**:
- Cache TTL: 1 year for versioned assets (with hash in filename)
- Cache TTL: 1 day for non-versioned assets
- Origin: Application server or S3/storage bucket
- Purge: Via CDN API when assets updated
- Compression: Brotli and Gzip enabled

**Benefits**:
- Minimal complexity
- Safe (static assets rarely change)
- Significant bandwidth savings
- Faster asset delivery globally

### Strategy 2: Full Page Caching (HTML)

**Scope**: Cache rendered HTML pages at edge
- Public pages (no authentication)
- Blog posts, landing pages, marketing pages
- LPB rendered pages

**Configuration**:
- Cache TTL: Configurable per page (default: 1 hour)
- Bypass cache for:
  - Authenticated users (via cookie detection)
  - Admin routes
  - API endpoints with dynamic data
- Purge: Via CDN API on content updates
- Cache key: Include query parameters for A/B testing variants

**Benefits**:
- Near-instant page loads globally
- Massive reduction in origin requests
- Better SEO (faster TTFB)
- Protection against traffic spikes

### Supported CDN Providers

Compatible with major CDN providers:
- **CloudFlare**: Workers for edge logic, API purge
- **Fastly**: VCL for advanced caching rules
- **AWS CloudFront**: Lambda@Edge for customization
- **Cloudinary**: For image optimization and delivery
- **BunnyCDN**: Cost-effective alternative

### Purge Strategy

**Automatic Purge Events**:
- Page updated/deleted → Purge page URL
- Block updated → Purge all pages using that block
- Global settings changed → Purge all pages
- Assets deployed → Purge asset URLs

**Manual Purge**:
- Artisan command: `php artisan lpb:cache:purge-cdn {url}`
- Admin panel button for emergency purge
- Tag-based purge (CloudFlare, Fastly)

### No HTTP Cache Headers

**Decision**: Do NOT use HTTP cache headers (ETag, Last-Modified, Cache-Control for browser caching)

**Rationale**:
- HTTP cache consistently causes issues in production
- Browser caching conflicts with dynamic content
- Difficult to debug stale content issues
- CDN caching is sufficient for performance
- Application cache + CDN provides enough speed

**Alternative**: Rely on CDN to manage caching without browser-level HTTP cache headers

## Consequences

**Positive**:
- Global content delivery with low latency
- Reduced origin server load by 80-90%
- Protection against traffic surges
- Better user experience worldwide
- Flexibility to cache assets-only or full pages
- No HTTP cache headaches

**Negative**:
- CDN costs (though often offset by bandwidth savings)
- Purge propagation delay (typically 30-60 seconds)
- Complexity in cache invalidation
- Potential for stale content if purge fails
- Additional monitoring required

**Mitigation**:
- Monitor CDN cache hit rates and purge success
- Implement retry logic for failed purges
- Use shorter TTLs for frequently updated content
- Provide admin override to force CDN bypass
- Set up alerts for CDN errors
- Implement stale-while-revalidate pattern where supported

## Implementation Notes

**Phase 1**: Start with static asset caching
- Low risk, high reward
- Immediate performance improvement
- Easy rollback if issues

**Phase 2**: Add full page caching selectively
- Start with landing pages and blogs
- Monitor cache hit rates
- Gradually expand to LPB pages
- Keep admin/auth routes uncached

**Integration with ADR 0001**:
- CDN sits in front of application cache
- CDN cache miss → hits application cache (Redis)
- Application cache miss → hits database
- Three-tier architecture: CDN → Redis → Database
