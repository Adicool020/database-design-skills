---
name: foreign-keys-integrity
description: "Let the database keep relationships honest."
---

# Foreign Keys and Integrity

Let the database keep relationships honest.

## Workflow

1. Add foreign keys for real relationships, not just conventions.
2. Choose ON DELETE behavior explicitly: restrict, cascade, or set null.
3. Index foreign key columns; joins and deletes need it.
4. Validate existing data before adding a constraint to a live table.
5. Treat orphan rows as a bug report about missing constraints.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never run destructive schema changes on production without a tested backup and a rollback plan; treat production data as irreplaceable.
- Document what was actually done, with dates and versions, so results stay reproducible.
