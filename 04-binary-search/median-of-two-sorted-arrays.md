# 4. Median of Two Sorted Arrays

- **Difficulty:** Hard
- **Topic:** Binary Search, Arrays
- **Language:** Python 3
- **Status:** To be updated

## Approach

I used binary search on the smaller array to find the correct partition between the two arrays.

- Divide both arrays into left and right parts.
- Make sure the left partition has the correct number of elements.
- Check if the partition is valid.
- If not, adjust the binary search range.
- Calculate the median once the correct partition is found.

## Example

**Input:** `nums1 = [1,3], nums2 = [2]`

**Output:** `2.0`

**Explanation:** The merged array would be `[1,2,3]`, so the median is `2`.

## Complexity

- **Time:** O(log(min(m, n)))
- **Space:** O(1)

[Problem Link](https://leetcode.com/problems/median-of-two-sorted-arrays/)