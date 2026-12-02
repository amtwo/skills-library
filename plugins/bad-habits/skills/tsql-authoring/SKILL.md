---
name: tsql-authoring
description: Write or modify Transact-SQL for Microsoft SQL Server with attention to correctness, safety, compatibility, maintainability, and evidence-based performance.
---

# T-SQL Authoring

Use this skill as the general entry point when creating or changing T-SQL for Microsoft SQL Server. Before writing code, read `references/authoring-principles.md`. Use `references/related-reading.md` for Aaron Bertrand's attributed source articles relevant to the task. Route specialized topics to the focused skill: upserts/`MERGE`, date ranges, dynamic SQL, join cardinality, read isolation, NULL semantics, or counting.

## Establish context

Ask or infer from repository instructions:

- SQL Server version, compatibility level, and platform when syntax or behavior depends on them.
- Schema, constraints, indexes, data types, row counts, and expected cardinality when query correctness or performance depends on them.
- Required semantics for NULLs, duplicates, date/time boundaries, concurrency, errors, and transaction scope.
- Existing naming, formatting, and deployment conventions. Match them unless they conflict with correctness or safety.

Do not invent schema or workload details. If missing context matters, state the assumption or ask a focused question before making a risky choice.

## Write for correct results first

- Use explicit column lists for stable interfaces and data modifications. Avoid `SELECT *` in stored procedures, views, inserts, and application-facing results unless the task specifically requires all columns.
- Specify deliberate data types and lengths, especially for character variables and dynamic SQL parameters.
- Use explicit join predicates. Confirm each join's expected cardinality; use `EXISTS` when the requirement is existential and columns from the matching rows are not needed.
- Reason through NULL and three-valued logic. Choose `IS NULL`, `IS NOT NULL`, or an explicit NULL policy where that is the intended meaning.
- For datetime ranges, define the actual boundary semantics. For whole-period filtering, prefer typed half-open ranges (`>= @Start AND < @EndExclusive`) over an inclusive end that can omit times later in the final day. Use unambiguous, typed values rather than locale-dependent strings.
- Use dynamic SQL only when needed. Parameterize values with `sys.sp_executesql`; validate and safely quote identifiers, which cannot be parameters. Do not concatenate untrusted values into executable text.
- Treat `NOLOCK`/`READ UNCOMMITTED` and `MERGE` as context-sensitive correctness and concurrency decisions, not automatic speed or style choices. Explain the risk and verify current engine guidance before selecting an alternative.

## Handle performance claims carefully

- Do not claim an index seek, lower reads, plan reuse, or better performance from syntax alone. Ask for or inspect the actual plan, representative parameters/data, and relevant measurements when available.
- Do not add hints, indexes, query rewrites, or isolation changes without connecting them to evidence and workload requirements.
- Use comments in code to explain exceptions to standards and best practices, as a marker of intent. For example, explain why a specific hint is used. 
- Distinguish semantic defects from readability preferences and possible performance concerns.
- Avoid replacing one folklore rule with another. `DISTINCT`, `COUNT`, CTEs, temp tables, cursors, `MERGE`, and dynamic SQL each need to be evaluated in context.

## Deliver the change

Provide the T-SQL plus a short note covering important assumptions, SQL Server compatibility, behavior or safety considerations, and how the code should be validated. For data-changing statements, make the affected rows and transaction behavior clear. Do not execute generated SQL against a real database unless the user has asked for that operation and the target is clear.

Follow repository conventions. In Andy's `dba-database` projects, for example, that includes explicit `BEGIN`/`END` blocks around every `IF`/`ELSE` and prose-readable existence checks; those are project-specific conventions, not universal SQL Server requirements.
