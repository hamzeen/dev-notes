---
title: Compare OCR-Compressed Strings
slug: compare-ocr-compressed-strings
date: 2026-08-12
author: Hamzeen Hameem
category: X-Algorithms
summary: Check whether two OCR-compressed strings can represent the same text.
keywords: [coding challenges, algorithms, javascript, codility, interview preparation, problem solving, ocr, strings]
---

### Problem

Determine whether two OCR-compressed strings, `S` and `T`, could represent the **same original text**.

Rules:

- Letters represent characters that were successfully recognized.
- A number represents that many unreadable or unknown characters.

For example:

```text
"a2b"
```

represents a four-character string where:

- position 1 is `a`
- positions 2 and 3 are unknown
- position 4 is `b`

The goal is to determine whether `S` and `T` can describe the same original string.

#### Simple Explanation

Letters mean:

> “We definitely know this character.”

Numbers mean:

> “There are this many characters here, but OCR could not read them.”

For example:

```text
a2b
```

means the original text has 4 characters:

```text
a ? ? b
```

And:

```text
1a1b
```

means:

```text
? a ? b
```

These two **could** represent the same original text, for example:

```text
a a x b
```

### Solution

```js
function solution(S, T) {
    let i = 0;
    let j = 0;

    let sIndex = 0;
    let tIndex = 0;

    const n = S.length;
    const m = T.length;

    while (i < n || j < m) {
        // Both strings currently refer to the same
        // position in the original text.
        if (sIndex === tIndex) {
            if (i < n && isDigit(S[i])) {
                let num = 0;

                while (i < n && isDigit(S[i])) {
                    num = num * 10 + Number(S[i]);
                    i++;
                }

                sIndex += num;
            } else if (j < m && isDigit(T[j])) {
                let num = 0;

                while (j < m && isDigit(T[j])) {
                    num = num * 10 + Number(T[j]);
                    j++;
                }

                tIndex += num;
            } else if (i < n && j < m) {
                // Both have literal characters at the same position.
                if (S[i] !== T[j]) {
                    return false;
                }

                i++;
                j++;
                sIndex++;
                tIndex++;
            } else {
                return false;
            }
        }

        // S is behind T in the original text.
        else if (sIndex < tIndex) {
            if (i >= n) {
                return false;
            }

            if (isDigit(S[i])) {
                let num = 0;

                while (i < n && isDigit(S[i])) {
                    num = num * 10 + Number(S[i]);
                    i++;
                }

                sIndex += num;
            } else {
                // T skipped this position as an unknown character.
                i++;
                sIndex++;
            }
        }

        // T is behind S in the original text.
        else {
            if (j >= m) {
                return false;
            }

            if (isDigit(T[j])) {
                let num = 0;

                while (j < m && isDigit(T[j])) {
                    num = num * 10 + Number(T[j]);
                    j++;
                }

                tIndex += num;
            } else {
                // S skipped this position as an unknown character.
                j++;
                tIndex++;
            }
        }
    }

    return sIndex === tIndex;
}

function isDigit(char) {
    return char >= "0" && char <= "9";
}
```

### Test Cases

| `S`     | `T`      | Expected | Why                                                                                                   |
| ------- | -------- | -------: | ----------------------------------------------------------------------------------------------------- |
| `"a2b"` | `"1a1b"` |   `true` | The known characters do not conflict and both expand to length 4.                                     |
| `"a2c"` | `"a2d"`  |  `false` | `c` and `d` occur at the same absolute position.                                                      |
| `"2a"`  | `"a2"`   |   `true` | The `a` characters occur in different positions, but the other string has an unknown character there. |
| `"2a"`  | `"2b"`   |  `false` | `a` and `b` conflict at the same absolute position.                                                   |
| `"10"`  | `"5a4"`  |   `true` | Both expand to length 10; the fully unknown string can contain `a`.                                   |
| `"a2"`  | `"a3"`   |  `false` | They expand to different total lengths: 3 and 4.                                                      |
| `"12"`  | `"3a8"`  |   `true` | Tests parsing a multi-digit number; both expand to length 12.                                         |
| `"abc"` | `"abd"`  |  `false` | The literal characters conflict at the final position.                                                |

#### Runnable Validation

```js
console.assert(solution("a2b", "1a1b") === true);
console.assert(solution("a2c", "a2d") === false);
console.assert(solution("2a", "a2") === true);
console.assert(solution("2a", "2b") === false);
console.assert(solution("10", "5a4") === true);
console.assert(solution("a2", "a3") === false);
console.assert(solution("12", "3a8") === true);
console.assert(solution("abc", "abd") === false);
```

#### Key Idea

Use two kinds of pointers:

- `i` and `j` track positions inside the compressed strings.
- `sIndex` and `tIndex` track positions inside the hypothetical original text.

When `sIndex === tIndex`, literal characters must match if both strings contain letters at that position.

When one original-text index is ahead of the other, the lagging compressed string is advanced until both positions align again.

### Complexity

Each character in `S` and `T` is processed at most once.

- **Time:** `O(S.length + T.length)`
- **Space:** `O(1)`
