# LeetCode Tracker

**Language:** C++ | **Plan:** 4 weeks, 2 problems/day, 5 days/week, Day 6 = redo, Day 7 = rest

**Daily routine**
1. Struggle 20-30 min before any hint
2. Write time + space complexity
3. Add a one-line pattern note
4. Redo from scratch on Day 6 (tick the Redo box only when solved without looking)

---

## Week 1: Arrays and Hashing

| Day | # | Problem | Done | Date | Complexity | Pattern note | Redo |
|---|---|---|---|---|---|---|---|
| 1 | 1 | Two Sum | [yes] |10/12/2026 |O(n)(T & S) |Hashing & complement lookup | [ yes] |
| 1 | 217 | Contains Duplicate | [yes ] |10/12/26 | O(n)(T & S)| Hashing| [ yes] |
| 2 | 242 | Valid Anagram | [yes] |11/12/2026 |T O(n) & S O(1) |Frequency counting(Hashing) | [yes ] |
| 2 | 49 | Group Anagrams | [yes] |11/12/2026 |T O(n.k logk) & S O(n.k)|Hashing | [yes ] |
| 3 | 121 | Best Time to Buy and Sell Stock | [ yes] |12/12/2026 |T O(n) & S O(1) |Running Minimum Tracking | [yes ] |
| 3 | 53 | Maximum Subarray | [yes] |12/12/2026 |T O(n) & S O(1) |Kadane's Algorithm | [yes] |
| 4 | 238 | Product of Array Except Self | [yes] |13/12/2026 |T O(n) & S O(1)|prefix and suffix sum calculation | [Yes] |
| 4 | 347 | Top K Frequent Elements | [yes] |13/12/2026 |T O(n) & S O(1) |Hash Map+Bucket Sort | [yes] |
| 5 | 125 | Valid Palindrome | [yes] |14/12/2026|T O(n) & S (1)|Two pointers | [No] |
| 5 | 3 | Longest Substring Without Repeating Characters | [yes] |14/12/2026 |T O(n) & S O(min(m,n)) |Sliding Window+Hashing | [ yes] |

## Week 2: Two Pointers, Stack, Binary Search

| Day | # | Problem | Done | Date | Complexity | Pattern note | Redo |
|---|---|---|---|---|---|---|---|
| 1 | 167 | Two Sum II | [yes] |16/12/26 |T O(n) & S O(1) |Two pointers| [NO] |
| 1 | 15 | 3Sum | [yes] |16/12/26 |T O(n^2) & S O(1) |sort+fix elements+two pointers | [YES] |
| 2 | 11 | Container With Most Water | [yes] |17/12/2026 |T O(n) & S O(1) |Two pointers| [YES] |
| 2 | 20 | Valid Parentheses | [yes] |17/12/2026 |T O(n) & S O(n) |Stacks(LIFO)| [NO] |
| 3 | 155 | Min Stack | [YES] |18/12/26|T O(1) & S (n) |Monotonic Min stack | [Yes] |
| 3 | 739 | Daily Temperatures | [YES] |18/12/2026|T O(n) & S (n)|Monotonic Decreasing Stack| [YES] |
| 4 | 704 | Binary Search | [ ] | | | | [ ] |
| 4 | 33 | Search in Rotated Sorted Array | [ ] | | | | [ ] |
| 5 | 153 | Find Minimum in Rotated Sorted Array | [ ] | | | | [ ] |
| 5 | 875 | Koko Eating Bananas | [ ] | | | | [ ] |

## Week 3: Linked Lists and Trees

| Day | # | Problem | Done | Date | Complexity | Pattern note | Redo |
|---|---|---|---|---|---|---|---|
| 1 | 206 | Reverse Linked List | [ ] | | | | [ ] |
| 1 | 21 | Merge Two Sorted Lists | [ ] | | | | [ ] |
| 2 | 141 | Linked List Cycle | [ ] | | | | [ ] |
| 2 | 19 | Remove Nth Node From End of List | [ ] | | | | [ ] |
| 3 | 226 | Invert Binary Tree | [ ] | | | | [ ] |
| 3 | 104 | Maximum Depth of Binary Tree | [ ] | | | | [ ] |
| 4 | 100 | Same Tree | [ ] | | | | [ ] |
| 4 | 98 | Validate Binary Search Tree | [ ] | | | | [ ] |
| 5 | 102 | Binary Tree Level Order Traversal | [ ] | | | | [ ] |
| 5 | 235 | Lowest Common Ancestor of a BST | [ ] | | | | [ ] |

## Week 4: Graphs, Intro DP, Backtracking

| Day | # | Problem | Done | Date | Complexity | Pattern note | Redo |
|---|---|---|---|---|---|---|---|
| 1 | 200 | Number of Islands | [ ] | | | | [ ] |
| 1 | 733 | Flood Fill | [ ] | | | | [ ] |
| 2 | 133 | Clone Graph | [ ] | | | | [ ] |
| 2 | 994 | Rotting Oranges | [ ] | | | | [ ] |
| 3 | 207 | Course Schedule | [ ] | | | | [ ] |
| 3 | 78 | Subsets | [ ] | | | | [ ] |
| 4 | 70 | Climbing Stairs | [ ] | | | | [ ] |
| 4 | 198 | House Robber | [ ] | | | | [ ] |
| 5 | 322 | Coin Change | [ ] | | | | [ ] |
| 5 | 39 | Combination Sum | [ ] | | | | [ ] |

---

## Pattern cheat sheet (fill as you learn)

| Trigger in the problem | Pattern |
|---|---|
| Sorted array + pair/target | Two pointers |
| Need fast lookup / counting | Hash map |
| Contiguous subarray/substring | Sliding window |
| Sorted or monotonic search space | Binary search |
| Shortest path, unweighted grid | BFS |
| Explore all paths / components | DFS |
| "Number of ways" / "min/max cost" | DP |
| Generate all combinations | Backtracking |
