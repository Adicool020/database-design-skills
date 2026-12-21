---
name: data-types-choices
description: "Pick types that prevent whole bug classes."
---

# Choosing Data Types

Pick types that prevent whole bug classes.

## Workflow

1. Store money as integer minor units or decimal, never float.
2. Store timestamps in UTC with timezone-aware types.
3. Use enums or check constraints for fixed value sets.
4. Size strings realistically; unbounded text invites abuse.
5. Use native UUID or bigint keys deliberately, knowing the trade-offs.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never run destructive schema changes on production without a tested backup and a rollback plan; treat production data as irreplaceable.
- Document what was actually done, with dates and versions, so results stay reproducible.
