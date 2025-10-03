# Phase 0. Foundations and scope

Goals

* Define the public vision, licenses, and contribution model.
* Set baseline architecture decisions that keep SQL and document DB interchangeable.

Deliverables

* Repos created: laravel-page-builder (core), page-builder-ui (npm package), example-app.
* License and governance docs. Suggest MIT for npm and AGPL or MIT for Laravel core.
* ADRs for storage abstraction, caching strategy, frontend stack, and rendering pipeline.
* Minimal Laravel 12 skeleton with PHP 8.3, PHPUnit tests, Docker dev setup, CI on GitHub Actions.

Acceptance

* `composer test` and `phpstan` level set pass on a clean install.
* `make up` brings a working example app locally.

# Phase 1. Domain model and storage abstraction

Goals

* Model Pages, Templates, Blocks, Widgets, Menus, Media, and Revisions.
* Storage-agnostic layer that supports Eloquent (SQL) and MongoDB.

Deliverables

* Contracts and repositories: `PageRepository`, `TemplateRepository`, `BlockRepository`, `RevisionRepository`.
* SQL migrations for the default driver. MongoDB schema guidance and installer.
* Polymorphic `Block` and `WidgetInstance` structure that stores widget config JSON.
* Value objects for `Slug`, `RoutePath`, `SEO`, `PublishState`, `CacheKey`.

Acceptance

* Swap `PAGE_BUILDER_DRIVER=sql|mongo` in `.env` to run the same feature tests.
* Create page, attach template, add blocks, publish, unpublish through repository API.

# Phase 2. Caching and invalidation

Goals

* Automatic cache for full page HTML and fragment caches for blocks.
* Zero manual steps for authors. Cache clears on relevant writes.

Deliverables

* `PageCacheManager` with rules: clear on publish, unpublish, template change, widget config change, and media update.
* Config flags: `pagebuilder.cache.enabled` and per-route TTL.
* HTTP cache headers integration and ETag support.
* Artisan tasks: warm, clear by key, clear by route, clear all.

Acceptance

* Changing any content invalidates only the affected entries.
* Cache hit ratio visible in Laravel Telescope or a small metrics panel.

# Phase 3. Template engine and layout system

Goals

* Build once, reuse everywhere. Pages inherit a master template, slots, and regions.

Deliverables

* Blade based Template with named regions. Example: header, sidebar, main, footer.
* Fallback system for missing regions.
* Template preview mode in the editor.
* Safe template variables with a whitelist to avoid arbitrary code execution.

Acceptance

* Create two templates and switch a page between them with no content loss.
* Unit test for region inheritance and fallback.

# Phase 4. Widget library and SDK

Goals

* Ship common widgets and make it easy to create new ones.

Deliverables

* Core widgets: RichText, Image, Video, Button, Hero, Grid, CardList, FAQ, Form, Menu, HTML embed.
* Widget schema definition with JSON Schema for config validation.
* Server side render function and optional client side hydrate function.
* Developer SDK to register widgets dynamically from packages.

Acceptance

* Widget dev adds a new widget via package and it appears in the editor with form fields and live preview.
* Validation errors are shown before save and before publish.

# Phase 5. Drag and drop editor as a separate npm package

Goals

* Framework agnostic UI library that others can embed. Provide React and Vue bindings.

Deliverables

* `page-builder-ui` core with:

  * Canvas, Region, Block, Selection, Inspector, Keyboard shortcuts, Undo and redo, Clipboard.
  * Grid and alignment guides. Intersection based placement. Snap thresholds with configurable hysteresis.
  * Accessibility first drag with mouse and keyboard.
* React adapter and Vue adapter packages.
* Design tokens and minimal theme.

Acceptance

* Can reorder blocks, nest blocks, resize columns, and edit widget props with instant preview.
* Works inside the Laravel example via Inertia or Livewire bridge.

# Phase 6. Rendering pipeline and SSR

Goals

* Deterministic server side rendering with optional hydration.

Deliverables

* Render passes:

  1. Compose page tree from template regions and blocks.
  2. Resolve widget data.
  3. Blade render to HTML with content security policy hooks.
  4. Optional client hydration for interactive widgets only.
* Fragment caching at block level with cache keys derived from inputs.

Acceptance

* Full SSR HTML returned for any published page with no client JS required for static widgets.
* Interactive widgets hydrate without layout shift.

# Phase 7. Versioning, revisions, and publishing workflow

Goals

* Safe editing without breaking live pages. Rollbacks and scheduled publishing.

