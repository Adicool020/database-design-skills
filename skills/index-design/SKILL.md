---
name: index-design
description: "Add indexes that queries actually use."
---

# Index Design

Add indexes that queries actually use.

## Workflow

1. Index columns used in WHERE, JOIN, and ORDER BY together.
2. Check query plans before and after; an unused index is pure cost.
3. Prefer composite indexes matching the query shape over many single ones.
4. Watch write-heavy tables: every index slows inserts.
5. Drop indexes nobody uses, one at a time, with monitoring.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never run destructive schema changes on production without a tested backup and a rollback plan; treat production data as irreplaceable.
- Document what was actually done, with dates and versions, so results stay reproducible.
