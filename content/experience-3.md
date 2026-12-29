---
title: "technical-assessment-3"
slug: technical-assessment-3
date: 2026-12-29
author: Hamzeen Hameem
category: "QnA"
summary: recap - Hacker Earth.
keywords:
    [
        hackerearth,
        interview,
        javascript,
        typescript,
        nodejs,
        bigcommerce,
        cors,
        worker threads,
        object references,
        exhaustiveness checking,
    ]
---

The questions and MCQ options are reconstructed from post-assessment recollections, not verified verbatim copies of the original assessment. The concepts and solutions are intended as a study reference.

## Contents

1. [JavaScript — Preserving `this` in callbacks](#1-javascript--preserving-this-in-callbacks)
2. [TypeScript — API response handling](#2-typescript--api-response-handling)
3. [TypeScript — Exhaustiveness checking with `never`](#3-typescript--exhaustiveness-checking-with-never)
4. [BigCommerce — Tax recalculation](#4-bigcommerce--tax-recalculation)
5. [CORS — Third-party API integration](#5-cors--third-party-api-integration)
6. [Node.js — Worker Threads](#6-nodejs--worker-threads)
7. JavaScript — Object references

---

### 1. `this` in callbacks

A `ShoppingCart` class accepts an array of products and a tax rate through its constructor. Its `getTotal()` method should calculate the total price including tax, but the implementation throws an error. Identify and fix the issue.

```javascript
class ShoppingCart {
    constructor(items, tax) {
        this.items = items;
        this.tax = tax;
    }

    getTotal() {
        return this.items.reduce(function (sum, item) {
            return sum + item.price * (1 + this.tax);
        }, 0);
    }
}

const cart = new ShoppingCart([{ price: 100 }, { price: 200 }], 0.1);

console.log(cart.getTotal());
```

**Expected total:** `330` (mathematically).

### Answer — Use an arrow function

```javascript
class ShoppingCart {
    constructor(items, tax) {
        this.items = items;
        this.tax = tax;
    }

    getTotal() {
        return this.items.reduce((sum, item) => {
            return sum + item.price * (1 + this.tax);
        }, 0);
    }
}

const cart = new ShoppingCart([{ price: 100 }, { price: 200 }], 0.1);

console.log(cart.getTotal()); // 330.00000000000006
```

### Alternative — Use `.bind(this)`

```javascript
getTotal() {
    return this.items.reduce(function(sum, item) {
        return sum + item.price * (1 + this.tax);
    }.bind(this), 0);
}
```

---

### 2. TypeScript — API response handling

A frontend application consumes a REST API that returns JSON responses with different data types. How can TypeScript help developers handle these responses more reliably?

A. Automatically convert API response values to their expected types at runtime.

B. Define interfaces or types for expected responses, allowing compile-time type checking and safer access to response properties.

C. Automatically validate the actual API response at runtime.

D. Eliminate the need for error handling when consuming APIs.

### Answer

**B — Define expected response types to improve compile-time type safety.**

### Example

```typescript
interface User {
    id: number;
    name: string;
    email: string;
}

async function getUser(): Promise<User> {
    const response = await fetch("/api/user");

    if (!response.ok) {
        throw new Error("Failed to fetch user");
    }

    return response.json();
}

async function displayUser() {
    const user = await getUser();

    console.log(user.name); // Valid
    // console.log(user.age); // Compile-time error
}
```

### Explanation

TypeScript checks expected response types at compile time and improves autocomplete. Types are erased during compilation; use runtime validation (e.g. Zod) to verify actual JSON.

---

### 3. TypeScript — Exhaustiveness checking with `never`

Consider the following implementation. What is the purpose of the `default` block?

```typescript
const SubscriptionStatus = {
    ACTIVE: "active",
    PAST_DUE: "past_due",
    CANCELLED: "cancelled",
    PAUSED: "paused",
} as const;

type Status = (typeof SubscriptionStatus)[keyof typeof SubscriptionStatus];

function getBillingAlert(status: Status): string {
    switch (status) {
        case SubscriptionStatus.ACTIVE:
            return "Your subscription is active.";
        case SubscriptionStatus.PAST_DUE:
            return "Payment failed. Please update your card.";
        case SubscriptionStatus.CANCELLED:
            return "Your subscription has ended.";
        case SubscriptionStatus.PAUSED:
            return "Your subscription is temporarily paused.";
        default: {
            const _exhaustiveCheck: never = status;
            return _exhaustiveCheck;
        }
    }
}
```

A. The default block validates invalid statuses at runtime.

B. The default block ensures that all possible status values are handled at compile time.

C. The `never` type converts unrecognised statuses into undefined.

D. The default block contains an invalid return type.

### Answer

**B — Exhaustiveness checking using the `never` type.**

### Explanation

Each handled case narrows the union. When every case returns, the remaining type is `never`.

Suppose a new status is introduced:

```typescript
const SubscriptionStatus = {
    ACTIVE: "active",
    PAST_DUE: "past_due",
    CANCELLED: "cancelled",
    PAUSED: "paused",
    VOIDED: "voided",
} as const;
```

If the switch is not updated, assigning the remaining status to `never` produces a compile-time error:

```typescript
const _exhaustiveCheck: never = status;
```

```text
Type '"voided"' is not assignable to type 'never'.
```

Fix the error by adding a case for the new status:

```typescript
case SubscriptionStatus.VOIDED:
    return "Your subscription has been voided.";
```

### Key TypeScript concepts

| Concept             | Purpose                                                                               |
| ------------------- | ------------------------------------------------------------------------------------- |
| `as const`          | Preserves literal types and makes the object's properties readonly at the type level. |
| `typeof`            | Extracts the static type of an existing variable.                                     |
| `keyof`             | Produces a union of an object's keys.                                                 |
| Indexed access type | Extracts the union of value types from the object.                                    |
| Type narrowing      | Refines a union type based on control flow.                                           |
| `never`             | Represents a type with no possible values.                                            |

The original `Status` type is equivalent to:

```typescript
type Status = "active" | "past_due" | "cancelled" | "paused";
```

**Runtime note:** This is a compile-time check, not runtime validation. To fail safely on unexpected input, throw an error in the default block instead of returning the `never` variable.

---

### 4. BigCommerce — Tax recalculation

When should taxes be recalculated during the BigCommerce checkout process?

A. Only when the customer initially adds a product to the shopping cart.

B. Whenever the customer changes their billing address, shipping address, cart contents or other tax-relevant checkout information.

C. Only after payment has been successfully processed.

D. Only when the customer manually requests a tax recalculation.

### Answer

**B — Recalculate when relevant checkout information changes.**

### Explanation

Recalculate before payment whenever tax-relevant inputs change: billing/shipping address, products, quantity, price, discounts or delivery charges. The applicable rules depend on store configuration.

### References

- [BigCommerce — Calculating Totals](https://docs.bigcommerce.com/developer/learn/courses/checkout-orders-rest-api/transactions-api/calculating-totals)
- [BigCommerce — Basic Tax Setup](https://support.bigcommerce.com/s/article/Manual-Tax-Setup?language=en_US)

---

## 5. CORS — Third-party API integration

### Question

An e-commerce frontend needs to consume a third-party API hosted on a different origin. Which application must configure CORS to permit browser-based cross-origin access?

A. The e-commerce application must whitelist the third-party API's origin.

B. The third-party API must whitelist the e-commerce application's origin.

C. Both applications must whitelist each other's origins.

D. The frontend must set the `Access-Control-Allow-Origin` request header.

### Answer

**B — The third-party API must allow the requesting frontend origin.**

### Example

- Frontend: `https://shop.example.com`
- Third-party API: `https://api.provider.com`

The browser sends the following request header:

```http
Origin: https://shop.example.com
```

The API must return an appropriate response header:

```http
Access-Control-Allow-Origin: https://shop.example.com
```

### Explanation

The resource server allows the frontend origin; the browser enforces CORS. For preflighted requests, the API must also allow the required methods and headers. Credentialed requests require an explicit origin and credentials permission.

### Key concepts

| Question                                           | Answer                                     |
| -------------------------------------------------- | ------------------------------------------ |
| Who configures CORS?                               | The resource server (or its gateway).      |
| Who enforces CORS?                                 | The browser.                               |
| Which origin is allowed?                           | The requesting frontend origin.            |
| Does CORS apply to server-to-server calls?         | No, not as a browser-enforced restriction. |
| Does CORS replace authentication or authorization? | No.                                        |

---

### 6. Node.js — Worker Threads

A developer in your team builds a Node.js API that becomes slow because a CPU-intensive operation blocks the event loop. How should this be resolved?

A. Convert the operation into an async function using `async/await`.

B. Offload the CPU-intensive operation to a Worker Thread.

C. Execute the operation using `setTimeout()`.

D. Increase the Node.js process memory limit.

### Answer

**B — Use Worker Threads to run CPU-intensive JavaScript on a separate thread.**

### Explanation

CPU-intensive synchronous JavaScript blocks the main event loop. Worker Threads execute the computation separately, keeping the API responsive. Neither `async/await` nor `setTimeout()` moves CPU work off the main thread.

### Example

**main.js**

```javascript
const { Worker } = require("node:worker_threads");

const worker = new Worker("./worker.js", {
    workerData: 10000000,
});

worker.on("message", (result) => console.log(result));
worker.on("error", console.error);
```

**worker.js**

```javascript
const { parentPort, workerData } = require("node:worker_threads");

let sum = 0;
for (let i = 0; i < workerData; i++) {
    sum += i;
}

parentPort.postMessage(sum);
```

| Approach       | Use case                                |
| -------------- | --------------------------------------- |
| `async/await`  | Asynchronous I/O                        |
| Worker Threads | CPU-intensive operations                |
| Worker pool    | Repeated CPU-heavy tasks; reuse threads |
| Cluster        | Scale across multiple processes         |

---

### 7. JavaScript — Object references

What is the value of `x.age` after executing the following code?

```javascript
const x = { age: 20 };
const y = x;
y.age = 5;

console.log(x.age);
```

### Answer

**Output: `5`**

### Explanation

In JavaScript, assigning an object to another variable copies its reference, not the object itself. Both `x` and `y` reference the same object, so modifying `y.age` also changes `x.age`.

To create a separate shallow copy, use the spread operator:

```javascript
const x = { age: 20 };
const y = { ...x };
y.age = 5;

console.log(x.age); // 20
console.log(y.age); // 5
```

**Key takeaway:** Object assignment copies the reference value rather than cloning the object. Primitive values are copied directly. A shallow copy still shares nested object references.

---

## Quick revision

| #   | Topic                            | Correct answer                                         |
| --- | -------------------------------- | ------------------------------------------------------ |
| 1   | JavaScript callback context      | Use an arrow function or bind the regular callback.    |
| 2   | TypeScript API responses         | Define expected types for compile-time safety.         |
| 3   | TypeScript exhaustive switch     | Assign the remaining status to `never`.                |
| 4   | BigCommerce taxes                | Recalculate when tax-relevant checkout data changes.   |
| 5   | CORS                             | Resource server allows the requesting frontend origin. |
| 6   | Node.js CPU-intensive operations | Offload computation to a Worker Thread.                |
| 7   | JavaScript object references     | Assignment shares the same object; `x.age` is 5.       |
