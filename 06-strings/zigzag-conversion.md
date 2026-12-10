# 6. Zigzag Conversion

- **Difficulty:** Medium
- **Topic:** Strings, Simulation
- **Language:** Python 3
- **Status:** To be updated

## Approach

I used a simulation approach to arrange characters in a zigzag pattern.

- Create a separate string for each row.
- Traverse the input string character by character.
- Move down through the rows, then move up.
- Change direction at the first and last rows.
- Join all rows to get the final converted string.

## Example

**Input:** `s = "PAYPALISHIRING", numRows = 3`

**Output:** `"PAHNAPLSIIGYIR"`

## Complexity

- **Time:** O(N)
- **Space:** O(N)

[Problem Link](https://leetcode.com/problems/zigzag-conversion/)