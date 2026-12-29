---
title: Java
slug: java
date: 2026-08-27
author: Hamzeen Hameem
category: Java/Spring Boot
summary: Quick-reference Java concepts and common interview questions.
keywords:
    [
        java,
        hashmap,
        concurrenthashmap,
        caching,
        computeIfAbsent,
        virtual threads,
        completablefuture,
        final,
        finally,
    ]
---

### `final` vs `finally`

- `final` — value cannot change / method cannot override / class cannot extend.
- `finally` — block that runs after `try/catch`, usually for cleanup.

### `@Component` vs `@Controller`

- Technically, `@Component` can be interchanged with `@Service` & `@Controller`, they're both specialized versions of the base `@Component` annotation.

- Not interchangeable in **intent**: use `@Controller` for request handling.

### HashMap vs ConcurrentHashMap

|                   | `HashMap`                         | `ConcurrentHashMap`    |
| :---------------- | :-------------------------------- | :--------------------- |
| **Thread safety** | No                                | Yes                    |
| **Null values**   | Allows one null key + null values | No null keys or values |

### API Caching with ConcurrentHashMap

In a Spring backend, multiple Tomcat threads can access the cache concurrently. Use `ConcurrentHashMap` instead of a plain `HashMap` to make these concurrent cache operations thread-safe.

```java
import java.util.concurrent.ConcurrentHashMap;
import java.util.function.Supplier;

public class ApiCache<T> {
    private final ConcurrentHashMap<String, T> cache = new ConcurrentHashMap<>();

    public T get(String key, Supplier<T> apiCall) {
        return cache.computeIfAbsent(key, k -> apiCall.get());
    }

    public void clear() {
        cache.clear();
    }
}
```

Usage:

```java
ApiCache<Movie> cache = new ApiCache<>();
Movie movie = cache.get("movie-123", () -> movieApi.getMovie("123"));
```

Flow:

```text
Request
   ↓
cache.get("movie-123")
   ↓
Exists? ── Yes → Return cached value
   │
   No
   ↓
Call external API
   ↓
Store response in ConcurrentHashMap
   ↓
Return response
```

For a missing key, `computeIfAbsent` calls the supplier and stores its non-null result atomically. Other callers requesting the same key can reuse that result.

```java
cache.computeIfAbsent(key, k -> apiCall.get());
```

Repeated requests for the same key can reuse the cached response. In production, add a TTL and maximum cache size or use Caffeine because this simple map can otherwise grow indefinitely.

### Second Highest Salary

```java
Employee result = employees.stream()
    .sorted(Comparator.comparing(Employee::getSalary).reversed())
    .skip(1)
    .findFirst()
    .orElse(null);
```

### First Non-Repeating Character

```java
String s = "Swiss".toLowerCase();

char result = s.chars()
    .mapToObj(c -> (char) c)
    .filter(c -> s.indexOf(c) == s.lastIndexOf(c))
    .findFirst().orElseThrow(); // result: => 'w'
```

### CompletableFuture

- Runs async tasks without blocking the calling thread.
- Similar idea to a JavaScript `Promise`.

```java
CompletableFuture.supplyAsync(() -> loadData());
```

### Virtual Thread

- Lightweight **JVM-managed thread**.
- Useful for large numbers of blocking I/O tasks.

```java
Thread.startVirtualThread(() -> doWork());
```
