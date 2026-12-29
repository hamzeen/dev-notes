---
title: "Database Connection Pooling"
slug: connection-pooling
date: 2026-08-14
author: Hamzeen Hameem
category: X-SQL
summary: Size a HikariCP connection pool using request rate and connection hold time.
keywords: [database, connection pool, pooling, hikaricp, spring boot, scaling, latency]
---

### Estimate Database Connections

A database connection pool lets requests reuse open connections. Consider a quiz service handling `5,000 requests per minute` (about `83 RPS`).


The request may take `200 ms` overall but hold a database connection for only part of that time. Assume each request holds a connection for `50 ms` on average.

```text
Required database connections
= RPS × connection-hold time in seconds
= 83 × 0.05
≈ 4.15 connections
```

A HikariCP pool of `10` connections could theoretically cover this concurrency. A larger pool should be introduced only when monitoring shows that requests are waiting for connections and the database can accept more work.

### Connection Demand at 20,000 Requests per Minute

At `20,000 requests per minute` (about `333 RPS`), assume the same connection hold time of `50 ms`.

```text
Required database connections
= 333 × 0.05
≈ 16.65 connections
```

That gives about `17` busy connections on average. A pool of `25` leaves room for bursts if the database has capacity.

### HikariCP Configuration

The following Spring Boot settings use the larger target.

```yaml
spring:
    datasource:
        hikari:
            maximum-pool-size: 25
            minimum-idle: 10
            connection-timeout: 3000
```

Load-test with representative traffic. Monitor active connections, requests waiting for a connection, database CPU and slow queries. If the HikariCP pool is exhausted, optimize slow queries before increasing the pool size.
