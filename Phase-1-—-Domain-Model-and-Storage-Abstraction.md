## Original Goals

- Model Pages, Templates, Blocks, Widgets, Menus, Media, and Revisions.
- Storage-agnostic layer that supports Eloquent (SQL) and MongoDB.
- Contracts and repositories: `PageRepository`, `TemplateRepository`, `BlockRepository`, `RevisionRepository`.
- SQL migrations for the default driver. MongoDB schema guidance and installer.
- Polymorphic Block and WidgetInstance structure that stores widget config JSON.
- Value objects for `Slug`, `RoutePath`, `SEO`, `PublishState`, `CacheKey`.
- Swap `LPB_DATABASE_DRIVER=sql|mongo` in `.env` to run the same feature tests.

---

## What Was Built

The implementation established a working skeleton across two drivers. The core ideas are sound: a shared `BaseRepository` absorbing CRUD so both SQL and MongoDB concrete classes start lean, a config-driven driver switch, SQLite-safe migrations with dual DDL paths, and embedded documents on MongoDB vs. relational joins on SQL. Tests cover the happy path for `PageRepository` on both drivers.

### Domain coverage

| Entity        | Contract | SQL model + migration | Mongo model | Repository |
|---------------|----------|-----------------------|-------------|------------|
| Page          | partial  | yes (bugs — see §1)   | yes         | yes        |
| Template      | —        | —                     | —           | —          |
| Block         | —        | —                     | —           | —          |
| Menu          | —        | —                     | —           | —          |
| Media         | —        | —                     | —           | —          |
| Revision      | —        | —                     | —           | —          |
| GlobalSetting | —        | yes                   | yes (stub)  | —          |

Value objects (`Slug`, `RoutePath`, `SEO`, `PublishState`, `CacheKey`) are absent entirely.
Status is a raw string, slug is a plain column, and SEO is flat key/value rows with no structure.

The acceptance scenario — create page → attach template → add blocks → publish → unpublish through the repository API — cannot be satisfied because Template and Block do not exist.

---

## Section 1 — Bugs to Fix First

These must be resolved before any new Phase 1 work begins.

### 1.1 `PageMetatag` class does not exist
`src/app/Models/Sql/Page.php:48` references `PageMetatag::class` but the actual class is `Metatag`.
The `metatags()` relationship is broken and will throw a class-not-found error at runtime.
**Fix:** rename the reference to `Metatag::class`.

### 1.2 Missing `order` column in the widgets migration
`src/app/Models/Sql/Page.php:37` orders the `widgets()` relationship by `order`, but the
`lpb_page_widgets` migration defines no such column. The query will silently fail or throw
depending on the SQL engine.
**Fix:** add an `order unsignedInteger default 0` column to the migration (both SQLite and standard DDL branches).

### 1.3 `child_id` / `parent_id` column-name split across DDL branches
The SQLite branch in the widgets migration creates column `child_id`; the standard branch creates
`parent_id`. The Eloquent model uses `child_id` exclusively, meaning all non-SQLite drivers get the
wrong column name.
**Fix:** normalise to `parent_id` in both branches and update `parent()` / `children()` on the model.

### 1.4 `down()` in widget-settings migration drops the wrong table
`up()` creates `lpb_page_widget_settings`; `down()` drops `lpb_page_widgets_settings` (extra `s`).
A rollback silently does nothing.
**Fix:** correct the table name in `down()`.

### 1.5 `ServiceProvider::resolveModelClass()` ignores the driver argument
The method signature accepts no argument but `register()` passes the driver. The body always returns
`config('laravel-page-builder.default_model', \App\Models\Page::class)` — a class that does not
exist in the package. The binding for `RepositoryInterface` is therefore broken, and
`PageRepositoryInterface` is never bound at all.
**Fix:** rewrite the ServiceProvider as described in §8.

### 1.6 Deprecated wrappers still wired in the ServiceProvider
`EloquentRepository` and `MongoRepository` carry a `@deprecated` docblock yet are the only things
the ServiceProvider binds. Either remove them and bind `Sql\PageRepository` / `Mongo\PageRepository`
directly, or drop the deprecated tag. Pick one.

### 1.7 Asymmetric API — MongoDB repository is wider than the interface
`addWidget`, `removeWidget`, `updateWidget`, `setMetatag`, `getMetatag` exist only on
`Mongo\PageRepository`. Code that type-hints `PageRepositoryInterface` cannot reach them, making the
extra methods unreachable through the abstraction.
**Fix:** promote them to `PageRepositoryInterface` (or a dedicated mutable sub-interface) and
implement them in `Sql\PageRepository` using the existing `PageWidget` and `Metatag` models.

