# 3. Longest Substring Without Repeating Characters

- **Difficulty:** Medium
- **Topic:** Sliding Window, Hash Set
- **Language:** Python 3
- **Status:** To be updated

## Approach

I used the sliding window technique to find the longest substring without repeating characters.

- Keep track of characters using a set.
- Expand the window by moving the right pointer.
- If a duplicate is found, move the left pointer and remove characters.
- Update the maximum length at each step.

## Example

**Input:** `s = "abcabcbb"`

**Output:** `3`

**Explanation:** The longest substring is `"abc"`.

## Complexity

- **Time:** O(N)
- **Space:** O(min(N, K))

[Problem Link](https://leetcode.com/problems/longest-substring-without-repeating-characters/)