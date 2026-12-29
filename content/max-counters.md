---
title: Max Counters
slug: max-counters
date: 2026-08-12
author: Hamzeen Hameem
category: X-Algorithms
summary: Apply increment and max-counter operations to an array of counters.
keywords: [coding challenges, algorithms, javascript, codility, interview preparation, problem solving, maxcounters, counters]
---

### Problem

You have `N` counters, all initially set to `0`.

Each value in array `A` represents one operation:

- `1 <= X <= N`: increase counter `X` by `1`.
- `X = N + 1`: set **all counters** to the highest counter value currently present.

For example:

```text
N = 5
A = [3, 4, 4, 6, 1, 4, 4]
```

The final counters are:

```text
[3, 2, 2, 4, 2]
```

### Solution

```js
function solution(N, A) {
    const counters = new Array(N).fill(0);
    let currentMax = 0;
    let base = 0;

    for (const operation of A) {
        if (operation >= 1 && operation <= N) {
            const index = operation - 1;

            if (counters[index] < base) {
                counters[index] = base;
            }

            counters[index]++;
            currentMax = Math.max(currentMax, counters[index]);
        } else if (operation === N + 1) {
            base = currentMax;
        }
    }

    for (let i = 0; i < counters.length; i++) {
        if (counters[i] < base) {
            counters[i] = base;
        }
    }

    return counters;
}
```

### Test Cases

| Input                                | Expected          | Why                                                                 |
| ------------------------------------ | ----------------- | ------------------------------------------------------------------- |
| `solution(5, [3, 4, 4, 6, 1, 4, 4])` | `[3, 2, 2, 4, 2]` | Standard Codility example.                                          |
| `solution(1, [1, 2, 1])`             | `[2]`             | Increment, max-counter operation, then increment again.             |
| `solution(3, [4])`                   | `[0, 0, 0]`       | Setting all counters to the current maximum of `0` changes nothing. |
| `solution(3, [1, 1, 4, 2])`          | `[2, 3, 2]`       | The lazy base is applied before counter `2` is increased.           |

#### Runnable Validation

```js
console.assert(
    JSON.stringify(solution(5, [3, 4, 4, 6, 1, 4, 4])) === JSON.stringify([3, 2, 2, 4, 2]),
);
console.assert(JSON.stringify(solution(1, [1, 2, 1])) === JSON.stringify([2]));
console.assert(JSON.stringify(solution(3, [4])) === JSON.stringify([0, 0, 0]));
console.assert(JSON.stringify(solution(3, [1, 1, 4, 2])) === JSON.stringify([2, 3, 2]));
```

#### Key Idea

A slow solution updates all `N` counters whenever a max-counter operation appears. Instead, keep a `base` value representing the minimum value every counter should have.

Only bring an individual counter up to `base` when that counter is touched. At the end, make one final pass to apply the latest `base` to any untouched counters.

### Complexity

Let `M` be the number of operations in `A`.

- **Time:** `O(N + M)`
- **Space:** `O(N)`
