<img width="1043" height="734" alt="image" src="https://github.com/user-attachments/assets/6e09e754-e4ee-4086-9360-73d4028b749a" />

dbdiagram.io

// =====================================================
// ENUMS
// =====================================================

Enum status_type {
  draft
  published
  archived
}

// =====================================================
// TABELAS
// =====================================================

Table lpb_global_settings {
  id         integer [pk]
  key        string  [unique]
  value      text
  created_at timestamp
  updated_at timestamp
}

Table lpb_pages {
  id         uuid    [pk]
  title      string
  extra_css  text
  extra_js   text
  slug       string  [unique]
  status     status_type
  theme      bool
  created_at timestamp
  updated_at timestamp

  indexes {
    (slug) [unique, name: "uq_pages_slug"]
  }
}

Table lpb_metatags {
  id          integer [pk]
  name        string
  content     text
  property    string
  lpb_page_id uuid
  created_at  timestamp
  updated_at  timestamp

  // dbdiagram não suporta CHECK diretamente. Mantido como nota.
  Note: 'CHECK ((name IS NOT NULL) <> (property IS NOT NULL))'

  indexes {
    (lpb_page_id, name)     [unique, name: "uq_page_name"]
    (lpb_page_id, property) [unique, name: "uq_page_property"]
    (lpb_page_id)           [name: "idx_metatags_page"]
  }
}

Table lpb_page_widgets {
  id           integer [pk]
  position_x   integer
  position_y   integer
  child_id     integer
  widget       string
  lpb_page_id  uuid
  created_at   timestamp
  updated_at   timestamp

  // dbdiagram não suporta CHECK diretamente. Mantido como nota.
  Note: 'CHECK (position_x >= 0) AND CHECK (position_y >= 0)'

  indexes {
    (child_id) [name: "idx_widgets_child"]
  }
}

Table lpb_page_widgets_settings {
  id                  integer [pk]
  key                 string
  value               text
  lpb_page_widget_id  integer
  created_at          timestamp
  updated_at          timestamp

  indexes {
    (lpb_page_widget_id, key) [unique, name: "uq_widget_setting"]
    (lpb_page_widget_id)      [name: "idx_widget_setting_widget"]
  }
}

// =====================================================
// RELACIONAMENTOS
// =====================================================

// lpb_metatags.lpb_page_id -> lpb_pages.id (on delete cascade)
Ref: lpb_metatags.lpb_page_id > lpb_pages.id [delete: cascade]

// lpb_page_widgets.lpb_page_id -> lpb_pages.id (on delete cascade)
Ref: lpb_page_widgets.lpb_page_id > lpb_pages.id [delete: cascade]

// self reference em lpb_page_widgets.child_id -> lpb_page_widgets.id (on delete set null)
Ref: lpb_page_widgets.child_id > lpb_page_widgets.id [delete: set null]

// lpb_page_widgets_settings.lpb_page_widget_id -> lpb_page_widgets.id (on delete cascade)
Ref: lpb_page_widgets_settings.lpb_page_widget_id > lpb_page_widgets.id [delete: cascade]

