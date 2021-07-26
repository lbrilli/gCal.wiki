## `Users`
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

## `Calendars`
| **column name**     | **data type** | **details**                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `user_id`           | string    | not null, indexed, unique |
| `name` | string    | not null                  |
| `description` | string    |                 |
| `timezone` | string    |                 |
| `created_at`     | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `user_id, unique: true`
* Calendars belong to a user

## `Events`
| **column name**     | **data type** | **details**                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `user_id`           | string    | not null, indexed |
| `calendar_id`           | integer    | not null, indexed |
| `name` | string    | not null                  |
| `date` | date    | not null                  |
| `time` | time    | not null                  |
| `description` | string    |                 |
| `created_at`     | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `user_id`
* index on `calendar_id`
* events belong to a user
* events belong to a calendar

## `Event_sharing`
| **column name**     | **data type** | **details**                   |
|-----------------|-----------|---------------------------|
| `calendar_id`           | integer    | not null, indexed |
| `event_id`           | integer    | not null, indexed |
| `user_id`           | integer    | not null, indexed |
| `created_at`     | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `calendar_id`
* index on `event_id`
* index on `user_id`