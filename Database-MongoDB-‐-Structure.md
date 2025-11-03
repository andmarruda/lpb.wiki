**MongoDB `pages` Collection Validator Ready**

The new MongoDB validator schema for the `pages` collection is ready for the version 0.0.1.
It ensures structural consistency, proper typing, and a clean hierarchical data model that reflects our full page composition, including metadata and nested widget trees.

This schema validates:

* Core page fields such as `_id`, `title`, `slug`, `status`, and `theme`
* Optional design fields (`extra_css`, `extra_js`)
* `metatags` as embedded documents with strict validation for `name`, `property`, and `content`
* `widgets` as recursive objects supporting nested child widgets and structured `settings`
* An optional `widget_index` array for optimized querying by widget type

By enforcing this validator, we ensure that every document inserted or updated follows the intended structure, preventing data drift and maintaining a predictable JSON schema across all environments.

Below is the validator definition currently in use:

```js
db.createCollection("pages", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["_id", "title", "slug", "status", "theme", "widgets", "created_at", "updated_at"],
      additionalProperties: false,
      properties: {
        _id: { bsonType: "string" },
        title: { bsonType: "string" },
        slug: { bsonType: "string" },
        status: { enum: ["draft", "published", "archived"] },
        theme: { bsonType: "bool" },
        extra_css: { bsonType: ["string", "null"] },
        extra_js: { bsonType: ["string", "null"] },
        created_at: { bsonType: "date" },
        updated_at: { bsonType: "date" },
        metatags: {
          bsonType: "array",
          items: {
            bsonType: "object",
            required: ["_id", "content", "created_at", "updated_at"],
            additionalProperties: false,
            properties: {
              _id: { bsonType: "int" },
              name: { bsonType: ["string", "null"] },
              property: { bsonType: ["string", "null"] },
              content: { bsonType: "string" },
              created_at: { bsonType: "date" },
              updated_at: { bsonType: "date" }
            }
          }
        },
        widgets: {
          bsonType: "array",
          items: {
            bsonType: "object",
            required: ["_id", "position_x", "position_y", "widget", "settings", "children", "created_at", "updated_at"],
            additionalProperties: false,
            properties: {
              _id: { bsonType: "int" },
              position_x: { bsonType: "int" },
              position_y: { bsonType: "int" },
              widget: { bsonType: "string" },
              settings: { bsonType: "object" },
              children: {
                bsonType: "array",
                items: {
                  bsonType: "object",
                  required: ["_id", "position_x", "position_y", "widget", "settings", "children", "created_at", "updated_at"],
                  additionalProperties: false,
                  properties: {
                    _id: { bsonType: "int" },
                    position_x: { bsonType: "int" },
                    position_y: { bsonType: "int" },
                    widget: { bsonType: "string" },
                    settings: { bsonType: "object" },
                    children: { bsonType: "array" },
                    created_at: { bsonType: "date" },
                    updated_at: { bsonType: "date" }
                  }
                }
              },
              created_at: { bsonType: "date" },
              updated_at: { bsonType: "date" }
            }
          }
        },
        widget_index: {
          bsonType: ["array"],
          items: { bsonType: "string" }
        }
      }
    }
  }
})
```

This schema lays the foundation for scalable and predictable content management inside MongoDB, perfectly aligned with our document-based page builder model.