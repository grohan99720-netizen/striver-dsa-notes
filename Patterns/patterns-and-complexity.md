# DSA Patterns and Complexity — Quick Revision

Use this file as a compact revision reference. Add a pattern here when it is encountered in a problem; keep problem-specific explanations in their topic files.

## 1. Array Traversal

**When to use:** Visit every element once to calculate a sum, count items, find a value, or validate a condition.

**Algorithm:**
1. Initialize the required answer or state.
2. Loop from index `0` while `i < n`.
3. Process `arr[i]`.
4. Return the answer.

```java
int sum = 0;
for (int i = 0; i < arr.length; i++) {
    sum += arr[i];
}
```

- **Time:** O(n).
- **Auxiliary space:** O(1), if only a few variables are used.

## 2. Two Pointers — Opposite Ends

**When to use:** Reverse an array/list or compare elements from both ends, such as a basic palindrome check.

**Algorithm:**
1. Initialize `i = 0` and `j = n - 1`.
2. Continue while `i < j`.
3. Swap the two elements (for reversal), or compare them (for palindrome checking).
4. Move `i++` and `j--`.
5. For palindrome checking, return false immediately on a mismatch.

```java
int i = 0;
int j = s.length() - 1;

while (i < j) {
    if (s.charAt(i) != s.charAt(j)) {
        return false;
    }
    i++;
    j--;
}
return true;
```

- **Time:** O(n).
- **Auxiliary space:** O(1) when using `charAt()` or in-place swapping.
- **Reminder:** Calling `toCharArray()` creates an additional O(n) array.

## 3. Prefix Sum / Running Sum

**When to use:** A result at each index depends on the sum of all elements up to that index.

**Algorithm:**
1. Initialize `sum = 0`.
2. Traverse from left to right.
3. Add the current element to `sum`.
4. Store `sum` as the result for the current index.

- **Time:** O(n).
- **Auxiliary space:** O(n) if a separate result array is created; O(1) extra space if modifying the input array is allowed.

## 4. Frequency Counting

**When to use:** Count occurrences, compare character composition, or find values with highest/lowest frequency.

**HashMap version:**

```java
HashMap<Character, Integer> map = new HashMap<>();
for (int i = 0; i < s.length(); i++) {
    char ch = s.charAt(i);
    map.put(ch, map.getOrDefault(ch, 0) + 1);
}
```

**Fixed-size array version for lowercase English letters:**

```java
int[] hash = new int[26];
for (int i = 0; i < s.length(); i++) {
    hash[s.charAt(i) - 'a']++;
}
```

- Use a fixed-size array when the value range is small and known.
- Use a HashMap when the keys/range are not conveniently represented by a small fixed array.
- For anagrams, compare lengths first, increment counts from one string, decrement using the other string, then check that every count is zero.
- For highest/lowest frequency, count first and then traverse the actual stored frequencies. Do not treat absent values as having frequency zero.

- **Time:** Usually O(n) expected with a hash map, or O(n + k) when processing k distinct values.
- **Auxiliary space:** O(k), where k is the number of distinct values. A fixed-size count array uses O(1) relative to input size when its size is fixed.

## 5. HashMap — Basic Operations

**When to use:** Store a relationship between keys and values, such as character frequencies or character mappings.

```java
HashMap<Character, Integer> freq = new HashMap<>();
freq.put('a', 1);                   // insert or update
freq.get('a');                      // returns 1
freq.getOrDefault('b', 0);          // returns 0 if b is absent
freq.containsKey('a');              // returns true
freq.remove('a');                   // removes the key
freq.keySet();                      // all unique keys
```

**Important points:**
- A map stores key-value pairs.
- Keys are unique. Putting an existing key again replaces its old value.
- `containsKey(key)` returns a boolean.
- `get(key)` returns the value, or null if the key is absent (assuming null values are not being stored).
- `getOrDefault(key, defaultValue)` returns the stored value or the supplied default.
- `keySet()` gives the unique keys; it does not guarantee alphabetical or insertion order.
- `new ArrayList<>(map.keySet())` copies those keys into a list that can be sorted.

## 6. Bidirectional Mapping

