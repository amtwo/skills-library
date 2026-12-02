---
name: tsql-dynamic-sql-safety
description: Build or review dynamic T-SQL that varies identifiers or query structure without creating injection or permission hazards.
---

# T-SQL Dynamic SQL Safety

Use this skill when SQL text must vary at runtime, such as optional predicates, dynamic pivots, or selecting among approved object names. Read `references/related-reading.md` for Aaron Bertrand's related writing and Microsoft documentation.

## Keep data separate from SQL text

- Use `sys.sp_executesql` with declared parameters for values. Do not concatenate user input, application values, or search terms into executable text.
- Parameters cannot stand in for identifiers, keywords, or sort directions. Map those choices through a strict allowlist; quote validated identifiers with `QUOTENAME`.
- Validate multi-part names component by component. `QUOTENAME` is not an authorization check and does not make an arbitrary object safe to access.
- Keep the generated statement narrow and deterministic. Do not assume parameterization guarantees plan reuse or a good plan for every value distribution.

## Preserve execution semantics

- Check execution context, ownership chaining, permissions, database context, and transaction scope. Dynamic SQL has its own scope and can change which permissions are required.
- Keep quoting and Unicode handling correct, and avoid truncating generated text through undersized variables.
- When troubleshooting, inspect the final generated statement and parameter definitions without logging secrets or sensitive values.

Review the trust boundary, identifier allowlist, parameter declarations, permissions, and behavior for every allowed query shape before accepting the code.
