---
title: Tape Equilibrium
slug: tape-equilibrium
date: 2026-08-12
author: Hamzeen Hameem
category: X-Algorithms
summary: Find the split that minimizes the difference between two array sums.
keywords: [coding challenges, algorithms, javascript, codility, interview preparation, problem solving, tapeequilibrium, arrays]
---

### Problem

Given a non-empty array `A` containing at least two integers, split it into two non-empty parts and return the **minimum absolute difference** between the sums of the two parts.

For example:

```text
A = [3, 1, 2, 4, 3]
```

A split after index `2` gives:

```text
[3, 1, 2] | [4, 3]

Left sum  = 6
Right sum = 7
Difference = 1
```

### Solution

```js
function solution(A) {
    let rightSum = A.reduce((sum, value) => sum + value, 0);
    let leftSum = 0;
    let minDifference = Infinity;

    for (let i = 0; i < A.length - 1; i++) {
        leftSum += A[i];
        rightSum -= A[i];

        const difference = Math.abs(leftSum - rightSum);
        minDifference = Math.min(minDifference, difference);
    }

    return minDifference;
}
```

### Test Cases

| Input                                 | Expected | Why                                      |
| ------------------------------------- | -------: | ---------------------------------------- |
| `solution([3, 1, 2, 4, 3])`           |      `1` | The best split gives sums `6` and `7`.   |
| `solution([1, 1])`                    |      `0` | Both sides have the same sum.            |
| `solution([5, 1])`                    |      `4` | The only split gives `5` and `1`.        |
| `solution([-10, -20, -30, -40, 100])` |     `20` | The minimum absolute difference is `20`. |

#### Runnable Validation

```js
console.assert(solution([3, 1, 2, 4, 3]) === 1);
console.assert(solution([1, 1]) === 0);
console.assert(solution([5, 1]) === 4);
console.assert(solution([-10, -20, -30, -40, 100]) === 20);
```

#### Key Idea

Calculate the total sum once. As the split point moves from left to right, add the current value to `leftSum` and subtract it from `rightSum` instead of recalculating both sides every time.

### Complexity

- **Time:** `O(N)`
- **Space:** `O(1)`
