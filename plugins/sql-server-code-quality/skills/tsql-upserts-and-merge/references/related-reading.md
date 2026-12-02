# Related reading and attribution

## Aaron Bertrand

The core recommendations for this skill draw on Aaron Bertrand's *Bad Habits and Best Practices* series, collected at [SQLBlog.org](https://sqlblog.org/bad-habits), and the following related articles:

- [Please Stop Using This UPSERT Anti-Pattern](https://sqlperformance.com/2020/09/locking/upsert-anti-pattern) — why an existence check followed by a write needs a concurrency strategy.
- [So, You Want to Use MERGE, Eh?](https://sqlblog.org/merge) — makes the case for avoiding `MERGE` as the default and links to follow-up research and exceptions.
- [Dirty Reads, Permanent Damage](https://sqlblog.org/2026/08/24/dirty-reads-permanent-damage) — highlights added risk when unstable reads determine what a write should do.

Aaron's work informs the preference for separate, protected statements and careful concurrency semantics. This skill's wording, decision flow, checklists, and examples are independently written and do not imply Aaron's endorsement.

## Microsoft reference skill

The decision structure and verification emphasis were also informed by Microsoft's [`t-sql-upserts-merge` skill](https://github.com/microsoft/microsoft-sql/blob/main/plugins/microsoft-sql/skills/t-sql-upserts-merge/SKILL.md) and its [concurrency and MERGE checks](https://github.com/microsoft/microsoft-sql/blob/main/plugins/microsoft-sql/skills/t-sql-upserts-merge/references/merge-hazards-and-concurrency.md). This skill does not copy their text, T-SQL samples, shell scripts, result tables, or test harness. The linked source is MIT-licensed; it is cited here for attribution and further study, not redistributed.

## Current SQL Server documentation

Confirm behavior for the actual SQL Server product and version using Microsoft's current documentation for [`MERGE`](https://learn.microsoft.com/en-us/sql/t-sql/statements/merge-transact-sql), [table hints](https://learn.microsoft.com/en-us/sql/t-sql/queries/hints-transact-sql-table), and [transaction locking and row versioning](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide). Key-range locking depends on serializable semantics and an access path that can use an appropriate index; do not promise it from a hint name alone.
