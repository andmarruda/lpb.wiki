# ADR 03: Page Rendering Pipeline

**Status**: Accepted

**Date**: 2026-01-02

**Author**: Anderson Arruda

## Context

Pages must render efficiently with widgets, metatags, and dynamic content. The pipeline needs to support both SQL and MongoDB data sources, handle widget dependencies, and integrate with the caching layer while allowing customization.

## Decision

**Rendering Flow**:

```
Request → Cache Check → Repository Load → Widget Resolution → Blade Render → Cache Store → Response
```

**Pipeline Stages**:

1. **Cache Lookup**
   - Check Redis for `lpb:page:{slug}:rendered`
   - Return cached HTML if valid
   - Skip to stage 5 on cache hit

2. **Data Loading**
   - Repository pattern loads page + relationships
   - SQL: Eager load widgets, metatags (2-3 queries)
   - MongoDB: Single query (embedded documents)

3. **Widget Resolution**
   - Order widgets by position_x, position_y
   - Load widget Blade templates from registry
   - Resolve widget settings into props
   - Handle missing/disabled widgets gracefully

4. **Blade Compilation**
   - Master template: `lpb::layouts.page`
   - Inject metatags into `<head>`
   - Render widgets in order with `@include`
   - Apply theme settings (colors, fonts)

5. **Cache Storage**
   - Store rendered HTML in Redis
   - Tag with `lpb:pages`, `lpb:page:{id}`
   - Set TTL (1 hour default)
   - Add Last-Modified header

6. **Response**
   - Return HTML with cache headers
   - Set ETag for conditional requests

**Widget System**:
- Blade components in `resources/views/widgets/`
- Widget config in `config/lpb-widgets.php`
- Props validated via schemas
- Fallback rendering for errors

## Consequences

**Positive**:
- Predictable, testable pipeline
- Separation of concerns (load → transform → render)
- Cache integration at optimal point
- Widget system extensible via config
- Support for both database drivers
- Error isolation per widget

**Negative**:
- Blade rendering cannot run in queue (needs request context)
- Widget failures can break pages without fallbacks
- Cache invalidation requires tagging discipline
- Difficult to debug cached responses

**Mitigation**:
- Log widget rendering errors
- Implement widget fallback UI
- Add debug mode that bypasses cache
- Use Laravel Telescope for pipeline visibility
- Widget registry validation on boot

**Performance**:
- Cold: 50-100ms (DB + Blade compile)
- Warm (Blade cached): 20-40ms
- Hot (Redis cached): <10ms
