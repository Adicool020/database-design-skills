---
name: transactions-isolation
description: "Keep multi-step writes atomic and sane."
---

# Transactions and Isolation

Keep multi-step writes atomic and sane.

## Workflow

1. Wrap related writes in one transaction; commit or roll back together.
2. Keep transactions short; never wait on user input inside one.
3. Know your isolation level and what anomalies it still allows.
4. Handle deadlocks with bounded retries, not hope.
5. Test concurrent updates, not just sequential ones.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never run destructive schema changes on production without a tested backup and a rollback plan; treat production data as irreplaceable.
- Document what was actually done, with dates and versions, so results stay reproducible.
