
# Two Sum

## Problem Details
- **LeetCode Number:** 1
- **Difficulty:** Easy
- **Topic:** Array, Hash Map
- **Language:** Python 3
- **Status:** Accepted

## Problem Statement
Given an array of integers `nums` and an integer `target`, return the indices of the two numbers that add up to the target.

## Example

**Input:**
```python
nums = [2, 7, 11, 15]
target = 9
```

**Output:**
```python
[0, 1]
```

**Explanation:**
Because nums[0] + nums[1] == 9.

## Approach
1. Create an empty dictionary named `seen`.
2. Iterate through the array using `enumerate()`.
3. Calculate the difference: `target - num`.
4. Check whether the difference exists in the dictionary.
5. If it exists, return both indices.
6. Otherwise, store the current number and its index.

## Complexity Analysis
- **Time Complexity:** O(n)
- **Space Complexity:** O(n)

## Result
Accepted on LeetCode.
