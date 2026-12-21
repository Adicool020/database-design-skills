---
name: database-access-control
description: "Least privilege for applications and people."
---

# Database Access Control

Least privilege for applications and people.

## Workflow

1. Give the app its own user with only the rights it needs.
2. Separate read-only reporting users from write users.
3. Never connect applications as the database superuser.
4. Rotate credentials and keep them in a secret manager.
5. Review grants regularly and revoke what is unused.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never run destructive schema changes on production without a tested backup and a rollback plan; treat production data as irreplaceable.
- Document what was actually done, with dates and versions, so results stay reproducible.
