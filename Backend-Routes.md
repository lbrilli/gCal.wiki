# HTML
---
+ `GET /` `StaticPagesController#root`
---
# API Endpoints(Backend)
---
### `users`
+ `GET /api/users` - returns the user information for the user search feature for sharing calendars / events
+ `POST /api/users` - sign up

### `sessions`
+ `POST /api/session` - sign in
+ `DELETE /api/session` - sign out

### `calendars`
+ `GET /api/calendars` - returns relevant calendars (filtered by `data`/`params`)
+ `GET /api/calendars/:id` - returns calendar
+ `POST /api/calendars` - creates a calendar
+ `PATCH /api/calendars/:id` - edit a calendar
+ `DELETE /api/calendars/:id` - remove a calendar

### `events`
+ `GET /api/events` - returns relevant events (filtered by `data`/`params`)
+ `GET /api/events/:id` - returns event
+ `POST /api/events` - creates an event
+ `PATCH /api/events/:id` - edit an event
+ `DELETE /api/events/:id` - remove an event

### `events_sharing`
+ `POST /api/events/event_id/attendees` - add an attendee to an event
+ `DELETE /api/events/event_id/attendees` - remove an attendee from an event