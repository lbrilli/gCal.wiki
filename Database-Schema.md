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
* users have many calendars
* users have many events through calendars

## `calendars`
| **column name**     | **data type** | **details**                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `owner_id`           | integer    | not null, indexed, unique |
| `name` | string    | not null                  |
| `timezone` | string    |                 |
| `created_at`     | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `owner_id, unique: true`
* calendars belong to a user
* calendars have many events

## `events`
| **column name**     | **data type** | **details**                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `owner_id`           | integer    | not null, indexed |
| `calendar_id`           | integer    | not null, indexed |
| `name` | string    | not null                  |
| `date` | date    | not null                  |
| `time` | time    | not null                  |
| `created_at`     | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `owner_id`
* index on `calendar_id`
* events belong to a calendar
* events have many attendees (users) through a calendar
* events belong to an owner (user) through a calendar

## `event_sharings`
| **column name**     | **data type** | **details**                   |
|-----------------|-----------|---------------------------|
| `event_id`           | integer    | not null, indexed |
| `user_id`           | integer    | not null, indexed |
| `created_at`     | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `event_id`
* index on `user_id`