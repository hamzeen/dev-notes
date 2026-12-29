---
title: Scalability
slug: spring-boot-request-capacity
date: 2026-08-14
author: Hamzeen Hameem
category: Java/Spring Boot
summary: A practical method for benchmarking and vertically scaling a single Spring Boot instance.
keywords:
    [
        spring boot,
        request capacity,
        load testing,
        vertical scaling,
        tomcat,
        throughput,
        latency,
        autocannon,
    ]
---

### Establish the Current Target

Assume Quiz Builder backend should initially handle `5,000 requests per minute`.

```text
Requests per second
= 5,000 ÷ 60
≈ 83 RPS
```

Use the slowest representative operation, such as loading a published quiz with its questions and answers. Assume the complete request takes `200 ms`, including application logic, database work, mapping and serialization.

```text
Required Concurrency
= RPS × request duration in seconds
= 83 × 0.2
≈ 17 concurrent requests
```

Tomcat therefore needs at least approximately `17` workers. Its cap is around `200`.

### Load-Test the Current Backend

Run the backend in a production-like env and gradually increase concurrent traffic.

```bash
autocannon -c 100 -d 30 http://localhost:8080/api/quizzes/example
```

Record the following:

- Requests per second
- p95 and p99 response latency
- Error and timeout rates
- CPU, memory and garbage collection
- Busy Tomcat threads
- Database response time

The practical capacity limit is reached when latency, errors, or resource usage becomes unacceptable—not simply at the highest observed RPS.

### Find the Bottleneck

```text
High CPU                 → optimize code or add CPU cores
Tomcat threads saturated → increase worker threads carefully
Slow database queries    → review the query plan
Repeated read requests   → cache published quizzes
High memory or GC        → reduce allocations or increase heap if justified
```

### Calculate the Larger Target

To scale the same instance toward `20,000 requests per minute`:

```text
20,000 ÷ 60 ≈ 333 RPS

Required Concurrency
= 333 × 0.2
≈ 67 Tomcat threads
```

At this request duration, about `67` Tomcat threads would be busy on average. The configuration below allows up to `150` workers to accommodate bursts.

### Vertically Scale the Backend

1. Optimize the slowest operations.
2. Cache safe, read-heavy operations such as retrieving published quizzes.
3. Increase CPU and memory where monitoring shows saturation.
4. Tune Tomcat worker threads for the required concurrency.
5. Check connection demand separately using the Database Connection Pooling note.
6. Repeat the same load test and compare p95 latency, errors and resource usage.

### Spring Boot Configuration

```yaml
server:
    tomcat:
        threads:
            max: 150
            min-spare: 20
        accept-count: 100
```

### Interview Approach

> Convert the target to RPS, calculate thread demand from the complete request time, and check connection demand separately. Then load-test the most expensive representative requests, tune the observed bottleneck, and test again. To support 20,000 requests per minute, the instance must sustain approximately 333 RPS within the agreed latency and error limits.
