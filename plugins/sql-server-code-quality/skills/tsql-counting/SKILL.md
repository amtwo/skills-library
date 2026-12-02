---
name: tsql-counting
description: Choose and review SQL Server count expressions for correct row, value, duplicate, and NULL semantics.
---

# T-SQL Counting

Use this skill when counting rows, non-NULL values, distinct entities, or conditional subsets, particularly when aggregates are combined with joins. Read `references/related-reading.md` for Aaron Bertrand's related article and Microsoft documentation.

## Define what is being counted

- Use `COUNT(*)` for rows in the input group. Use `COUNT(expression)` only when the intended measure is non-NULL values of that expression.
- Use `COUNT(DISTINCT expression)` only when distinct non-NULL values are the requested measure; it is not a general way to correct join fan-out.
- Inspect join cardinality before aggregating. A one-to-many join can multiply the rows being counted; pre-aggregate or use `EXISTS` when those match rows should not multiply the count.
- For conditional counts, use an explicit predicate and decide how NULL values contribute.
- Consider `COUNT_BIG` when result cardinality can exceed `int`; account for the changed result type in callers.
- Be explicit about empty input and grouping: an aggregate without `GROUP BY` returns a row, while grouped input can return no groups.

Validate with a small truth table including duplicate keys, NULLs, no matching rows, and multiple child rows.
