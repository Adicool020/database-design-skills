---
name: query-performance-reading
description: "Find slow queries with evidence."
---

# Reading Query Performance

Find slow queries with evidence.

## Workflow

1. Enable slow-query logging with a sane threshold.
2. Read EXPLAIN plans: scans, joins, sorts, and row estimates.
3. Fix the biggest cost first; re-measure after each change.
4. Beware N+1 patterns from ORMs in list endpoints.
5. Cache only after the query itself is reasonable.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never run destructive schema changes on production without a tested backup and a rollback plan; treat production data as irreplaceable.
- Document what was actually done, with dates and versions, so results stay reproducible.
