# Arrays — More Problems Discussed

This file continues the array notes in [array-basics.md](array-basics.md). It records the problems discussed after the initial array basics.

## 1. Reverse an Array

**Problem:** Reverse the elements of an array in place.

**LeetCode reference:** [344. Reverse String](https://leetcode.com/problems/reverse-string/) uses the same two-pointer swapping idea, but its input is a character array. The integer-array problem discussed here is not exactly the same LeetCode signature.

**Approach — two pointers:**
1. Set `i = 0` and `j = n - 1`.
2. While `i < j`, swap `arr[i]` and `arr[j]`.
3. Move `i` forward and `j` backward.
4. Stop when the pointers meet or cross.

```java
class Solution {
    public void reverse(int[] arr, int n) {
        int i = 0;
        int j = n - 1;

        while (i < j) {
            int temp = arr[i];
            arr[i] = arr[j];
            arr[j] = temp;

            i++;
            j--;
        }
    }
}
```

- **Time:** O(n).
- **Auxiliary space:** O(1).
- **Pattern:** Two pointers from opposite ends.
- **Status:** Your submitted code used the correct two-pointer structure. The discussion did not confirm an accepted submission.

## 2. Second Highest Occurring Element

**Problem:** Find the element with the second-highest frequency in an array.

**Approach discussed:** Count the frequency of each distinct value, then identify the highest and second-highest frequencies.

**Important details to verify in the original problem statement:**
- Whether “second highest” means the second distinct frequency.
- What to return when multiple values share a frequency.
- What to return when no second distinct frequency exists.

These tie and edge-case rules matter for hidden tests.

- **Status:** We discussed the logic and a dry run. You reported that the final code failed hidden test cases, so this problem is **not marked complete**. Revisit the exact statement and edge cases before finalizing code.
- **Revision reminder:** Do not assume the second element in a sorted list of frequencies is the answer; first clarify distinct-frequency and tie rules.

## 3. Sum of Highest and Lowest Frequency

**Problem:** Find the sum of the maximum frequency and minimum frequency among the distinct values in the array.

**Approach:**
1. Count the frequency of every distinct value.
2. Traverse the frequency counts.
3. Track the maximum and minimum frequency.
4. Return `maxFreq + minFreq`.

- **Status:** The problem was introduced, but a final implementation and accepted test result were not confirmed.
- **Pitfall:** The minimum is the smallest frequency among values that actually occur, not zero for values absent from the array.


## 4. Reverse an Array II — Return the Reversed Array

**Problem:** Given an integer array, return its elements in reverse order.

**Approach:** Two pointers, one at the beginning and one at the end. Swap the values while the left pointer is smaller than the right pointer.

**Java solution:**

```java
class Solution {
    public int[] reverseArray(int[] nums) {
        int l = 0;
        int r = nums.length - 1;

        while (l < r) {
            int t = nums[l];
            nums[l] = nums[r];
            nums[r] = t;

            l++;
            r--;
        }

        return nums;
    }
}
```

**Dry run:** `[1, 2, 3, 4, 5]`
- Swap indexes 0 and 4 → `[5, 2, 3, 4, 1]`.
- Swap indexes 1 and 3 → `[5, 4, 3, 2, 1]`.
- The pointers meet at index 2, so stop.

- **Time:** O(n), because each pair is swapped once.
- **Auxiliary space:** O(1), because only one temporary variable is used.
- **Your attempt:** Correct. You initialized `l = 0`, `r = nums.length - 1`, swapped `nums[l]` and `nums[r]`, moved both pointers inward, and returned the modified array.
- **Pattern:** Two pointers + in-place swapping.

## 5. Check if the Array Is Sorted II — Non-decreasing Order

**Problem:** Return `true` if an ArrayList of integers is sorted in non-decreasing order; otherwise return `false`. Equal adjacent values are allowed.

**Java solution using ArrayList:**

```java
import java.util.*;

class Solution {
    public boolean isSorted(ArrayList<Integer> nums) {
        for (int i = 0; i < nums.size() - 1; i++) {
            if (nums.get(i) > nums.get(i + 1)) {
                return false;
            }
        }

        return true;
    }
}
```

**Key observation:** An array/list is non-decreasing if no element is greater than the element immediately after it.

**Dry run:** `[1, 2, 2, 3, 5]`
- Compare 1 and 2 → valid.
- Compare 2 and 2 → valid; duplicates are allowed.
- Compare 2 and 3 → valid.
- Compare 3 and 5 → valid.
- No descending adjacent pair exists, so return `true`.

**Unsorted example:** `[1, 3, 2, 4]`. At index 1, `3 > 2`, so return `false`.

- **Time:** O(n).
- **Auxiliary space:** O(1).
- **Your attempt and correction:** Your first comparison used `!=`, which incorrectly rejected equal adjacent values. The correct condition is `nums.get(i) > nums.get(i + 1)`. The loop must use `i < nums.size() - 1`, because the code accesses `i + 1`. Your final code had both conditions correct.
- **ArrayList syntax reinforced:** Use `nums.get(index)` to access an element and `nums.size()` to get the number of elements.
- **Pattern:** Adjacent-element comparison / single traversal.
