# Related reading and attribution

## Aaron Bertrand

This skill's guidance is based on Aaron Bertrand's *Bad Habits and Best Practices* series, collected at [SQLBlog.org](https://sqlblog.org/bad-habits). The links below are his original writings used to create this skill. 

- [Please Stop Using This UPSERT Anti-Pattern](https://sqlperformance.com/2020/09/locking/upsert-anti-pattern) — why an existence check followed by a write needs a concurrency strategy.
- [So, You Want to Use MERGE, Eh?](https://sqlblog.org/merge) — makes the case for avoiding `MERGE` as the default and links to follow-up research and exceptions.
- [Dirty Reads, Permanent Damage](https://sqlblog.org/2026/08/24/dirty-reads-permanent-damage) — highlights added risk when unstable reads determine what a write should do.


## Microsoft 

- [`t-sql-upserts-merge` skill](https://github.com/microsoft/microsoft-sql/blob/main/plugins/microsoft-sql/skills/t-sql-upserts-merge/SKILL.md)
- [concurrency and MERGE checks](https://github.com/microsoft/microsoft-sql/blob/main/plugins/microsoft-sql/skills/t-sql-upserts-merge/references/merge-hazards-and-concurrency.md).
- [`MERGE`](https://learn.microsoft.com/en-us/sql/t-sql/statements/merge-transact-sql)
- [table hints](https://learn.microsoft.com/en-us/sql/t-sql/queries/hints-transact-sql-table)
- [transaction locking and row versioning](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide)
