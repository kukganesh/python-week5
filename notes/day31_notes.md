# Day 31 Notes - Tuesday 29 Dec 2026

Week 5, day 3. Second day of the trip. Another short phone session.

## What I did

| Block | Done |
|---|---|
| LeetCode partial redo | #70 Climbing Stairs, typed on the phone |
| GitHub | Pushed the file for the day |

## New things I learned

- **Climbing Stairs is Fibonacci.** The number of ways to reach step `n` is the ways to reach `n-1` plus the ways to reach `n-2`, because the last move was either one step or two.
- **Keep only the last two answers.** Two variables `a` and `b` (steps 1 and 2) and a loop from 3 to `n` does the job in O(n) time and O(1) space. Plain recursion recomputes the same steps and is O(2^n).
- **The idea for #42 Trapping Rain Water.** For each bar, the water above it is the smaller of the tallest bar on its left and the tallest bar on its right, minus its own height. Two arrays (left max and right max) make it O(n).

## LeetCode today

| # | Problem | Idea |
|---|---|---|
| 70 | Climbing Stairs (partial redo) | `a = 1`, `b = 2`, loop from 3 to `n`, shift the two variables |

## Mistakes today

| Mistake | Fix |
|---|---|
| Earlier, a recursive call inside the loop mixed two approaches | The loop only uses plain numbers |

## Remarks

- Partial redo, so no change to the tracker. The cold redo stays on Fri 8 Jan.
- #42 is still owed as a full cold redo.

## Still confusing / to revisit

- Writing #42 from memory (prefix max arrays).
