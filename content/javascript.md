---
title: JavaScript Concepts
slug: javascript
date: 2026-08-12
author: Hamzeen Hameem
category: A-Frontend
summary: Core JavaScript concepts for quick technical discussions.
keywords: [javascript, closure, scope, event loop, execution context, arrow functions, Node.js]
---

### Node.js Threads and Event Loop

Node.js is single-threaded for JavaScript execution but handles non-blocking operations through the event loop, powered by libuv.

- **Main thread:** Runs JavaScript and the event loop.
- **libuv thread pool:** Handles operations such as file system access, DNS lookup, cryptography and zlib compression.
- **Worker threads:** Run CPU-intensive JavaScript in parallel without blocking the main thread.

### Closures

A closure is a function that remembers variables from its lexical scope, even after the outer function has finished running.

```js
function createCounter() {
    let count = 0;
    return () => ++count;
}

const counter = createCounter();
counter(); // 1
counter(); // 2
```

Common uses include data privacy, function factories, callbacks, and preserving state without global variables.

### Event Loop

The event loop moves queued callbacks onto the call stack when the stack is empty. Promise callbacks in the microtask queue run before timer callbacks in the task queue.

```js
console.log("A");

setTimeout(() => {
    console.log("B");
}, 0);

Promise.resolve().then(() => {
    console.log("C");
});

process.nextTick(() => {
    console.log("D");
});

console.log("E");
```

Output:

```text
A E D C B
```

Execution order:

1. Synchronous code runs first → `A`, `E`
2. `process.nextTick` runs before Promise microtasks → `D`
3. The Promise microtask runs → `C`
4. The timer macrotask runs → `B`

### Variable Scope: var, let and const

`var` is function-scoped, while `let` and `const` are block-scoped. Prefer `const`, then use `let` only when reassignment is required.

### Execution Contexts

- **FEC (Function Execution Context):** Created whenever a function is called and contains its local variables, parameters, and `this` value.
- **GEC (Global Execution Context):** Created when the JavaScript program starts and contains global variables, functions, and the global `this` value.

## Debounce vs Throttle

- Throttle: Run at most once per specified interval.
- Debounce: Run after a specified period of inactivity; each new event resets the timer.

### Debounce

Debounce waits until calls stop for a set delay before running the function, making it useful for search inputs.

```js
function debounce(fn, delay) {
    let timer;

    return (...args) => {
        clearTimeout(timer);
        timer = setTimeout(() => fn(...args), delay);
    };
}

const search = debounce((query) => {
    console.log("Searching for:", query);
}, 500);

search("rea");
search("react"); // Only this runs after 500ms
```

### Throttle

Throttle limits a function to running at most once per interval while calls continue, making it useful for scroll or resize events.

```js
function throttle(fn, delay) {
    let waiting = false;

    return (...args) => {
        if (waiting) return;

        fn(...args);
        waiting = true;

        setTimeout(() => {
            waiting = false;
        }, delay);
    };
}

const handleScroll = throttle(() => {
    console.log("Scroll handled");
}, 500);

window.addEventListener("scroll", handleScroll);
```
