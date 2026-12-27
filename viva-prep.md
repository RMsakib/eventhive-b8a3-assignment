# EventHive viva practice guide

Use these notes to prepare four answers in your own words. Each recorded answer must last 2–4 minutes. Keep your face visible, do not share your screen, and say the question number before each answer.

## Question 1 — Primary keys

Explain that a primary key uniquely identifies each row in one table. It must be unique and cannot be NULL. A table has one primary key constraint, which may consist of one or more columns. A generated numeric `id` is a convenient surrogate key when names or other attributes can change or repeat.

Connect this to EventHive: each row in `users`, `events`, and `bookings` has its own `id`. Two events may have the same title, so the title cannot identify an event. The event ID also lets a report group two same-title events separately.

## Question 2 — Foreign keys

Explain that a foreign key points to a key in another table. It prevents a child row from referring to a parent row that does not exist. This is referential integrity.

Use EventHive examples: `events.organizer_id` references `users.id`; `bookings.attendee_id` references `users.id`; `bookings.event_id` references `events.id`. These links make it possible to join a booking to the user and event while rejecting orphan bookings. The foreign key alone does not express every business rule, such as requiring the event owner to have the organizer role; the schema also validates that rule.

## Question 3 — WHERE and HAVING

Explain that `WHERE` filters individual source rows before grouping and aggregate calculations. `HAVING` filters groups after `GROUP BY` has formed them and aggregates have been computed.

Use Query 4: `WHERE b.status = 'confirmed'` removes cancelled bookings before the counts and sums are calculated. `GROUP BY` forms one group for each event. `HAVING COUNT(*) > 2` then keeps only events with more than two confirmed bookings. Mention that using `WHERE` for an aggregate condition is not appropriate because the aggregate does not exist until after grouping.

## Question 4 — INNER JOIN and LEFT JOIN

Explain that `INNER JOIN` returns rows where the join condition matches on both sides. A `LEFT JOIN` keeps every row from its left-hand table and adds matching right-hand columns; when no right-side row matches, those columns are NULL.

Connect it to EventHive: Query 1 uses `INNER JOIN` because every booking must refer to an existing user and event. To list events that have no booking, a `LEFT JOIN` with a NULL check could work, but this assignment specifically asks for `NOT EXISTS` in Query 2. A `LEFT JOIN` is useful when the report must preserve all parent rows, including those without children.

## Recording checklist

- Record all four questions, either together or separately.
- Make sure each answer individually lasts between 2 and 4 minutes.
- Keep your face visible and do not share your screen.
- Say the question number before the answer.
- Speak naturally and do not read these notes verbatim.
- Upload a shareable link. For Drive, use “Anyone with the link”; for YouTube, use unlisted or public visibility.