**When to use:** Check whether two sets of values have a consistent one-to-one correspondence, as in Isomorphic Strings.

**Algorithm:**
1. Maintain map A→B and map B→A.
2. For each paired item, if both keys are new, store both directions.
3. Otherwise, verify that both existing mappings match.
4. If either direction conflicts, reject the input.

**Why two maps?** A one-way map would allow two different source characters to map to the same target character.

- **Time:** O(n) expected for n items.
- **Auxiliary space:** O(k), where k is the number of distinct mapped values.

## 7. Longest Common Prefix — Compare Columns

**When to use:** Find the longest starting sequence shared by every string.

**Algorithm:**
1. Use the first string as the reference.
2. For each index in the first string, compare that position in every other string.
3. Before using `charAt(j)`, check that `j < str[i].length()`.
4. Stop at the first mismatch or when any string ends.
5. Keep the matched characters in a StringBuilder.

- **Time:** O(n × m), where n is the number of strings and m is the reference string length.
- **Auxiliary space:** O(m) for the resulting prefix.

## 8. Right-to-Left Scan — Largest Odd Prefix

**When to use:** Find the largest odd-valued prefix of a digit string.

**Observation:** An integer is odd when its final digit is odd. The rightmost odd digit gives the longest valid prefix.

**Algorithm:**
1. Scan from the last character toward the beginning.
2. Stop at the first odd digit.
3. Skip leading zeros in the prefix.
4. Return the substring ending just after the odd digit.
5. If no odd digit exists, return an empty string.

- **Time:** O(n).
- **Auxiliary space:** O(1), excluding the returned substring.

## 9. String Rotation — Concatenate and Search

**When to use:** Check whether one string is a rotation of another.

**Observation:** If `goal` is a rotation of `s`, it must occur in `s + s`.

**Algorithm:**
1. If the lengths differ, return false.
2. Concatenate the string with itself.
3. Check whether the concatenated string contains `goal`.

```java
if (s.length() != goal.length()) {
    return false;
}
return (s + s).contains(goal);
```

- **Auxiliary space:** O(n) for the concatenated string.
- **Time:** Depends on substring-search implementation; do not assume every `contains()` implementation is guaranteed O(n).

## 10. Sorting with a Comparator

**When to use:** Sort objects by a custom rule, such as frequency descending and then alphabetical order.

**Copy unique HashMap keys into a sortable list:**

```java
ArrayList<Character> list = new ArrayList<>(map.keySet());
```

**Frequency descending only (ties may be in either order):**

```java
list.sort((a, b) -> map.get(b) - map.get(a));
```

**Frequency descending, then alphabetical order:**

```java
list.sort((a, b) -> {
    if (!map.get(a).equals(map.get(b))) {
        return map.get(b) - map.get(a);
    }
    return a - b;
});
```

**Comparator result:**
- Negative: first argument comes before the second.
- Positive: second argument comes before the first.
- Zero: the two items are equal according to the comparator.

**Important distinction:** Sorting unique keys only sorts the distinct characters. To build a full frequency-sorted string, append each character as many times as its stored frequency.

- **Time:** O(k log k) to sort k unique characters.
- **Auxiliary space:** O(k) for the list, apart from the map and output.

## 11. Build a String with StringBuilder

**When to use:** Repeatedly append characters or strings without creating a new String on every concatenation.

```java
StringBuilder sb = new StringBuilder();

for (char ch : list) {
    for (int i = 0; i < map.get(ch); i++) {
        sb.append(ch);
    }
}

String answer = sb.toString();
```

- `append(ch)` adds a character.
- `toString()` converts the builder into a String.
- `list.toString()` is different: it produces a display form such as `[e, r, t]`, including brackets and separators.
- **Time:** O(n) to append n output characters.
- **Auxiliary space:** O(n) for the builder/output.

## 12. Euclidean Algorithm — GCD

**When to use:** Find the greatest common divisor of two integers.

**Algorithm:**
1. While `b != 0`, calculate `r = a % b`.
2. Set `a = b` and `b = r`.
3. When `b == 0`, return `a`.

- **Time:** O(log(min(a, b))) for positive inputs.
- **Auxiliary space:** O(1) in the iterative version.

## 13. LCM Using GCD