Deliverables

* Draft and Published states per page. Revisions table with diffs for blocks and metadata.
* Scheduled publish and unpublish with queue jobs.
* Compare revisions screen and rollback button.

Acceptance

* Author edits a long page safely in draft, previews it, schedules publish, and can roll back with a single click.

# Phase 8. Routing, SEO, and multi language

Goals

* First class routing and SEO controls.

Deliverables

* Route manager supporting custom slugs, nested paths, redirects, and 404 handling.
* SEO fields: title, description, canonical, robots, open graph, twitter cards, sitemap integration.
* Multi language support with localized slugs and per-locale content.

Acceptance

* Sitemaps update on publish and unpublish.
* Localized routes resolve correctly and return the right language content.

# Phase 9. Auth, permissions, and multi tenant

Goals

* Secure editing with clear roles. Ready for agency use.

Deliverables

* Roles: Admin, Editor, Author, Reviewer, Viewer. Policies per entity and per tenant.
* Optional tenancy key that scopes pages, media, and templates.
* Audit trail of edits and publishes.

Acceptance

* User with Author can edit drafts but cannot publish. Reviewer can approve. Admin can do everything.
* Tenant isolation test passes.

# Phase 10. Media and form integrations

Goals

* Smooth media handling and simple forms.

Deliverables

* Media library with image resize, WebP conversion, focal point, lazy load, CDN URL signer.
* Form widget that integrates with Laravel validation and queues submissions. Webhooks and email notifications.

Acceptance

* Upload images once, reuse across pages with automatic responsive sources.
* Form submissions visible in the admin and exportable as CSV.

# Phase 11. DX, testing, and CI

Goals

* Make it pleasant to develop and safe to ship.

Deliverables

* Pest test suite with unit, feature, browser tests using Laravel Dusk or Playwright on the example app.
* Static analysis with PHPStan and Psalm where useful.
* Frontend unit tests with Vitest and basic E2E with Playwright.
* GitHub Actions: lint, test, build npm packages, build Docker image, publish tags.

Acceptance

* All checks green on PR. Release tags publish to Packagist and npm automatically.

# Phase 12. Docs, demos, and marketing

Goals

* Clear docs and a polished demo to strengthen your profile.

Deliverables

* Cookbook style docs: quick start, storage driver swap, write a widget, write a template, deploy to production, caching guide, SEO checklist.
* Live demo with read only public preview and a separate admin sandbox.
* A recorded overview video and short clips focusing on cache automation, template inheritance, and the drag and drop system.

Acceptance

* New users can set up the example app and build a page in a few minutes following docs.
* At least one demo template and a demo site shipped in the repo.

# Phase 13. Community and roadmap

Goals

* Encourage contributions and guide future work.

Deliverables

* Issue templates, discussion board, labels for good first issue.
* Public roadmap with upcoming widgets, block level AB tests, content search, and page insights.
* Security policy and responsible disclosure.

Acceptance

* First external contributor can open a PR and run tests easily.
* Roadmap visible in the repo and kept in sync with milestones.

---

## Key technical decisions and patterns

Storage driver interface

* `PAGE_BUILDER_DRIVER=sql|mongo`.
* Repositories hide persistence details. Eloquent for SQL. MongoDB driver using jenssegers/laravel-mongodb or native client in a clean adapter.
* Serialization format for a page tree is the same for both drivers to simplify exports and revisions.

Cache strategy

* Full page cache key example: `pb:page:{tenant}:{locale}:{route}:{rev}`.
* Block fragment key example: `pb:block:{blockId}:{hash(config)}:{locale}`.
* Invalidate on repository events using domain events: `PagePublished`, `PageUpdated`, `TemplateUpdated`, `WidgetUpdated`, `MediaUpdated`.

Drag and drop intersections and snapping

* Use bounding box intersection ratio to decide placement. Maintain an insertion cursor that snaps when overlap passes a threshold. Keep hysteresis so the cursor does not flicker when moving near boundaries.
* Provide grid snapping with configurable unit and optional smart guides that align with siblings or template columns.

Security

* Strict allow list for Blade includes in templates.
* Escape untrusted HTML or run through a sanitizer when using embeds.
* CSRF and permission checks on all editor routes. Content Security Policy for front end.

DX and extensibility

* Widget SDK exports TypeScript types: `WidgetDefinition`, `WidgetRender`, `WidgetInspector`.
* Server side API exposes `registerWidget` and `resolveWidget` through a service provider.
