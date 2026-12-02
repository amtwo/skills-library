---
name: tsql-date-and-range-queries
description: Write or review SQL Server date and time filters, period boundaries, and range predicates for correctness and index-friendly access.
---

# T-SQL Date and Range Queries

Use this skill when defining reporting periods, filtering date/time columns, handling inclusive business dates, or reviewing predicates involving `BETWEEN`, casts, or date functions.

Read `references/related-reading.md` for Aaron Bertrand's related writing and current SQL Server documentation links.

## Choose boundaries from the requirement

- Clarify whether the range is a calendar date, a timestamp interval, a business-local day, or a rolling duration.
- For adjacent timestamp periods, prefer a half-open interval: `>= @start` and `< @end`. Construct `@end` as the next boundary at the required precision. This avoids guessing the last representable instant.
- Use `BETWEEN` only when both endpoints are genuinely inclusive in the domain. It includes both endpoints and can unintentionally include midnight at the start of the following period.
- Match parameter types and precision to the column where practical. Avoid implicit conversions on the indexed column and locale-dependent string date literals.
- For local calendar days, define the time zone and daylight-saving boundary conversion explicitly; a day need not be exactly 24 hours.

## Keep predicates understandable and measurable

- Prefer direct comparisons on the stored column. If bucketing or conversion is required, consider a persisted/indexed computed value only when justified by the workload and schema ownership.
- Do not assume every expression prevents index use or that a rewrite is faster. Inspect the actual plan, row estimates, and representative data.
- Be careful with `DATEDIFF` boundary counts and date-part shorthand: express the intended interval directly and use documented date parts.
- For recurring periods, calculate boundaries once in typed parameters rather than repeating expressions in predicates.

## Review checklist

Confirm endpoint inclusion, data type/precision, time zone, daylight-saving behavior, null handling, parameterization, and the expected access path. Include boundary examples in validation: exact start, just before end, exact end, and relevant precision/time-zone transitions.
