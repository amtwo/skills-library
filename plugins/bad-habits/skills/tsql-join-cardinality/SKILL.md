---
name: tsql-join-cardinality
description: Design or review T-SQL joins by identifying row grain, join cardinality, unintended fan-out, and misuse of DISTINCT.
---

# T-SQL Join Cardinality

Use this skill when a query returns too many rows, uses `DISTINCT` to remove duplicates, joins multiple one-to-many relationships, or needs an existence check. See `references/related-reading.md` for the related Aaron Bertrand posts and documentation.

## State the row grain first

- Describe what one output row represents before changing the joins.
- For each join, identify the key relationship and expected cardinality (one-to-one, one-to-many, or many-to-many). Verify uniqueness from constraints or data rather than assuming it.
- Trace how each one-to-many join changes the row count. Two child collections joined together can multiply each other.
- If the question is whether a related row exists, use `EXISTS` (or `NOT EXISTS`) instead of joining child rows and removing duplicates afterward.
- Aggregate each detail set to the required grain before joining when that matches the intended result.

## Treat DISTINCT as a semantic choice

`DISTINCT` is valid when duplicate projected rows are themselves the thing to eliminate. It is not a general repair for incorrect join keys or unexpected fan-out. Determine whether duplicates reveal a data issue, missing predicate, or a misunderstood output grain before adding a deduplication operator.

Review actual keys, null behavior, predicates, and expected cardinality with representative data. Join direction and formatting are readability choices; do not report them as correctness defects absent a semantic consequence.
