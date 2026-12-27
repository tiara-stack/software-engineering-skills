# Group pull requests by behavior and risk

## Choose the boundary

Name the outcome and its owner. Before assigning a small change, especially
one under 150 production lines, check the next caller, regression tests,
fixtures, documentation and required lint edits. Include them together when
they prove the same outcome, have compatible dependencies and can be reviewed
and reverted together. A separately testable step can be a commit in that PR.

Split where trust or permissions change, a destructive operation starts, a
migration or rollback needs its own decision, or the work stands alone. Give
each high-risk PR one principal guarantee. Keep the approved ticket scope and
ownership intact. Define the behavior, forbidden effects and tests in the
existing plan or grant. Avoid using file counts or fixed line ranges to
decide where a PR ends.

- Ship a parser fix with the caller that handles its error, the regression
  test and the fixture that reproduces it.
- Keep an inspector read-only. A provider write that repairs the reported
  state needs its own permission and recovery rules. Track that write
  separately and keep the inspection free of side effects.

Estimate added plus removed lines. Count tests in the total. Use these ranges
to prompt a second look at the boundary.

| Risk | Example | Production lines | Total lines |
| --- | --- | ---: | ---: |
| Low | Pure schema | 400 to 1,000 | Up to 3,000 |
| Medium | Caller integration | 300 to 700 | Up to 2,000 |
| High | Ownership, recovery or concurrent mutation | 150 to 400 | Up to 1,500 |

These estimates never set quotas or decide approval. A small ownership
change may deserve its own PR. Keep a larger change together when a partial
revert would break its guarantee. Keep the tests intact. In the existing
plan or handoff, name the companions considered and briefly explain any
split or unusually large group.

## Use available capacity

While one PR waits for CI, hosted review or queue admission, validate the
next eligible change and prepare independent work when capacity allows.
Check dependencies, base compatibility, active assignments and available
workers before dispatch. Keep one writer per worktree. Check the
registered worker and its pending requests before resuming unfinished work.

Honor project authorization, stack order, worker limits and shared reviewer
quotas. Reserve hosted capacity only at the configured trigger. If reviewers
are busy, continue eligible local work without starting another review.
After a base or head change, reconcile the stack, restack when needed and
revalidate affected work and all required current-head gates. Note any
overlap or constraint in the existing handoff.

For recurring findings or interacting lifecycle changes, follow the
[related-defect procedure](incremental-review.md#related-defect-procedure).