**Formula:** `LCM(a, b) = (a / GCD(a, b)) * b` for nonzero inputs; use an absolute value if negative inputs are allowed.

- **Time:** O(log(min(a, b))) because of GCD.
- **Auxiliary space:** O(1) with an iterative GCD.
- **Overflow reminder:** Divide before multiplying.

## 14. Basic Prime Checking

**Beginner algorithm:** For `n > 1`, try divisors from `2` through `n - 1`. If any divides evenly, it is not prime; otherwise it is prime.

- **Time:** O(n) for one candidate using this basic version.
- **Auxiliary space:** O(1).
- **Later optimization:** Checking only up to the square root reduces the time. Learn and use it when comfortable.

---

# General Time Complexity

Time complexity describes how the number of operations grows as input size `n` grows. It is not the exact time in seconds.

| Complexity | Common name | Typical example |
|---|---|---|
| O(1) | Constant | Array index access |
| O(log n) | Logarithmic | Binary search |
| O(n) | Linear | One traversal |
| O(n log n) | Linearithmic | Efficient comparison sorting |
| O(n²) | Quadratic | Two nested loops over n |
| O(n³) | Cubic | Three nested loops over n |
| O(2ⁿ) | Exponential | Some subset/backtracking algorithms |
| O(n!) | Factorial | Generating all permutations |

## How to estimate time complexity

- One loop over n elements is usually O(n).
- Two independent consecutive loops are O(n + n) = O(n).
- A loop inside another loop, each running n times, is usually O(n²).
- If the input is repeatedly divided by 2, the number of steps is usually O(log n).
- Consecutive parts are added; nested parts are multiplied.
- Ignore constant factors and lower-order terms: O(3n + 5) becomes O(n).
- Always inspect loop bounds and input changes; nested loops are not automatically O(n²).

# General Space Complexity

Space complexity describes extra memory growth as input size increases.

| Complexity | Typical example |
|---|---|
| O(1) | A fixed number of variables |
| O(n) | A new array or list holding n values |
| O(k) | A map storing k distinct values |
| O(n²) | A two-dimensional n by n table |

## Auxiliary space reminders

- Auxiliary space means extra working memory; clarify whether the returned output is counted.
- A few variables such as `i`, `j`, and `temp` use O(1) auxiliary space.
- A separate result array of n elements uses O(n) space.
- A frequency map can use O(k) space for k distinct values.
- Recursive calls use stack space; for recursion depth n, stack space can be O(n).
- In-place means the input is modified instead of creating another full-size data structure; it usually reduces auxiliary space.

## Quick checklist before submitting

1. Is the loop boundary correct? For an array of length n, valid indices are 0 through n - 1.
2. Are empty and single-element inputs handled?
3. Are duplicates and ties handled according to the statement?
4. Is the required range inclusive or exclusive?
5. Am I storing values when only a count is needed?
6. Can the answer overflow an `int`?
7. Have I stated time and auxiliary space separately?
8. Have I tested the smallest input, repeated characters, and boundary cases?


## 15. Circular Adjacent Comparison — Sorted and Rotated Array

**When to use:** Validate an array where the end and beginning should be treated as neighbors, such as checking whether an array is sorted and rotated.

**Observation:** Count every position where the current value is greater than the next value, including the last-to-first pair. For a non-decreasing sorted array viewed circularly after rotation, there can be at most one such drop.

**Separate-boundary version:**

```java
int drops = 0;

for (int i = 0; i < nums.length - 1; i++) {
    if (nums[i] > nums[i + 1]) {
        drops++;
    }
}

if (nums[nums.length - 1] > nums[0]) {
    drops++;
}

return drops <= 1;
```

**Modulo version:** For a non-empty array, compare `nums[i]` with `nums[(i + 1) % nums.length]` for every index.

- **Time:** O(n).
- **Auxiliary space:** O(1).
- **Pitfalls:** Use strict `>` so duplicates are allowed; the last index is `nums.length - 1`, not `nums.length`; include the circular boundary exactly once.
- **Example:** `[2, 1, 3, 4]` has two drops (`2 > 1` and `4 > 2`), so it is not a valid sorted-and-rotated array.
