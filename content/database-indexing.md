---
title: "Database Indexing"
slug: database-indexing
date: 2026-08-12
author: Hamzeen Hameem
category: X-SQL
summary: How indexes help filters and joins.
keywords: [sql, database, indexing, indexes, joins]
---

### Database Indexing

Indexes can speed up queries that frequently filter or join on the indexed columns.

For example, an index on `orders.customer_id` can help the database find orders for a particular customer without scanning every row.

```sql
CREATE INDEX idx_orders_customer_id ON orders (customer_id);
```

Each index takes space and adds work to writes. Check the query plan to see whether the database uses it.
