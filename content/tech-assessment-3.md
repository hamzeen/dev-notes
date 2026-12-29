---
title: "technical-assessment-3"
slug: technical-assessment-3
date: 2026-12-29
author: Hamzeen Hameem
category: "A- Experiences"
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

_Reconstructed from post-assessment recollection. The concepts and solutions are strictly intended as study reference_

### Assessment Questions

| Question                                                                              | Correct Answer                                                                                                     |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| **TypeScript:** How can we safely handle REST API responses?                          | Define response types/interfaces for compile-time type safety. Runtime validation is separate.                     |
| **BigCommerce:** When should checkout taxes be recalculated?                          | When tax-relevant data changes (billing/shipping address, cart contents, discounts, etc.), before payment.         |
| **CORS:** Which application must allow cross-origin access to a third-party API?      | The third-party API must allow the frontend's origin via `Access-Control-Allow-Origin`. The browser enforces CORS. |
| **Node.js:** How do we prevent CPU-intensive operations from blocking the event loop? | Offload computation to Worker Threads. `async/await` does not move CPU work off the main thread.                   |

### ShoppingCart — Callback context

Why does a regular `reduce` callback using `this.tax` fail? Use an arrow function to retain the enclosing `this` (or bind the callback).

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
console.log(cart.getTotal()); // 330.00000000000006 (~330)
```

### TypeScript — Exhaustiveness checking

What is the purpose of assigning `status` to `never` in the default block?

**Compile-time exhaustiveness checking:** adding an unhandled status causes a type error.

```typescript
const SubscriptionStatus = {
    ACTIVE: "active",
    PAST_DUE: "past_due",
    CANCELLED: "cancelled",
    PAUSED: "paused",
} as const;

type Status = (typeof SubscriptionStatus)[keyof typeof SubscriptionStatus];

function getStatus(status: Status): string {
    switch (status) {
        case SubscriptionStatus.ACTIVE:
            return "Active";
        case SubscriptionStatus.PAST_DUE:
            return "Payment failed";
        case SubscriptionStatus.CANCELLED:
            return "Cancelled";
        case SubscriptionStatus.PAUSED:
            return "Paused";
        default: {
            const exhaustiveCheck: never = status;
            return exhaustiveCheck;
        }
    }
}
```

`as const` preserves literal types; `keyof` extracts keys; indexed access extracts values. Adding `VOIDED: "voided"` requires a new case. This is not runtime validation.

### JavaScript — Object references

```javascript
const x = { age: 20 };
const y = x;
y.age = 5;

console.log(x.age); // 5
```

- In JS, objs are copied & passed by reference, not by value.
- `const y = { ...x }` creates a shallow copy instead.

### Node.js — Worker Threads

A Node.js API becomes slow because a CPU-intensive operation blocks the event loop. How should this be resolved?

**Offload the CPU-intensive operation to a Worker Thread.** Neither `async/await` nor `setTimeout()` moves CPU work off the main thread.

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
