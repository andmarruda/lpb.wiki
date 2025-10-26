<img width="1043" height="734" alt="image" src="https://github.com/user-attachments/assets/6e09e754-e4ee-4086-9360-73d4028b749a" />

dbdiagram.io

Table lpb_global_settings {
  id integer [pk]
  key string [unique]
  value text
  created_at timestamp
  updated_at timestamp
}

ENUM status_type {
  draft
  published
  archived
}

Table lpb_pages {
  id uuid [pk]
  title string
  extra_css text
  extra_js text
  slug string [unique]
  status status_type
  theme bool
  created_at timestamp
  updated_at timestamp

  indexes {
    (slug) [unique, name: "uq_pages_slug"]
  }
}

Table lpb_metatags {
  id integer [pk]
  name string
  content text
  property string
  lpb_page_id uuid [ref: > lpb_pages.id] // aplicar no SQL: ON DELETE CASCADE
  created_at timestamp
  updated_at timestamp

  // aplicar no SQL: CHECK ((name IS NOT NULL) <> (property IS NOT NULL))

  indexes {
    (lpb_page_id, name) [unique, name: "uq_page_name"]
    (lpb_page_id, property) [unique, name: "uq_page_property"]
    (lpb_page_id) [name: "idx_metatags_page"]
  }
}

Table lpb_page_widgets {
  id integer [pk]
  position_x integer
  position_y integer
  child_id integer [ref: > lpb_page_widgets.id] // avaliar no SQL: ON DELETE SET NULL para evitar cascatas cíclicas
  widget string
  lpb_page_id uuid [ref: > lpb_pages.id]
  created_at timestamp
  updated_at timestamp

  // aplicar no SQL:
  // CHECK (position_x >= 0)
  // CHECK (position_y >= 0)

  indexes {
    (child_id) [name: "idx_widgets_child"]
  }
}

Table lpb_page_widgets_settings {
  id integer [pk]
  key string
  value text
  lpb_page_widget_id integer [ref: > lpb_page_widgets.id] // aplicar no SQL: ON DELETE CASCADE
  created_at timestamp
  updated_at timestamp

  indexes {
    (lpb_page_widget_id, key) [unique, name: "uq_widget_setting"]
    (lpb_page_widget_id) [name: "idx_widget_setting_widget"]
  }
}
