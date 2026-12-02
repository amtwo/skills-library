---
name: tsql-null-semantics
description: Write or review T-SQL that handles NULL values, three-valued logic, and NULL-sensitive predicates correctly.
---

# T-SQL NULL Semantics

Use this skill when predicates, joins, aggregates, constraints, or assignments involve nullable values. Read `references/related-reading.md` for Aaron Bertrand's related articles and Microsoft documentation.

## Make the NULL policy explicit

- Remember that comparisons to `NULL` with `=` or `<>` evaluate to UNKNOWN; use `IS NULL` or `IS NOT NULL` for null tests.
- Evaluate predicates under TRUE, FALSE, and UNKNOWN, especially with `AND`, `OR`, `NOT`, and `NOT IN`.
- Check whether nullable keys can make joins drop rows or produce unexpected matches. Choose the desired treatment rather than replacing NULL with a sentinel by habit.
- Distinguish `COUNT(*)` from `COUNT(expression)`, which ignores NULL expression values. For conditional counts, define whether a missing value should count.
- Prefer `NOT EXISTS` over `NOT IN` when the subquery can return NULL, unless NULL behavior is deliberately handled.
- `COALESCE` and `ISNULL` have different type and evaluation rules; select types explicitly when the result is part of an interface or indexed expression.

Test representative rows containing NULL, non-NULL values, and duplicates. Ensure the chosen behavior matches the business rule and constraints.
