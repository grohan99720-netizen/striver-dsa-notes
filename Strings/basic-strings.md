# Basic Strings

## 1. LeetCode 242 — Valid Anagram

**Link:** https://leetcode.com/problems/valid-anagram/

**Problem:** Given two strings, determine whether one string is an anagram of the other. Anagrams contain exactly the same characters with the same frequencies, possibly in a different order.

**Approach chosen:** Frequency counting.

**Reasoning:**
1. First compare the string lengths. If they differ, they cannot be anagrams.
2. Count the characters in the first string.
3. Traverse the second string and decrease the matching character count.
4. If a required character is missing or its count becomes negative, the strings are not anagrams.
5. If all counts balance, they are anagrams.

**Hints we discussed:** Check lengths before counting; while processing the second string, decrease the stored frequency.

- **Status:** You chose the frequency approach and worked through hints. You said you would implement it while solving the code, so a final Java submission is not recorded here.
- **Pattern:** Frequency counting.
- **Assumption to check:** A fixed-size array such as `int[26]` works only when the input is restricted to lowercase English letters. For a broader character set, choose a suitable map or character-count representation.

## 2. Reverse a String — In-place List Version

**Related LeetCode problem:** [344. Reverse String](https://leetcode.com/problems/reverse-string/)

**Problem:** Reverse the given sequence of characters in place, using constant extra memory.

**Approach:** Two pointers from opposite ends, swapping the characters until the pointers meet.

**Java solution for the List<Character> signature used in our practice:**

```java
import java.util.*;

class Solution {
    public void reverseString(List<Character> s) {
        int i = 0;
        int j = s.size() - 1;

        while (i < j) {
            char temp = s.get(i);
            s.set(i, s.get(j));
            s.set(j, temp);

            i++;
            j--;
        }
    }
}
```

**Dry run:** `[h, e, l, l, o]` → swap h/o → `[o, e, l, l, h]` → swap e/l → `[o, l, l, e, h]`.

- **Time:** O(n) with an ArrayList (or another list with O(1) indexed get/set).
- **Auxiliary space:** O(1), using one temporary character.
- **Important signature note:** LeetCode 344 expects `char[]`, not `List<Character>`. The two-pointer algorithm is the same, but use the exact signature required by the platform. Indexed operations on a LinkedList are not O(1).

## 3. Palindrome Check

**Related LeetCode problem:** [125. Valid Palindrome](https://leetcode.com/problems/valid-palindrome/)

**Problem practiced:** Check whether a string reads the same forward and backward.

**Approach:** Two pointers. Compare the characters at the left and right ends. If any pair differs, return `false`; otherwise move both pointers inward. If all pairs match, return `true`.

**Space-efficient Java version for the basic palindrome-check task:**

```java
class Solution {
    public boolean palindromeCheck(String s) {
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
    }
}
```

**Dry run:** `"hannah"`: compare h/h, a/a; the pointers meet at n, so return `true`.

- **Time:** O(n).
- **Auxiliary space:** O(1) with `charAt()`.
- **Code detail learned:** Java method name is `toCharArray()` (capital T and A). The original attempt used a character array; that also works, but creates O(n) extra space.
- **Platform distinction:** LeetCode 125 ignores non-alphanumeric characters and letter case. The basic palindrome-check version practiced here compares characters exactly, so it is not the full LeetCode 125 specification.
- **Status:** Basic two-pointer logic was written correctly; the submitted version used `toCharArray()`. The O(1)-space `charAt()` version is recorded as an improvement.

## 4. LeetCode 1903 — Largest Odd Number in String

**Link:** https://leetcode.com/problems/largest-odd-number-in-string/

**Problem:** Return the largest-valued odd-number substring that is a prefix of the input string, without leading zeros. Return an empty string if no odd digit exists.

**Key observation:** A number is odd exactly when its last digit is odd. The largest valid prefix ends at the rightmost odd digit.

**Approach:**
1. Scan from right to left until finding the first odd digit.
2. If its index is `i`, scan from the beginning to skip leading zeros.
3. Return the substring from the first non-zero digit through `i`.
4. If no odd digit is found, return `""`.

**Java solution:**

```java
class Solution {
    public String largeOddNum(String s) {
        int i = s.length() - 1;

        while (i >= 0) {
            if ((s.charAt(i) - '0') % 2 != 0) {
                int start = 0;

                while (start <= i && s.charAt(start) == '0') {
                    start++;
                }

                return s.substring(start, i + 1);
            }
            i--;
        }

        return "";
    }
}
```

**Dry runs:**
- `"35420"`: scan past 0, 2, 4; rightmost odd digit is 5 → return `"35"`.
- `"00052"`: rightmost odd digit is 5; skip leading zeros → return `"5"`.
- `"4206"`: no odd digit → return `""`.

- **Time:** O(n).
- **Auxiliary space:** O(1), excluding the returned substring.
- **Mistake corrected:** When an odd digit is found, return immediately; do not decrement the pointer. Use `substring(start, i + 1)` because the ending index is exclusive.
- **Status:** Solution logic was completed together; independent platform acceptance was not confirmed.
- **Pattern:** Right-to-left scan + prefix extraction + leading-zero removal.

## 5. LeetCode 14 — Longest Common Prefix

**Link:** https://leetcode.com/problems/longest-common-prefix/

**Problem:** Find the longest prefix shared by every string in an array. Return `""` if there is no common prefix.

**Approach used:** Use the first string as the reference. For each character index in the first string, compare that character with the character at the same index in every other string. Stop at the first mismatch or when a string ends.

**Java solution using nested while loops and StringBuilder:**

```java
class Solution {
    public String longestCommonPrefix(String[] str) {
        if (str.length == 0) return "";

        int j = 0;
        StringBuilder sb = new StringBuilder();

        while (j < str[0].length()) {
            boolean match = true;
            int i = 1;

            while (i < str.length) {
                if (j >= str[i].length() ||
                    str[0].charAt(j) != str[i].charAt(j)) {
                    match = false;
                    break;
                }
                i++;
            }

            if (!match) {
                break;
            }

            sb.append(str[0].charAt(j));
            j++;
        }

        return sb.toString();
    }
}
```

**Dry run:** `["flower", "flow", "flight"]`: index 0 matches (f), index 1 matches (l), index 2 differs (o vs i) → return `"fl"`.

- **Time:** O(n × m), where n is the number of strings and m is the length of the first string.
- **Auxiliary space:** O(m) for the StringBuilder/output.
- **Mistakes/pitfalls discussed:** Use `charAt()` with lowercase c; valid array indexes stop at `str.length - 1`; check `j < str[i].length()` before accessing a character; convert the builder using `sb.toString()`.
- **Status:** The nested-loop approach and complete solution were discussed. An independent accepted submission was not confirmed.
- **Pattern:** Compare columns (same character index) across all strings.

## 6. LeetCode 205 — Isomorphic Strings

**Link:** https://leetcode.com/problems/isomorphic-strings/

**Problem:** Determine whether characters in one string can be consistently replaced to produce the other string, with a one-to-one mapping.

**Key observation:** A mapping must work in both directions. Checking only `s → t` would incorrectly allow two different characters to map to the same target character.

**Approach:** Use two HashMaps:
- `map1`: character from `s` → character from `t`.
- `map2`: character from `t` → character from `s`.

For each pair of characters:
1. If both are new, store both mappings.
2. Otherwise, verify that both existing mappings match the current pair.
3. If either mapping conflicts, return `false`.

**Java solution:**

```java
import java.util.*;

class Solution {
    public boolean isIsomorphic(String s, String t) {
        if (s.length() != t.length()) {
            return false;
        }

        HashMap<Character, Character> map1 = new HashMap<>();
        HashMap<Character, Character> map2 = new HashMap<>();

        for (int i = 0; i < s.length(); i++) {
            char a = s.charAt(i);
            char b = t.charAt(i);

            if (!map1.containsKey(a) && !map2.containsKey(b)) {
                map1.put(a, b);
                map2.put(b, a);
            } else {
                if (map1.get(a) == null || map1.get(a) != b ||
                    map2.get(b) == null || map2.get(b) != a) {
                    return false;
                }
            }
        }

        return true;
    }
}
```

**Dry run:** `s = "egg"`, `t = "add"`: store e→a and a→e, then g→d and d→g. The final g/d pair matches both stored mappings → `true`.

**Counterexample:** `"ab"` and `"cc"` are not isomorphic because a and b would both map to c.

- **Time:** O(n) expected.
- **Auxiliary space:** O(k), where k is the number of distinct characters stored (bounded by the character set).
- **HashMap basics learned:** `put(key, value)` inserts or updates; `get(key)` retrieves a value (or null when absent); `containsKey(key)` checks whether a key exists. Putting an existing key replaces its previous value.
- **Status:** HashMap concepts and the two-way mapping logic were practised through questions. The complete solution was shown, but an independent implementation or accepted submission was not confirmed.
- **Pattern:** Bidirectional mapping / one-to-one character mapping.

## 7. LeetCode 796 — Rotate String

**Link:** https://leetcode.com/problems/rotate-string/

**Problem:** Determine whether repeatedly moving the first character of `s` to its end can produce `goal`.

**Key observation:** If `goal` is a rotation of `s`, it must appear inside `s + s`. The strings must also have equal lengths.

**Java solution discussed:**

```java
class Solution {
    public boolean rotateString(String s, String goal) {
        if (s.length() != goal.length()) {
            return false;
        }

        return (s + s).contains(goal);
    }
}
```

**Dry run:** `s = "abcde"`; `s + s = "abcdeabcde"`. The string `"cdeab"` occurs inside it, so return `true`.

- **Time:** Depends on the implementation of substring search; the concatenation uses O(n) time and space, and a general worst-case substring search can take more than linear time.
- **Auxiliary space:** O(n) for the concatenated string.
- **Status:** The concatenation observation and solution were discussed. You asked that future problems should not be given as direct solutions unless you explicitly request them; no independent implementation or accepted submission was confirmed.
- **Pattern:** String concatenation + substring search for rotation.

---

## Learning notes

- You practised two pointers for reversing a character list and checking a basic palindrome.
- You practised nested while loops and `StringBuilder` for Longest Common Prefix.
- You learned basic HashMap operations through small exercises before applying two-way character mapping.
- For future problems, start with your own approach. Give syntax or hints when requested; do not reveal the full solution unless explicitly asked.
