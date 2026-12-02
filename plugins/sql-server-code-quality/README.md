# SQL Server Code Quality

A cross-tool plugin for writing and reviewing T-SQL targeting Microsoft SQL Server.

## Skills

- [T-SQL Authoring](skills/tsql-authoring/SKILL.md): generate or modify T-SQL with correctness, safety, compatibility, and maintainability in view.
- [T-SQL Code Review](skills/tsql-code-review/SKILL.md): identify actionable correctness, concurrency, security, performance, and maintenance risks in existing SQL.
- [T-SQL Upserts and MERGE](skills/tsql-upserts-and-merge/SKILL.md): design and review insert-or-update behavior under concurrency, with separate statements as the default and careful scrutiny of `MERGE`.
- [T-SQL Date and Range Queries](skills/tsql-date-and-range-queries/SKILL.md): express date/time predicates with correct, typed boundaries.
- [T-SQL Dynamic SQL Safety](skills/tsql-dynamic-sql-safety/SKILL.md): use parameterized dynamic SQL safely when query structure must vary.
- [T-SQL Join Cardinality](skills/tsql-join-cardinality/SKILL.md): reason about join semantics, row multiplication, `DISTINCT`, and existence checks.
- [T-SQL Read Isolation](skills/tsql-read-isolation/SKILL.md): assess `NOLOCK`, dirty reads, and isolation choices in context.
- [T-SQL NULL Semantics](skills/tsql-null-semantics/SKILL.md): reason about NULL values, three-valued logic, and NULL-sensitive comparisons.
- [T-SQL Counting](skills/tsql-counting/SKILL.md): choose counting expressions that match the intended rows and NULL behavior.

## Attribution

The practices and reading links in this plugin are informed by Aaron Bertrand's *Bad Habits and Best Practices* series, collected at [SQLBlog.org](https://sqlblog.org/bad-habits). Each skill's `references/related-reading.md` credits the specific articles relevant to that skill. The upsert skill also credits and links to the [Microsoft SQL Server plugin's upsert skill](https://github.com/microsoft/microsoft-sql/tree/main/plugins/microsoft-sql/skills/t-sql-upserts-merge) as an additional source of ideas for concurrency-focused guidance and verification. This plugin's guidance and examples are independently written; it does not reproduce either source's article or skill text or code, and it does not imply either author's endorsement.

For version-sensitive details, check the relevant [Microsoft SQL Server documentation](https://learn.microsoft.com/en-us/sql/) and the target server's version, compatibility level, database options, and workload. A linked article is a starting point, not a substitute for checking current engine behavior.
