---
name: schema-modeling-basics
description: "Model the data before the tables multiply."
---

# Schema Modeling Basics

Model the data before the tables multiply.

## Workflow

1. List the real entities and relationships before writing DDL.
2. Give every table a stable primary key.
3. Normalize to remove update anomalies, then denormalize only with a measured reason.
4. Use constraints (unique, check, foreign key) so the database defends itself.
5. Name tables and columns for the domain, not the framework.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never run destructive schema changes on production without a tested backup and a rollback plan; treat production data as irreplaceable.
- Document what was actually done, with dates and versions, so results stay reproducible.
