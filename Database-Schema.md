## `users`
| **column name**     | **data type** | **details**                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`     | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `email, unique: true`
* index on `session_token, unique: true`
* Users have many Calendars, Events

## `calendars`
| **column name**     | **data type** | **details**                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `owner_id`           | string    | not null, indexed, unique |
| `name` | string    | not null                  |
| `description` | string    |                 |
| `timezone` | string    |                 |
| `created_at`     | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `owner_id, unique: true`
* Calendars belong to a user

## `events`
| **column name**     | **data type** | **details**                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `owner_id`           | string    | not null, indexed |
| `calendar_id`           | integer    | not null, indexed |
| `name` | string    | not null                  |
| `date` | date    | not null                  |
| `time` | time    | not null                  |
| `description` | string    |                 |
| `created_at`     | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `owner_id`
* index on `calendar_id`
* events belong to an owner (user)
* events belong to a calendar

## `event_sharing`
| **column name**     | **data type** | **details**                   |
|-----------------|-----------|---------------------------|
| `event_id`           | integer    | not null, indexed |
| `owner_id`           | integer    | not null, indexed |
| `created_at`     | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `calendar_id`
* index on `event_id`
* index on `user_id`