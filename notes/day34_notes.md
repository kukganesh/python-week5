# Day 34 Notes - Friday 1 Jan 2027

Week 5, day 6. A cold redo and a recap session of everything so far.

## What I did

| Block | Done |
|---|---|
| LeetCode redo | #560 Subarray Sum Equals K |
| Recap | A recap and Q&A session: what the 4-month plan is, what I built in weeks 1 to 5, and what is next |

## New things I learned

- **The plan in one line.** A 4-month roadmap (Python, backend and AI) with three daily tracks: DSA with scheduled redos, projects with a README and a live link, and notes with a daily commit.
- **Where I am.** Day 34 of about 120, week 5. About 95 problems solved, two projects live (Expense Tracker API on Render and the React frontend on Vercel), and Ask My Notes, a RAG app on a local model, with tests and a README.
- **Subarray Sum Equals K.** Prefix sums with a dictionary of counts, starting with `{0: 1}`. At each step, add `d[total - k]` to the answer first, then record `total`. A sliding window fails when the array has negative numbers.
- **Feeling slow is normal on a long plan.** The tracker and the commit history show the real pace.

## LeetCode today

| # | Problem | Idea |
|---|---|---|
| 560 | Subarray Sum Equals K (redo) | Prefix sum plus a dictionary of counts |

## Mistakes today

| Mistake | Fix |
|---|---|
| None recorded | Look up `total - k` before recording `total` |

## Remarks

- #560 now has four redos. Next redo: Mon 18 Jan.
- The recap will continue as a mix of questions from me and questions to me.

## Redo schedule coming up

| Date | Problem |
|---|---|
| Sat 2 Jan | #110, plus #42 (full cold redo owed from the trip) |
| Sun 3 Jan | #112 (cold), plus #739 (full cold redo owed from the trip) |
| Mon 4 Jan | #15 |
| Tue 5 Jan | #98 |
| Wed 6 Jan | #496 (cold, no clue) |
| Thu 7 Jan | #232 |
| Fri 8 Jan | #70 |
| Sat 9 Jan | #852 |

## Still confusing / to revisit

- Tree problems that need one pass (#110, #543) without a hint.
- What to do next on Ask My Notes: Dockerfile, then PostgreSQL for per-user notes.
- Applying: ask the placement cell about summer 2027 internship drives.
