# Related reading and attribution

This skill's guidance is informed by Aaron Bertrand's *Bad Habits and Best Practices* series, collected at [SQLBlog.org](https://sqlblog.org/bad-habits). The links below are Aaron's work; this skill is an independent summary and does not imply his endorsement.

- [Four SQL Server Syntax Rules I Always Follow](https://www.mssqltips.com/sqlservertip/6097/four-sql-server-syntax-rules-i-always-follow/) — explicitness, readability, and safe syntax habits.
- [Bad Habits to Kick: SELECT * / Omitting the Column List](https://sqlblog.org/2009/10/10/bad-habits-to-kick-using-select-omitting-the-column-list) — explicit result and insert columns.
- [Bad Habits to Kick: Declaring VARCHAR Without Length](https://sqlblog.org/2009/10/09/bad-habits-to-kick-declaring-varchar-without-length) — deliberate data type lengths.
- [Bad Habits: Avoiding NULL in SQL Server](https://sqlperformance.com/2021/10/database-design/bad-habits-avoiding-null) — model and handle NULL semantics deliberately.
- [Why I Always Start CTEs with a Statement Terminator](https://sqlblog.org/2022/04/06/why-ctes-start-with-terminator) — robust batch syntax around CTEs.
- [Dating Responsibly](https://sqlblog.org/dates) — Aaron's date/time resources and recommendations.
- [Dynamic SQL](https://sqlblog.org/dynamic-sql) — when dynamic SQL is useful and how to parameterize values and protect identifiers.
- [I'm Using NOLOCK; Is That Bad?](https://sqlblog.org/nolock) — why blanket dirty-read policies can compromise correctness.
- [So, You Want to Use MERGE, Eh?](https://sqlblog.org/merge) — tradeoffs and further reading; do not treat the topic as a context-free style rule.
- [Please Stop Using This UPSERT Anti-Pattern](https://sqlperformance.com/2020/09/locking/upsert-anti-pattern) — why an existence check followed by a write needs a concurrency strategy.

For current syntax and engine behavior, prefer the target SQL Server version's official documentation. Useful starting points include Microsoft's documentation for [`sp_executesql`](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-executesql-transact-sql), [table hints](https://learn.microsoft.com/en-us/sql/t-sql/queries/hints-transact-sql-table), and [`MERGE`](https://learn.microsoft.com/en-us/sql/t-sql/statements/merge-transact-sql).
