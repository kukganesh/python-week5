# Day 32 Notes - Wednesday 30 Dec 2026

Week 5, day 4. Last day of the trip. A quick phone problem.

## What I did

| Block | Done |
|---|---|
| LeetCode partial redo | #206 Reverse Linked List, typed on the phone |
| GitHub | Pushed the file for the day |
| Moved | #739 Daily Temperatures moved to after the trip |

## New things I learned

- **Reverse a list with three variables.** `prev = None` and `curr = head`. In the loop: save `nxt = curr.next`, point `curr.next = prev`, then move forward with `prev = curr` and `curr = nxt`. When `curr` is `None`, `prev` is the new head.
- **Save the next node first.** If `curr.next` is overwritten before it is saved, the rest of the list is lost.
- **Keeping the streak matters more than the size of the problem.** Short problems on the phone kept the commit graph unbroken for three days.

## LeetCode today

| # | Problem | Idea |
|---|---|---|
| 206 | Reverse Linked List (partial redo) | `prev`, `curr`, `nxt` in a loop, return `prev` |

## Mistakes today

| Mistake | Fix |
|---|---|
| None recorded | Save `curr.next` before changing the pointer |

## Remarks

- Partial redo, so no tracker change.
- Back home on Thursday, so the redo schedule resumes with #543.

## Still confusing / to revisit

- #739 and #42 are owed as full cold redos.