---

## Section 2 — Value Objects

Namespace: `Andmarruda\Lpb\ValueObjects`.
Each VO is a `final readonly` class with a named constructor and `__toString()`.
Validation fires at construction time so invalid states cannot reach the database.

### `Slug`
Wraps the slug string. Validates it matches `[a-z0-9-]+`. Exposes `->value(): string`.
Used wherever a slug is set on a Page or Template rather than passing a raw string.

### `RoutePath`
Wraps a URL path. Validates leading slash and no double slashes.
Provides `->segments(): array` and `->append(string $segment): self`.

### `SEO`
A structured bag covering `title`, `description`, `og_title`, `og_description`, `og_image`,
`canonical`, `robots`. Constructed from named arguments or an array.
`->toMetatags(): array` returns a flat key→value map for the secondary tag store.
`->toJsonString(): string` serialises for the single `seo` JSON column (see §7).
Replaces the flat metatag EAV rows for primary SEO fields.

### `PublishState`
A PHP backed enum: `draft`, `published`, `archived`.
Provides:
- `->isPublishable(): bool`
- `->isVisible(): bool`
- `->transitionTo(self $next): self` — guards illegal transitions (e.g. `archived → published`
  must pass through `draft`).

### `CacheKey`
Composes a string cache key from a type (`page`, `template`, `menu`), a driver (`sql`, `mongo`),
and an identifier. Provides `->toString(): string` and `->tagged(): array` for tag-based
cache invalidation.

---

## Section 3 — Template Entity

A Template is the reusable layout skeleton that a Page is assigned to.
A Page has one Template; a Template can have many Pages.

### SQL migration `lpb_templates`
```
uuid          primary key
name          string
slug          string  unique    (written via Slug VO)
description   text    nullable
view_path     string            (Blade view filename)
is_default    boolean default false
status        enum(active, inactive)
timestamps
```

### SQL migration — alter `lpb_pages`
- Add `template_id uuid nullable` FK referencing `lpb_templates(id)` `on delete set null`.
- Remove the `theme` boolean column — subsumed by the Template association.

### SQL Model `Sql\Template`
- `HasMany` pages.
- Scopes `active()` and `default()`.
- `setDefault(): void` — sets `is_default = true` for this record and `false` for all others in a transaction.

### MongoDB
- Collection `lpb_templates` with identical fields.
- Page documents store `template_id` (string) and `template_slug` (denormalised copy) for
  query convenience without joins.

### Contract `TemplateRepositoryInterface` extends `RepositoryInterface`
```php
findBySlug(string $slug): ?array;
getActive(): array;
getDefault(): ?array;
setDefault(string|int $id): bool;
attachToPage(string|int $templateId, string|int $pageId): bool;
```

### Concrete repositories
`Sql\TemplateRepository` and `Mongo\TemplateRepository`.

---

## Section 4 — Block and WidgetInstance

The current `PageWidget` conflates two concepts. Separate them.

A **Block** is a structural layout container (row, column, grid zone) that lives inside a Page.
Blocks can be nested via an optional `parent_id` self-reference.
A **WidgetInstance** belongs to a Block and carries a widget class reference plus a JSON config blob.

Replace the EAV `lpb_page_widget_settings` table with a single `config json` column on
`lpb_widget_instances`. Drop `lpb_page_widget_settings` entirely.

### SQL migration `lpb_blocks`
```
bigint        primary key (auto-increment)
uuid          page_id     FK → lpb_pages(id) on delete cascade
bigint        parent_id   nullable self-ref FK on delete set null
string        type        e.g. row | column | custom
unsignedSmallInt order   default 0
timestamps
index: (page_id, parent_id, order)
```

### SQL migration `lpb_widget_instances`
```
bigint        primary key
bigint        block_id    FK → lpb_blocks(id) on delete cascade
string        widget      fully-qualified class name or registered alias
json/text     config      single JSON blob (text + accessor cast for SQLite)
unsignedSmallInt order   default 0
timestamps
```

Drop `lpb_page_widget_settings` in this migration's `up()`.

### SQL Models
**`Sql\Block`**
- `HasMany children` (self-referential)
- `BelongsTo parent` (self-referential)
- `BelongsTo page`
- `HasMany widgetInstances`

