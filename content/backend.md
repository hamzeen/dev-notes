---
title: Backend Architecture
slug: backend
date: 2026-08-12
author: Hamzeen Hameem
category: Backend
summary: Practical backend architecture patterns and trade-offs.
keywords:
    [backend, caching, idempotency, circuit breaker, cache-aside, expiry, invalidation]
---

### Idempotency

Retries can cause the same request to be processed more than once, creating duplicate payments, orders, or bookings. Idempotency ensures repeated requests have the same effect as a single request.

**Scenario:** A payment request succeeds, but the response is lost and the client retries.

**Solution:** The client sends a unique idempotency key in the request header. The server stores the result for that key and returns the same result when the request is retried.

```http
POST /api/payments HTTP/1.1
Content-Type: application/json
Idempotency-Key: payment-8f47c2a1

{
  "orderId": 42,
  "amount": 100.00
}
```

### Circuit Breaker Pattern

A circuit breaker temporarily stops calls to a failing service to prevent cascading failures and give the service time to recover.

### Caching Strategies

Cache-aside keeps application code in control: read the cache first, load from the source on a miss, and then populate the cache.

**Expiry:** Set a time to live (TTL) based on how long readers can tolerate stale data.

**Invalidation:** When a write succeeds, remove the affected cache entry so the next read loads the updated value. For example, after editing a movie, invalidate its cached details.
