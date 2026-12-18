---
name: tsql-code-review
description: Review Microsoft SQL Server T-SQL for concrete correctness, data-safety, concurrency, security, compatibility, performance, and maintainability risks.
---

# T-SQL Code Review

Use this skill as the general entry point when reviewing T-SQL, stored procedures, schema scripts, query plans, or SQL changes. Read `references/review-checklist.md` and consult `references/related-reading.md` for Aaron Bertrand's attributed articles that relate to the findings. Route focused concerns to the relevant specialist: upserts/`MERGE`, date ranges, dynamic SQL, join cardinality, read isolation, NULL semantics, or counting.

## Review process

1. Read project instructions and identify SQL Server version, compatibility level, platform, and relevant database settings. Inspect the surrounding code and schema when available.
2. Determine intended behavior, result cardinality, data-change scope, transaction boundaries, concurrency requirements, and performance target.
3. Trace predicates, joins, NULL behavior, date/time boundaries, data types, and dynamic SQL. For writes, follow the complete path from rows read through the rows changed.
4. Separate demonstrated correctness or safety issues from conditional risks and style preferences. Check version-sensitive claims against current Microsoft documentation.
5. Report only actionable findings. Order them by severity and give file/line or query evidence, impact, conditions, and a concrete correction. If there are no material findings, say so and note relevant coverage limits.

## Review boundaries

- Do not label a query slow from its text alone. Treat performance observations as hypotheses unless supported by an actual plan and representative measurements.
- Do not flag `RIGHT JOIN`, CTEs, temp tables, cursors, `MERGE`, dynamic SQL, or formatting as defects solely because of personal preference. Explain the specific maintainability, correctness, or runtime risk in context.
- Treat `DISTINCT` as a prompt to verify the intended cardinality and join logic; do not assume it is wrong when duplicates are part of the desired result.
- Treat `NOLOCK` as a correctness concern when dirty or inconsistent reads matter, especially when reads drive durable writes or absence decisions. Do not promise that removing it will resolve blocking; investigate isolation settings and workload.
- Do not recommend a blanket ban on `MERGE` or an automatic `HOLDLOCK`. Check the source/target uniqueness, concurrency requirements, trigger effects, SQL Server version, and current documentation.
- Do not assume a deployment is safe because a script parses or a local test passes. Identify untested server versions, data distributions, concurrency, permissions, and environment assumptions.
- When the code was copied from a web page, blog post, or document, treat typographic characters as likely publishing artifacts rather than author defects: an em or en dash where `--` belongs, curly quotes (“ ” ‘ ’) where straight quotes belong, and non-breaking spaces. Word processors and blog engines substitute these automatically. Note the substitution and the corrected characters once, and do not report the code as failing to compile or rate it as a high-severity defect on that basis alone.

## Finding format

For each finding, include:

- **Severity:** critical, high, medium, or low, only when a defect or risk is substantiated.
- **Location:** procedure/query and line or code fragment.
- **Issue and impact:** what can go wrong and under what conditions.
- **Recommendation:** the smallest sound change or the evidence needed before changing it.

Close with material areas not verified, such as missing schema, execution plans, supported versions, or concurrency tests. Do not manufacture findings to fill a quota.
