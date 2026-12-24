# Recursion — Basics

Learning notes based on the Striver A2Z DSA Sheet and the TakeUForward recursion article.

## Learning resource

- [Recursion Explained: Basics, Call Stack and Examples](https://takeuforward.org/blogs/data-structure-and-algorithm/recursion-and-backtracking/recursion-explained-basics-call-stack-and-examples?source=strivers-a2z-dsa-sheet)

## What I studied

- Read the recursion basics article, including the call stack.
- Practised three basic recursion problems from Striver.
- The three problem names were not all recorded in this session, so they are not guessed here.
- **Sum of Array Elements II** was completed, based on your confirmation. Platform submission/acceptance was not confirmed.

## Core ideas to revise

### 1. Base case

The condition that stops recursive calls. Without a reachable base case, recursion can continue until a stack overflow occurs.

### 2. Recursive call

A method calls itself with a smaller or simpler input so that it moves toward the base case.

### 3. Call stack

Each recursive call gets its own stack frame containing its local variables and execution state. When the base case returns, calls finish in reverse order.

## Problem: Sum of Array Elements II

**Task:** Find the sum of all elements in an integer array using recursion.

Example:

```text
nums = [1, 2, 3]
answer = 1 + 2 + 3 = 6
```

### Intuition

Use an index to represent the current element. Add the current element to the sum of the remaining elements.

```text
sum(i) = nums[i] + sum(i + 1)
```

### Java solution — index-based recursion

```java
class Solution {
    public int arraySum(int[] nums) {
        return arraySum(nums, 0);
    }

    public int arraySum(int[] nums, int i) {
        if (i == nums.length) {
            return 0;
        }

        return nums[i] + arraySum(nums, i + 1);
    }
}
```

The two `arraySum` methods demonstrate **method overloading**: they have the same name but different parameter lists. The public method starts recursion at index `0`; the overloaded method carries the changing index.

### Dry run

For `[1, 2, 3]`:

| Call | Calculation | Returns |
|---|---|---:|
| `arraySum(nums, 3)` | Base case | 0 |
| `arraySum(nums, 2)` | 3 + 0 | 3 |
| `arraySum(nums, 1)` | 2 + 3 | 5 |
| `arraySum(nums, 0)` | 1 + 5 | 6 |

### Complexity

- Time: `O(n)` — each array element is processed once.
- Auxiliary space: `O(n)` — recursive call stack.

### Mistakes and reminders from the attempt

- Java arrays use `nums.length`, not `nums.length()`.
- For an array of length `n`, valid indices are `0` through `n - 1`; `nums[n]` is out of bounds.
- A recursive call must pass the array and updated index, not a single element when the method expects an array.
- A local index declared inside the original method resets on every recursive call. Pass the changing index as a parameter.
- The base case `i == nums.length` returns `0`, because no elements remain to add.

### Status

- Recursion article: read.
- Three basic Striver recursion exercises: practised (only Sum of Array Elements II is named in the recorded session).
- Sum of Array Elements II: completed based on your confirmation; platform submission/acceptance not confirmed.
