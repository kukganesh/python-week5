# Day 33 Notes - Thursday 31 Dec 2026

Week 5, day 5. Back home after the trip. A light evening.

## What I did

| Block | Done |
|---|---|
| LeetCode redo | #543 Diameter of Binary Tree, after a small hint about the one-pass shape |
| Planning | Catch-up plan for the redos I missed on the trip |

## New things I learned

- **One function, two jobs.** `depth(node)` returns the height of the subtree, and at every node it also updates `self.best` with `left + right`, the longest path that bends at that node. The answer is `self.best` after one pass. Calling `depth` again from inside `depth` at every node is O(n²).
- **Same pattern as #110.** In Balanced Binary Tree, the helper returns the height or `-1`. In Diameter, it returns the height and records the best. Both avoid redoing work at every node.
- **Counting edges, not nodes.** The diameter is the number of edges on the path, so `left height + right height` is correct without adding 1.

## LeetCode today

| # | Problem | Idea |
|---|---|---|
| 543 | Diameter of Binary Tree (redo) | One pass. `depth` returns `1 + max(left, right)` and updates `self.best` |

## Mistakes today

| Mistake | Fix |
|---|---|
| Needed a hint to recall the one-pass shape | Next redo (Sun 17 Jan) must be fully cold |

## Remarks

- Tracker: 95 problems (66 Easy, 28 Medium, 1 Hard). No new problems since Day 29, only redos.
- Owed from the trip: full cold redos of #42 and #739.

## Still confusing / to revisit

- Writing one-pass tree functions without a hint.
