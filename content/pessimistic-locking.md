---
title: "Pessimistic Locking"
slug: pessimistic-locking
date: 2026-08-12
author: Hamzeen Hameem
category: X-SQL
summary: Prevent simultaneous bookings with a row lock inside a transaction.
keywords: [database, sql, race condition, pessimistic locking, for update, transaction]
---

### Race Condition: Pessimistic Locking

A race condition occurs when concurrent requests read the same state and attempt conflicting updates. Without protection, both requests may appear valid and create an incorrect result.

**Scenario:** Two passengers try to book the last available seat on the same flight at the same time.

**Solution:** Lock the seat row inside a transaction so only one request can check and reserve it at a time.

```sql
BEGIN;

SELECT id, status
FROM flight_seats
WHERE flight_id = 101 AND seat_number = '12A'
FOR UPDATE;

UPDATE flight_seats
SET status = 'BOOKED', passenger_id = 501
WHERE flight_id = 101
  AND seat_number = '12A'
  AND status = 'AVAILABLE';

COMMIT;
```
