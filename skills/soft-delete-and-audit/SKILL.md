---
name: soft-delete-and-audit
description: "Delete carefully and remember what happened."
---

# Soft Delete and Audit Trails

Delete carefully and remember what happened.

## Workflow

1. Soft-delete only when recovery or audit truly requires it.
2. Filter deleted rows everywhere, ideally with a view or scope.
3. Record who changed what and when for sensitive tables.
4. Plan hard deletion for privacy requests; soft delete is not erasure.
5. Index and partition audit tables before they become the problem.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never run destructive schema changes on production without a tested backup and a rollback plan; treat production data as irreplaceable.
- Document what was actually done, with dates and versions, so results stay reproducible.
