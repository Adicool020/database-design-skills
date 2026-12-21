# database-design-skills

Practical database design skills: schema modeling, indexes that earn their keep, transactions, and backups you can restore. Written from hands-on practice; honest scope, no inflated claims.

## Skills

| Skill | What it covers |
|---|---|
| [schema-modeling-basics](skills/schema-modeling-basics/SKILL.md) | Model the data before the tables multiply. |
| [index-design](skills/index-design/SKILL.md) | Add indexes that queries actually use. |
| [transactions-isolation](skills/transactions-isolation/SKILL.md) | Keep multi-step writes atomic and sane. |
| [query-performance-reading](skills/query-performance-reading/SKILL.md) | Find slow queries with evidence. |
| [data-types-choices](skills/data-types-choices/SKILL.md) | Pick types that prevent whole bug classes. |
| [foreign-keys-integrity](skills/foreign-keys-integrity/SKILL.md) | Let the database keep relationships honest. |
| [database-backup-restore](skills/database-backup-restore/SKILL.md) | Prove restores before you need one. |
| [soft-delete-and-audit](skills/soft-delete-and-audit/SKILL.md) | Delete carefully and remember what happened. |
| [database-access-control](skills/database-access-control/SKILL.md) | Least privilege for applications and people. |

## Use

Each skill is a self-contained `SKILL.md` playbook. Load the one matching your task, follow its workflow, and apply its falsifiers before claiming a result.

## Safety

Never run destructive schema changes on production without a tested backup and a rollback plan; treat production data as irreplaceable.

## License

MIT. See [LICENSE](LICENSE).
