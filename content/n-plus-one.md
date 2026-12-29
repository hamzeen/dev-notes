---
title: "N+1 Query Problem"
slug: n-plus-one
date: 2026-08-12
author: Hamzeen Hameem
category: X-SQL
summary: Fetch customers and orders together using SQL or a JPA fetch join.
keywords: [sql, database, N+1, N+1 query, left join, join fetch, jpa, java]
---

### N+1 Query Problem

The N+1 problem occurs when one query loads a list of parent records and then an additional query runs for every parent. This increases database round trips as the result set grows.

**Scenario:** One query loads all customers, followed by one query per customer to load their orders.

**Solution:** Fetch the customers and their orders in a single query using a join.

```sql
SELECT
  customers.id,
  customers.name,
  orders.id AS order_id,
  orders.product
FROM customers
LEFT JOIN orders
  ON orders.customer_id = customers.id;
```

### Database Optimization

To avoid N+1 in JPA, use `JOIN FETCH` to load the orders with their customers. The left join keeps customers who have no orders.

```text
SELECT DISTINCT c FROM Customer c LEFT JOIN FETCH c.orders
```
