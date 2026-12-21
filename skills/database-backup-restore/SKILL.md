---
name: database-backup-restore
description: "Prove restores before you need one."
---

# Database Backup and Restore

Prove restores before you need one.

## Workflow

1. Take automated backups and keep copies off the database host.
2. Keep one copy off the database host and one offline or immutable.
3. Encrypt backups and restrict who can download them.
4. Restore into staging on a schedule and run sanity queries.
5. Write the restore runbook with timings you measured.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never run destructive schema changes on production without a tested backup and a rollback plan; treat production data as irreplaceable.
- Document what was actually done, with dates and versions, so results stay reproducible.
