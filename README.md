# EventHive — Event Booking Database

**Batch 8 · Assignment 3 · PostgreSQL**

[Sample data and expected results](https://github.com/Apollo-Level2-Web-Dev/B8A3/blob/main/QUERY.md) · [Submission guide](https://github.com/Apollo-Level2-Web-Dev/B8A3/blob/main/SUBMISSION-GUIDE.md)

## Project overview

EventHive is a PostgreSQL database project for an event organizer. It stores users, events, and ticket bookings. Its reports show booking history, events with no booking history, available tech events, and confirmed ticket sales and revenue.

The project demonstrates relational design, primary and foreign keys, constraints, and four SQL report patterns: joins, existence checks, filtering, and grouping.

## Design considerations

- The database has three tables: `users`, `events`, and `bookings`.
- A user can organize many events. Each event has one organizer.
- A user can book many events, and an event can have many attendees. The `bookings` table connects users and events and stores booking details.
- Users can have the `attendee` or `organizer` role. Both roles may book another organizer's event, but an organizer cannot book their own event.
- Event capacity must be positive. New events start with all seats available, and availability stays between zero and capacity.
- A booking may contain multiple tickets. Confirmed bookings reserve seats, while cancellation restores them and keeps the booking record.
- Each booking stores its total price at booking time. Later ticket price changes do not alter earlier booking totals.
- Cancelled bookings remain in history but do not count toward sold tickets or revenue.
- Roles and booking statuses are limited to the allowed values. Passwords are stored as hashes.
- Each table has automatically populated `created_at` and `updated_at` timestamps. Updates refresh `updated_at`.
- SQL keywords are written in uppercase, and table aliases keep the queries readable.

## Database tables

### Users table

Stores attendee and organizer accounts.

Attributes:

- `id` — generated primary key
- `name` — required
- `email` — required and unique
- `password` — required hashed password
- `role` — `attendee` or `organizer`; defaults to `attendee`
- `created_at`, `updated_at` — required timestamps populated automatically

### Events table

Stores each event and its organizer.

Attributes:

- `id` — generated primary key
- `title`, `description`, `category`, `date`, `location` — required; titles need not be unique
- `total_seats` — required and greater than zero
- `available_seats` — required and between zero and `total_seats`; new events start with all seats available
- `price` — required, non-negative, stored with two decimal places
- `organizer_id` — required foreign key referencing `users.id`; the user must have the organizer role
- `created_at`, `updated_at` — required timestamps populated automatically

### Bookings table

Stores every ticket booking, including cancelled bookings.

Attributes:

- `id` — generated primary key
- `event_id` — required foreign key referencing `events.id`
- `attendee_id` — required foreign key referencing `users.id`
- `tickets_booked` — required and at least one
- `total_price` — required non-negative amount with two decimal places, fixed at booking time
- `status` — `confirmed` or `cancelled`; defaults to `confirmed`
- `created_at`, `updated_at` — required timestamps populated automatically

## Table relationships

| Relationship | Forward | Reverse | Meaning |
| --- | --- | --- | --- |
| User → Events | 1:N | N:1 | An organizer can run zero or more events. Each event has one organizer. |
| User → Bookings | 1:N | N:1 | A user can make zero or more bookings. Each booking belongs to one user. |
| Event → Bookings | 1:N | N:1 | An event can receive zero or more bookings. Each booking is for one event. |
| Users ↔ Events through Bookings | M:N | M:N | A user can attend many events, and an event can have many attendees. `bookings` is the linking table. |

## ERD

The schema was imported into DrawSQL. The shared snapshot is readable without an account.

[EventHive database ERD](https://drawsql.app/draw?t=091b501f-e067-4838-9fbb-c23a19922a87&view=1). Notes mark all three FK/cardinality pairs, primary keys, `users.email` uniqueness, required fields, defaults, and check constraints.

## `queries.sql` explanation

All four required reports are in `queries.sql`, in order. Each query is labelled and uses the assignment's required output column names.

### Query 1: INNER JOIN

**Requirement:** Show every booking with the attendee's name and event title, including cancelled bookings, ordered by booking ID.

**Explanation:** The query joins `bookings` to `users` through `attendee_id` and to `events` through `event_id`. Both joins are `INNER JOIN`. The foreign keys ensure every booking refers to a user and an event. No status filter is used, so cancelled bookings remain in the history.

### Query 2: NOT EXISTS

**Requirement:** Find events that have never received a booking.

**Explanation:** For each event, the subquery searches for any booking that references it. `NOT EXISTS` keeps only events with no matching booking row. An event with only cancelled bookings still has booking history, so it is not included.

### Query 3: WHERE

**Requirement:** List tech events on or after the fixed Dhaka-time cutoff that have at least one seat available.

**Explanation:** The three `WHERE` conditions require the `tech` category, positive `available_seats`, and a start time at or after `2027-02-01 09:00:00+06`. The cutoff is inclusive. Results sort by event time and then event ID.

### Query 4: GROUP BY and HAVING

**Requirement:** Report events with more than two confirmed bookings, including booking count, tickets sold, and confirmed revenue.

**Explanation:** `WHERE` removes cancelled bookings before aggregation. `GROUP BY` uses the event ID and title, so events sharing a title stay separate. `COUNT` and `SUM` calculate each event's confirmed bookings, tickets sold, and revenue. `HAVING` keeps groups with more than two confirmed bookings. Revenue sorts from highest to lowest, with smaller event IDs first for ties.

## Key features

- Three related tables with primary keys, foreign keys, defaults, uniqueness, and range checks
- Business-rule triggers for timestamps, organizer checks, seat reservations, and cancellation seat restoration
- Booking totals stored as price snapshots
- Four reports using `INNER JOIN`, `NOT EXISTS`, `WHERE`, `GROUP BY`, `HAVING`, `COUNT`, and `SUM`
- Sample rows in `seed.sql` correspond to the assignment dataset

## Validate locally

In an empty PostgreSQL database, run `schema.sql`, then `seed.sql`, then the statements in `queries.sql`. Compare the returned columns, rows, and order against the assignment's [expected results](https://github.com/Apollo-Level2-Web-Dev/B8A3/blob/main/QUERY.md).

## Viva video

The four separate viva answer videos are in this [public Google Drive folder](https://drive.google.com/drive/folders/1QieiUYtfLUuJ7WnuiRBih-7uzeW1O1W4?usp=sharing). Each video is 2 minutes 37 seconds. Keep your face visible, do not share your screen, and say the question number before each answer. See [`viva-prep.md`](viva-prep.md) for practice notes, then explain the concepts in your own words.

## Conclusion

EventHive models event ownership and attendance separately. The booking table connects attendees to events while preserving ticket quantities, booking totals, and cancellation history. Its four SQL reports demonstrate how those relationships affect database results.

## Submission links

- GitHub repository: [EventHive B8A3 assignment](https://github.com/RMsakib/eventhive-b8a3-assignment)
- ERD: [DrawSQL EventHive diagram](https://drawsql.app/draw?t=091b501f-e067-4838-9fbb-c23a19922a87&view=1)
- Viva video: _Add the shareable video URL after recording._