**`Sql\WidgetInstance`**
- `BelongsTo block`
- `getConfig(): array` — decodes JSON
- `setConfig(array $config): void` — encodes JSON

### MongoDB
Page documents gain a `blocks` array of embedded documents:
```json
{
  "type": "row",
  "order": 0,
  "parent_index": null,
  "widget_instances": [
    { "widget": "App\\Widgets\\HeroWidget", "config": {}, "order": 0 }
  ]
}
```

### Contract `BlockRepositoryInterface` extends `RepositoryInterface`
```php
getForPage(string|int $pageId): array;
addWidgetInstance(string|int $blockId, string $widget, array $config, int $order = 0): array;
updateWidgetInstance(string|int $blockId, string|int $widgetInstanceId, array $config): ?array;
removeWidgetInstance(string|int $blockId, string|int $widgetInstanceId): bool;
reorder(string|int $pageId, array $orderedBlockIds): bool;
```

---

## Section 5 — Menu Entity

### SQL migration `lpb_menus`
```
bigint    primary key
string    name
string    slug    unique
string    location   e.g. header | footer | sidebar
timestamps
```

### SQL migration `lpb_menu_items`
```
bigint            primary key
bigint            menu_id    FK → lpb_menus(id) on delete cascade
bigint            parent_id  nullable self-ref FK on delete set null
string            label
string            url
string            target     default _self
unsignedSmallInt  order      default 0
timestamps
index: (menu_id, parent_id, order)
```

### MongoDB
Single `lpb_menus` collection with embedded `items` array.
Items embed up to two levels of nesting; deeper trees flatten to `parent_index` references.
Document the chosen depth limit in the MongoDB schema guidance.

### Contract `MenuRepositoryInterface` extends `RepositoryInterface`
```php
findBySlug(string $slug): ?array;
findByLocation(string $location): ?array;
withItems(string|int $id): ?array;
addItem(string|int $menuId, array $item): array;
reorderItems(string|int $menuId, array $orderedItemIds): bool;
```

---

## Section 6 — Media Entity

Media is a record of a file already stored on a disk.
No upload logic lives here — that belongs to Phase 2 or the host application.

### SQL migration `lpb_media`
```
bigint          primary key
string          disk            filesystem driver name
string          path
string          filename
string          mime_type
unsignedBigInt  size            bytes
json/text       meta            { width, height, alt, title, focal_point } nullable
string          collection      nullable (logical grouping)
timestamps
indexes: (disk, path), (mime_type), (collection)
```

### MongoDB
Collection `lpb_media` with the same fields; `meta` is an embedded sub-document.

### Contract `MediaRepositoryInterface` extends `RepositoryInterface`
```php
findByPath(string $disk, string $path): ?array;
getByCollection(string $collection): array;
getByMimeType(string $mimeType): array;
search(string $term): array;
```

---

## Section 7 — Revision Entity

Every time a Page or Template transitions to `published`, a snapshot is written as a Revision.
Revisions are append-only and never deleted directly (pruning is a later-phase concern).

### SQL migration `lpb_revisions`
```
bigint      primary key
string      revisionable_type   e.g. Page | Template
string      revisionable_id
json/text   payload             full serialised entity state at that moment
string      status              PublishState value at time of recording
string      created_by          nullable — opaque user identifier, no hard auth coupling
timestamp   created_at          only (revisions are immutable — no updated_at)
index: (revisionable_type, revisionable_id, created_at)
```

### MongoDB
Collection `lpb_revisions`; `payload` is an embedded document, not a JSON string.

### Contract `RevisionRepositoryInterface`
Does **not** extend `RepositoryInterface` — revisions are append-only.

```php
record(string $type, string|int $id, array $payload, PublishState $state, ?string $createdBy = null): array;
getFor(string $type, string|int $id): array;
getLatestFor(string $type, string|int $id): ?array;
restore(string $type, string|int $id, string|int $revisionId): array;
```

`restore()` returns the payload of the chosen revision so the caller can re-create entity state.
It does not mutate the entity itself — the repository's own `update()` handles that.

---

## Section 8 — ServiceProvider Overhaul

Bind every repository interface to its driver-specific implementation.

