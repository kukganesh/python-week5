# Day 30 Notes - Monday 28 Dec 2026

Week 5, day 2. First day of the trip. A short phone session to keep the streak going.

## What I did

| Block | Done |
|---|---|
| LeetCode partial redo | #112 Path Sum, typed on the phone, with a three-case plan given first (so not a cold redo) |
| GitHub | Pushed the file for the day |

## New things I learned

- **Path Sum has three cases.** An empty node returns `False`. A leaf (no left and no right child) returns whether `node.val == targetSum`. Anything else subtracts `node.val` from `targetSum` and returns `True` if either child's path works (`or`).
- **A leaf is not the same as `None`.** `None` is a missing child, and it must not count as the end of a path. Only a node with no children is the end.
- **Subtract as you go.** Carrying `targetSum - node.val` down means the leaf check is a single comparison.

## LeetCode today

| # | Problem | Idea |
|---|---|---|
| 112 | Path Sum (partial redo) | None is False, a leaf compares with `targetSum`, otherwise `or` of the two children with a smaller target |

## Mistakes today

| Mistake | Fix |
|---|---|
| Earlier attempts treated `None` as the end of a path, and compared the leaf with 0 | Check the leaf first, and compare with `node.val` |

## Remarks

- This does not count as a redo in the tracker, because the plan was given beforehand. A fully cold redo is scheduled for Sun 3 Jan.
- Five minutes on a phone is enough for a short tree problem.

## Still confusing / to revisit

- #42 Trapping Rain Water: the idea is clear, but the code is still to do.
