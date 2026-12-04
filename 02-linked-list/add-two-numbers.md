# 2. Add Two Numbers

- **Difficulty:** Medium
- **Topic:** Linked List
- **Language:** Python 3
- **Status:** Accepted ✅

## Approach

I used a dummy node to build the result linked list.

- Traverse both linked lists together.
- Add their values along with the carry.
- Store the last digit in a new node.
- Update carry for the next addition.
- Continue until both lists and carry are empty.
- Return `dummy.next` as the result.

## Example

**Input:** `l1 = [2,4,3], l2 = [5,6,4]`

**Output:** `[7,0,8]`

**Explanation:** `342 + 465 = 807`

## Complexity

- **Time:** O(max(N, M))
- **Space:** O(max(N, M))

[Problem Link](https://leetcode.com/problems/add-two-numbers/)