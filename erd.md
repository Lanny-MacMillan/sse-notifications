# SSE Notifications: Database ERD

Source: `prisma/schema.prisma` (MySQL, shared with Next Holiday).
Paste the Mermaid block into mermaid.live, or the DBML block into dbdiagram.io.

## Mermaid

```mermaid
erDiagram
    users ||--o{ notifications : "receives (user_id)"
    users |o--o{ notifications : "sends (from_user_id)"
    users ||--o{ holidays : "owns (user_id)"
    holidays |o--o{ notifications : "about (holiday_id)"

    users {
        string id PK "cuid"
        string auth0_sub UK
        string email UK "nullable"
        string name "nullable"
        string picture "nullable"
        enum subscription_plan "free | plus"
        datetime subscription_start_date "nullable"
        datetime subscription_end_date "nullable"
        datetime created_at
        datetime updated_at
    }

    notifications {
        string id PK "cuid"
        string user_id FK "ON DELETE CASCADE"
        string type
        string title
        string message "nullable"
        string entity_type "nullable"
        string entity_id "nullable"
        string holiday_id FK "nullable, ON DELETE SET NULL"
        string from_user_id FK "nullable, ON DELETE SET NULL"
        boolean is_read "default false"
        boolean is_dismissed "default false"
        datetime created_at
    }

    holidays {
        string id PK "cuid"
        string name
        string holiday_type
        datetime date
        text description "nullable"
        string user_id FK "ON DELETE CASCADE"
        boolean is_recurring "default false"
        datetime created_at
        datetime updated_at
    }
```

## DBML (dbdiagram.io)

```dbml
Enum subscription_plan {
  free
  plus
}

Table users {
  id varchar [pk, note: 'cuid']
  auth0_sub varchar [unique, not null]
  email varchar [unique]
  name varchar
  picture varchar
  subscription_plan subscription_plan [not null, default: 'free']
  subscription_start_date datetime
  subscription_end_date datetime
  created_at datetime [not null, default: `now()`]
  updated_at datetime [not null]
}

Table notifications {
  id varchar [pk, note: 'cuid']
  user_id varchar [not null]
  type varchar [not null]
  title varchar [not null]
  message varchar
  entity_type varchar
  entity_id varchar
  holiday_id varchar
  from_user_id varchar
  is_read boolean [not null, default: false]
  is_dismissed boolean [not null, default: false]
  created_at datetime [not null, default: `now()`]

  indexes {
    user_id
    is_read
    is_dismissed
    created_at
  }
}

Table holidays {
  id varchar [pk, note: 'cuid']
  name varchar [not null]
  holiday_type varchar [not null]
  date datetime [not null]
  description text
  user_id varchar [not null]
  is_recurring boolean [not null, default: false]
  created_at datetime [not null, default: `now()`]
  updated_at datetime [not null]

  indexes {
    user_id
    date
    holiday_type
  }
}

Ref: notifications.user_id > users.id [delete: cascade]
Ref: notifications.from_user_id > users.id [delete: set null]
Ref: notifications.holiday_id > holidays.id [delete: set null]
Ref: holidays.user_id > users.id [delete: cascade]
```

## Tables

### users
| Column | Type | Constraints |
|---|---|---|
| id | varchar | PK (cuid) |
| auth0_sub | varchar | unique, not null |
| email | varchar | unique, nullable |
| name | varchar | nullable |
| picture | varchar | nullable |
| subscription_plan | enum(free, plus) | default `free` |
| subscription_start_date | datetime | nullable |
| subscription_end_date | datetime | nullable |
| created_at | datetime | default now() |
| updated_at | datetime | auto-updated |

### notifications
| Column | Type | Constraints |
|---|---|---|
| id | varchar | PK (cuid) |
| user_id | varchar | FK → users.id, cascade delete, indexed |
| type | varchar | not null |
| title | varchar | not null |
| message | varchar | nullable |
| entity_type | varchar | nullable |
| entity_id | varchar | nullable |
| holiday_id | varchar | FK → holidays.id, set null on delete |
| from_user_id | varchar | FK → users.id, set null on delete |
| is_read | boolean | default false, indexed |
| is_dismissed | boolean | default false, indexed |
| created_at | datetime | default now(), indexed |

### holidays
| Column | Type | Constraints |
|---|---|---|
| id | varchar | PK (cuid) |
| name | varchar | not null |
| holiday_type | varchar | not null, indexed |
| date | datetime | not null, indexed |
| description | text | nullable |
| user_id | varchar | FK → users.id, cascade delete, indexed |
| is_recurring | boolean | default false |
| created_at | datetime | default now() |
| updated_at | datetime | auto-updated |
