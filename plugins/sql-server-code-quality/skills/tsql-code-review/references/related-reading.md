# Related reading and attribution

These references are by Aaron Bertrand and are collected as part of his *Bad Habits and Best Practices* series at [SQLBlog.org](https://sqlblog.org/bad-habits). They inform the review topics below; the checklist is original and does not imply Aaron's endorsement.

- [#tsql2sday #200: The WRONG JOIN](https://sqlblog.org/2026/07/14/tsql2sday-200-the-wrong-join) — join readability and a useful distinction between a readability preference and semantic error.
- [Don't Use DISTINCT as a SQL Join Fixer – Use EXISTS Instead](https://www.red-gate.com/simple-talk/databases/sql-server/t-sql-programming-sql-server/dont-use-distinct-as-a-join-fixer/) — verify cardinality before using `DISTINCT` to hide duplicated rows.
- [Bad Habits: Avoiding NULL in SQL Server](https://sqlperformance.com/2021/10/database-design/bad-habits-avoiding-null) — NULL behavior and data modeling.
- [Dating Responsibly](https://sqlblog.org/dates) — date/time correctness and range boundaries.
- [I'm Using NOLOCK; Is That Bad?](https://sqlblog.org/nolock) — tradeoffs, dirty reads, and alternatives to blanket hints.
- [Dirty Reads, Permanent Damage](https://sqlblog.org/2026/08/24/dirty-reads-permanent-damage) — risks when unstable reads drive durable changes.
- [So, You Want to Use MERGE, Eh?](https://sqlblog.org/merge) — author's concerns and further resources; compare them with current engine documentation and workload evidence.
- [Please Stop Using This UPSERT Anti-Pattern](https://sqlperformance.com/2020/09/locking/upsert-anti-pattern) — concurrency hazards in common existence-check-first patterns and an alternative to evaluate.
- [Dynamic SQL](https://sqlblog.org/dynamic-sql) — identify when dynamic SQL is appropriate and how to protect it.
- [Counting More Efficiently](https://www.red-gate.com/simple-talk/databases/sql-server/t-sql-programming-sql-server/counting-more-efficiently/) — avoid guessing at query cost from a short expression; examine access paths and scale.

Current SQL Server behavior takes precedence over dated posts. Consult the target version's official Microsoft Learn pages for [`MERGE`](https://learn.microsoft.com/en-us/sql/t-sql/statements/merge-transact-sql), [table hints](https://learn.microsoft.com/en-us/sql/t-sql/queries/hints-transact-sql-table), [date range semantics](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/between-transact-sql), and [`sp_executesql`](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-executesql-transact-sql).
