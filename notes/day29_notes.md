# Day 29 Notes - Sunday 27 Dec 2026

Week 5, day 1. The tree traversal session: all four ways to walk a tree. Also the Week 4 README and a cleanup of my other READMEs.

## What I did

| Block | Done |
|---|---|
| LeetCode new | #94 (inorder), #144 (preorder), #145 (postorder), #102 (level order) |
| READMEs | Week 4 README written. Removed the leftover placeholder sections from the Week 3 README. Checked my other READMEs |
| Planning | Trip tomorrow for 3 days. One LeetCode a day on the phone and a push to GitHub. The early redos #112, #42 and #739 become the three trip problems |

## New things I learned

- **Three depth-first traversals use the same helper.** The only difference is where `result.append(node.val)` sits: before the two recursive calls is preorder, between them is inorder, after them is postorder. The position of the append is the name.
- **One shared list.** The helper takes `(node, result)` and appends to the same list in every call, so it does not need to return anything.
- **What each order is good for.** Inorder on a binary search tree gives the values in sorted order. Preorder visits a node before its children, so it is useful for copying a tree. Postorder visits children first, so it is what I used for depth and height.
- **Level order is not recursion. It uses a queue.** Put the root in a `deque`. While the queue is not empty, take `size = len(queue)`, pop exactly that many nodes into one level list, and add each node's non-empty children. Then add the level to the answer.
- **Fix the size before the inner loop.** The children added during the loop belong to the next level. `range(size)` only pops the nodes that were there when the level started.
- **The queue holds nodes, not values.** Adding `node.left.val` put a number in the queue, and the next `popleft()` had no `.val`. Add `node.left` and `node.right`, and check that they are not `None` first.
- **`deque.popleft()` is O(1)** and `list.pop(0)` is O(n), so a `deque` is the right queue.
- **A README should have no placeholder text.** Leftover lines like "write 3 or 4 points" or `_fill in_` look unfinished on a public page.

## LeetCode today

| # | Problem | Idea |
|---|---|---|
| 94 | Binary Tree Inorder Traversal | `walk(node, result)`: go left, append, go right |
| 144 | Binary Tree Preorder Traversal | Same helper, append first |
| 145 | Binary Tree Postorder Traversal | Same helper, append last |
| 102 | Binary Tree Level Order Traversal | Queue, fix the level size, add the children as nodes |

## Mistakes today

| Mistake | Fix |
|---|---|
| #102: added `node.left.val` and `node.right.val` to the queue, so the next node was a number with no `.val` | Add the nodes, `node.left` and `node.right` |
| Week 3 README still had the placeholder lines I had never filled in | Removed the empty sections and committed "Update README" |
| Week 2 README still has `_fill in_` for days 8, 9 and 10 | To fix from my old notes |

## Remarks

- Four problems today, and the traversal session is done. The tracker has 95 problems: 66 Easy, 28 Medium and 1 Hard.
- Preorder and postorder took no hint at all after the inorder one. Seeing that only one line moves made them easy.
- #102 is the first problem where a queue replaces recursion. It is worth a cold redo (Fri 15 Jan).
- The early redos of #112, #42 and #739 did not happen today. They are the trip problems instead.

## Plan for the trip (Mon 28 to Wed 30 Dec)

| Day | Problem | Then |
|---|---|---|
| Mon 28 Dec | #112 Path Sum (cold) | Push to GitHub |
| Tue 29 Dec | #42 Trapping Rain Water (cold) | Push to GitHub |
| Wed 30 Dec | #739 Daily Temperatures (cold) | Push to GitHub |

## Redo schedule coming up

| Date | Problem |
|---|---|
| Thu 31 Dec | #543 |
| Fri 1 Jan | #560 |
| Sat 2 Jan | #110 |
| Mon 4 Jan | #15 |
| Tue 5 Jan | #98 |
| Wed 6 Jan | #496 (cold, no clue) |
| Thu 7 Jan | #232 |
| Fri 8 Jan | #70 |
| Sat 9 Jan | #852 |
| Sun 10 Jan | #34 |
| Mon 11 Jan | #150 |
| Wed 13 Jan | #101 |
| Thu 14 Jan | #56 (cold) |
| Fri 15 Jan | #102 |

## Still confusing / to revisit

- Doing a traversal without recursion, with an explicit stack (iterative inorder).
- Ask My Notes: the Dockerfile, then PostgreSQL for per-user notes (after the trip and when my room is free).
- The Week 2 README placeholders for days 8 to 10.
