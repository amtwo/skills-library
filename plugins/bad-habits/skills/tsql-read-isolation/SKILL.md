---
name: tsql-read-isolation
description: Review SQL Server read isolation, NOLOCK and READ UNCOMMITTED usage, and consistency or blocking tradeoffs.
---

# T-SQL Read Isolation

Use this skill when a query uses `NOLOCK` or `READUNCOMMITTED`, when dirty or inconsistent reads are possible, or when choosing an isolation level to address blocking. Read `references/related-reading.md` for Aaron Bertrand's related writing and current SQL Server documentation.

## Identify the required consistency

- Ask what the reader must be guaranteed: committed values, a statement-level consistent view, or a transaction-level consistent view.
- `NOLOCK` is equivalent to `READ UNCOMMITTED` for data reads. It can return uncommitted values and can miss, repeat, or combine rows during concurrent changes. It does not mean “no locks”; schema stability locks can still block it.
- Treat reads that drive financial, inventory, authorization, or other writes as especially sensitive to inconsistent observations.
- Removing `NOLOCK` may expose blocking but does not by itself address the workload or isolation design.

## Evaluate alternatives with the database owner

- Check the database's current isolation options and workload before proposing `READ COMMITTED SNAPSHOT` or `SNAPSHOT`. These options affect version-store usage and application-visible semantics and require an operational decision.
- Do not apply hints mechanically. Table hints have scope and feature-specific limits; check current Microsoft documentation and the exact statement type/version.
- Diagnose the blocking chain and transaction duration. Keep transactions short and use indexes and access patterns appropriate to the workload.

State the consistency tradeoff explicitly and validate under representative concurrent activity. Do not claim a hint eliminates blocking or makes a query safe.
