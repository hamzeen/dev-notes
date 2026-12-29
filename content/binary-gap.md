---
title: Binary Gap
slug: binary-gap
date: 2026-08-12
author: Hamzeen Hameem
category: X-Algorithms
summary: Find the longest run of zeros between ones in a binary representation.
keywords: [coding challenges, algorithms, javascript, codility, interview preparation, problem solving, binarygap, binary]
---

### Problem

Given a positive integer `N`, find the length of its **longest binary gap**.

A binary gap is a sequence of consecutive `0`s that is surrounded by `1`s on both sides in the binary representation of `N`.

For example:

```text
N = 529
Binary = 1000010001
```

The longest binary gap has length `4`.

### Solution

```js
function solution(N) {
    const binary = N.toString(2);
    let longest = 0;
    let current = 0;
    let started = false;

    for (const bit of binary) {
        if (bit === "1") {
            if (started) {
                longest = Math.max(longest, current);
            }

            started = true;
            current = 0;
        } else if (started) {
            current++;
        }
    }

    return longest;
}
```

### Test Cases

| Input           | Expected | Why                                                         |
| --------------- | -------: | ----------------------------------------------------------- |
| `solution(9)`   |      `2` | `9` is `1001`; the gap is `00`.                             |
| `solution(529)` |      `4` | `1000010001` contains gaps of lengths `4` and `3`.          |
| `solution(20)`  |      `1` | `10100` has one enclosed zero; trailing zeros do not count. |
| `solution(15)`  |      `0` | `1111` contains no zeros.                                   |
| `solution(32)`  |      `0` | `100000` has only trailing zeros.                           |

#### Runnable Validation

```js
console.assert(solution(9) === 2);
console.assert(solution(529) === 4);
console.assert(solution(20) === 1);
console.assert(solution(15) === 0);
console.assert(solution(32) === 0);
```

#### Key Idea

Start counting zeros only after the first `1` appears. A gap is valid only when another `1` closes it, so trailing zeros are ignored.

### Complexity

If the binary representation has `B` bits:

- **Time:** `O(B)`
- **Space:** `O(B)` because `toString(2)` creates the binary string.
