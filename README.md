# EventHive — Event Booking Database

> PostgreSQL database design and reporting queries for an event organizer.

## Project overview

EventHive stores users, events, and ticket bookings. It supports event organization, multi-ticket reservations, cancellations, booking history, availability checks, and sales reports.

## Design considerations

- The database has three tables: `users`, `events`, and `bookings`.
- One user can organize many events. Each event has one organizer.
- One user can make many bookings, and one event can receive many bookings. `bookings` models the many-to-many attendance relationship.
- Roles and booking statuses use `CHECK` constraints.
- Event capacity must be positive. Available seats stay within capacity.
- Booking totals are stored as a price snapshot, so later event price changes do not alter earlier bookings.
- Confirmed bookings reserve seats; cancelling restores them while retaining booking history.
- Organizers may book another organizer's event, but not their own.
- Passwords are stored as hashes. Timestamps are maintained automatically.

## Database files

- [`schema.sql`](schema.sql) creates the PostgreSQL schema, constraints, timestamp maintenance, and booking/seat business-rule triggers.
- [`seed.sql`](seed.sql) loads the assignment's sample rows for local testing.
- [`queries.sql`](queries.sql) contains the four required reports, in order.

## Tables and relationships

| Relationship | Cardinality | Meaning |
| --- | --- | --- |
| `users` → `events` (`organizer_id`) | 1:N | A user can organize zero or more events; each event has one organizer. |
| `users` → `bookings` (`attendee_id`) | 1:N | A user can make zero or more bookings; each booking belongs to one user. |
| `events` → `bookings` (`event_id`) | 1:N | An event can have zero or more bookings; each booking is for one event. |
| `users` ↔ `events` through `bookings` | M:N | A user can attend many events and an event can have many attendees. |

## ERD

The diagram was imported from the PostgreSQL table definitions in `schema.sql`. The share link is public and view-only.

**DrawSQL ERD:** [View EventHive database diagram](https://drawsql.app/draw?t=41e7bbb6-5e9d-4de0-9131-f9dd0cbcf105&view=1)

## Query notes

1. **Booking history:** uses `INNER JOIN` across bookings, users, and events. Cancelled bookings remain visible because this report is history.
2. **Events with no booking history:** uses `NOT EXISTS`. An event with only cancelled bookings still has history.
3. **Available tech events:** filters the `tech` category, positive availability, and the fixed Dhaka-time cutoff. The cutoff is inclusive.
4. **Ticket sales and revenue:** filters to confirmed bookings before grouping, then uses `HAVING` to keep events with more than two confirmed bookings. Grouping by event ID keeps same-title events separate.

## Validate locally

Create an empty PostgreSQL database, then run `schema.sql` followed by `seed.sql`, and run each statement in `queries.sql`. The output columns and ordering are matched to the assignment's published expected results.

## Viva video

Add the public or unlisted video URL after recording all four answers. Keep your face visible, do not share your screen, say each question number, and keep each answer between 2 and 4 minutes. See [`viva-prep.md`](viva-prep.md) for a practice guide; answer in your own words.

## Submission links

- GitHub repository: [EventHive B8A3 assignment](https://github.com/RMsakib/eventhive-b8a3-assignment)
- ERD: [DrawSQL EventHive diagram](https://drawsql.app/draw?t=41e7bbb6-5e9d-4de0-9131-f9dd0cbcf105&view=1)
- Viva video: _Add the shareable video URL after recording._
