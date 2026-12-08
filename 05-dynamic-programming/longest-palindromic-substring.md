# 5. Longest Palindromic Substring

- **Difficulty:** Medium
- **Topic:** Strings, Expand Around Center
- **Language:** Python 3
- **Status:** To be updated

## Approach

I used the Expand Around Center technique to find the longest palindromic substring.

- Check every index as a possible center.
- Expand in both directions while characters match.
- Check both odd and even length palindromes.
- Keep track of the longest palindrome found.
- Return the longest substring.

## Example

**Input:** `s = "babad"`

**Output:** `"bab"`

**Explanation:** `"bab"` and `"aba"` are both valid answers.

## Complexity

- **Time:** O(N²)
- **Space:** O(1)

[Problem Link](https://leetcode.com/problems/longest-palindromic-substring/)