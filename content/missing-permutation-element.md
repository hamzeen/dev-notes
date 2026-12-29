---
title: Missing Permutation Element
slug: missing-permutation-element
date: 2026-08-12
author: Hamzeen Hameem
category: X-Algorithms
summary: Find the missing integer in a permutation of consecutive numbers.
keywords: [coding challenges, algorithms, javascript, codility, interview preparation, problem solving, permmissingelem, arrays]
---

### Problem

An array `A` contains distinct integers from the range `1` to `N + 1`, but exactly **one number is missing**.

Return the missing number.

For example:

```text
A = [2, 3, 1, 5]
```

The complete sequence should be:

```text
1, 2, 3, 4, 5
```

So the missing number is `4`.

### Solution

```js
function solution(A) {
    const n = A.length + 1;
    const expectedSum = (n * (n + 1)) / 2;
    const actualSum = A.reduce((sum, value) => sum + value, 0);

    return expectedSum - actualSum;
}
```

### Test Cases

| Input                    | Expected | Why                              |
| ------------------------ | -------: | -------------------------------- |
| `solution([2, 3, 1, 5])` |      `4` | `4` is missing from `1..5`.      |
| `solution([])`           |      `1` | The only expected value is `1`.  |
| `solution([2])`          |      `1` | The expected sequence is `1, 2`. |
| `solution([1])`          |      `2` | The expected sequence is `1, 2`. |
| `solution([1, 2, 3, 4])` |      `5` | The final element is missing.    |

#### Runnable Validation

```js
console.assert(solution([2, 3, 1, 5]) === 4);
console.assert(solution([]) === 1);
console.assert(solution([2]) === 1);
console.assert(solution([1]) === 2);
console.assert(solution([1, 2, 3, 4]) === 5);
```

#### Key Idea

The sum of all integers from `1` to `N` is:

```text
N * (N + 1) / 2
```

Calculate what the total should be, subtract the sum of the values actually present, and the difference is the missing element.

### Complexity

- **Time:** `O(N)`
- **Space:** `O(1)`
