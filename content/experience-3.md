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