```php
$driver = config('laravel-page-builder.database_driver', 'sql');

$map = [
    PageRepositoryInterface::class     => [Sql\PageRepository::class,     Mongo\PageRepository::class],
    TemplateRepositoryInterface::class => [Sql\TemplateRepository::class, Mongo\TemplateRepository::class],
    BlockRepositoryInterface::class    => [Sql\BlockRepository::class,    Mongo\BlockRepository::class],
    MenuRepositoryInterface::class     => [Sql\MenuRepository::class,     Mongo\MenuRepository::class],
    MediaRepositoryInterface::class    => [Sql\MediaRepository::class,    Mongo\MediaRepository::class],
    RevisionRepositoryInterface::class => [Sql\RevisionRepository::class, Mongo\RevisionRepository::class],
];

foreach ($map as $contract => [$sqlImpl, $mongoImpl]) {
    $this->app->bind($contract, $driver === 'mongo' ? $mongoImpl : $sqlImpl);
}
```

Remove `EloquentRepository`, `MongoRepository`, and the broken `resolveModelClass()` entirely.

---

## Section 9 — SEO Structural Change

Replace the flat metatag EAV rows for primary SEO fields with a single `seo json` column on
`lpb_pages` and `lpb_templates`. Keep `lpb_metatags` for arbitrary supplementary tags only
(social cards, verification tags, custom schema, etc.). The `SEO` value object serialises into
and out of this column.

### Migrations
- Alter `lpb_pages`: add `seo json nullable`.
- Alter `lpb_templates`: add `seo json nullable`.
- MongoDB: `seo` becomes an embedded sub-document on both Page and Template documents.

### Interface additions on `PageRepositoryInterface`
```php
setSeo(string|int $id, SEO $seo): ?array;
getSeo(string|int $id): ?SEO;
```

---

## Section 10 — MongoDB Schema Guidance

The `src/database/migrations/mongodb/.placeholder` file must become a proper
`MONGODB_SCHEMA.md` documenting:

- Collection names and purpose.
- Which fields carry a `$jsonSchema` validator at the MongoDB level.
- Recommended compound indexes per collection.
- The embedding vs. referencing decision for each relationship:
  - Blocks and WidgetInstances → embed inside Page document.
  - Menu items → embed up to two levels; deeper trees reference by `parent_index`.
  - Media and Revisions → reference by ID (separate collections, not embedded).
- An Artisan command `php artisan lpb:install-mongo` that creates collections with
  `$jsonSchema` validators and the recommended indexes in one step.

---

## Section 11 — Acceptance Test (Updated)

A shared trait drives the full lifecycle scenario identically on both drivers.
Driver-specific test classes swap only the connection and repository bindings.

```
tests/Feature/Sql/Phase1AcceptanceTest.php   uses AcceptanceScenario trait
tests/Feature/Mongo/Phase1AcceptanceTest.php  uses AcceptanceScenario trait
```

### Scenario (in order)
1. Create a Template (active, default).
2. Create a Page (draft), assign the Template.
3. Add two Blocks to the Page (one parent, one child).
4. Add a WidgetInstance to each Block with JSON config.
5. Set SEO on the Page via the `SEO` value object.
6. Publish the Page — assert `PublishState` transition succeeds, assert a Revision is recorded.
7. Retrieve the Page by slug with all relations loaded (template, blocks, widget instances, seo, metatags).
8. Unpublish the Page (transition to draft) — assert a second Revision is recorded.
9. Restore the first Revision — assert the Page state matches the original payload.

---

## Deliverables Summary

| # | Deliverable |
|---|-------------|
| 0 | Fix seven existing bugs (§1.1 – §1.7) |
| 1 | Five value objects: `Slug`, `RoutePath`, `SEO`, `PublishState`, `CacheKey` |
| 2 | Template: contract, SQL migration + model, Mongo model, Sql + Mongo repositories |
| 3 | Block + WidgetInstance: contract, SQL migrations + models (drop `lpb_page_widget_settings`), Mongo embedded structure, Sql + Mongo repositories |
| 4 | Menu + MenuItem: contract, SQL migrations + models, Mongo model, Sql + Mongo repositories |
| 5 | Media: contract, SQL migration + model, Mongo model, Sql + Mongo repositories |
| 6 | Revision: contract, SQL migration + model (append-only), Mongo model, Sql + Mongo repositories |
| 7 | SEO column on pages + templates; `setSeo` / `getSeo` on `PageRepositoryInterface` |
| 8 | ServiceProvider rewrite — bind all six interfaces per driver; remove deprecated wrappers |
| 9 | `MONGODB_SCHEMA.md` + `lpb:install-mongo` Artisan command |
| 10 | Shared acceptance test trait + driver-specific feature tests covering the full lifecycle |
