---
title: Valid 24-Hour Clock Times
slug: valid-24-hour-clock-times
date: 2026-08-12
author: Hamzeen Hameem
category: X-Algorithms
summary: Count distinct valid 24-hour times that can be formed from four digits.
keywords: [coding challenges, algorithms, javascript, codility, interview preparation, problem solving, permutations, clock]
---

### Problem

Given four digits `A`, `B`, `C`, and `D`, find the number of **unique valid 24-hour clock times** that can be formed using each digit exactly once.

A valid time must be in the format:

```text
HH:MM
```

where:

- `00 <= HH <= 23`
- `00 <= MM <= 59`

### Solution

```js
function solution(A, B, C, D) {
    const digits = [A, B, C, D];
    const validTimes = new Set();

    for (let i = 0; i < 4; i++) {
        for (let j = 0; j < 4; j++) {
            if (j === i) continue;

            for (let k = 0; k < 4; k++) {
                if (k === i || k === j) continue;

                for (let l = 0; l < 4; l++) {
                    if (l === i || l === j || l === k) continue;

                    const hours = digits[i] * 10 + digits[j];
                    const minutes = digits[k] * 10 + digits[l];

                    if (hours <= 23 && minutes <= 59) {
                        const time =
                            `${String(hours).padStart(2, "0")}:` +
                            `${String(minutes).padStart(2, "0")}`;

                        validTimes.add(time);
                    }
                }
            }
        }
    }

    return validTimes.size;
}
```

### Test Cases

| Input                  | Expected | Why                                                                        |
| ---------------------- | -------: | -------------------------------------------------------------------------- |
| `solution(1, 8, 3, 2)` |      `6` | Six unique valid times can be formed.                                      |
| `solution(0, 0, 0, 0)` |      `1` | The only unique time is `00:00`.                                           |
| `solution(2, 3, 5, 9)` |      `1` | The only valid time is `23:59`.                                            |
| `solution(5, 5, 5, 5)` |      `0` | `55:55` is not a valid 24-hour time.                                       |
| `solution(0, 1, 2, 3)` |     `18` | Several valid permutations exist, including `01:23`, `12:30`, and `23:10`. |
| `solution(1, 2, 3, 4)` |     `10` | Ten unique valid times can be formed.                                      |

#### Runnable Validation

```js
console.assert(solution(1, 8, 3, 2) === 6);
console.assert(solution(0, 0, 0, 0) === 1);
console.assert(solution(2, 3, 5, 9) === 1);
console.assert(solution(5, 5, 5, 5) === 0);
console.assert(solution(0, 1, 2, 3) === 18);
console.assert(solution(1, 2, 3, 4) === 10);
```

### Complexity

Although the solution contains four nested loops, each loop always iterates over exactly four digits.

There are at most:

```text
4! = 24
```

permutations.

- **Time:** `O(1)`
- **Space:** `O(1)`

If the problem were generalized to `N` digits, generating all permutations would be `O(N!)`. For exactly four digits, the work is constant.
