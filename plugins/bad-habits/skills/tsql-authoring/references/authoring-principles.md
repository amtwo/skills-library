# T-SQL Authoring Principles

Use this checklist before returning new or revised T-SQL.

## Correctness

- Is the requested result precise? Do predicates implement the stated business rule?
- Can joins multiply, filter, or preserve rows differently than intended? Is a semi-join (`EXISTS`) clearer when only existence matters?
- Are NULLs and unknown predicate results handled intentionally?
- Are dates and times typed and bounded correctly for the column type, precision, time zone, and period definition?
- Are conversions, string lengths, decimal precision/scale, and collation assumptions explicit where they affect results?
- Does an `INSERT`, `UPDATE`, or `DELETE` target only the intended rows? Is the write protected by appropriate constraints and transaction behavior?

## Safety and concurrency

- Are values parameterized in dynamic SQL? Are dynamic identifiers validated against allowed values and quoted with `QUOTENAME`?
- Could a dirty or inconsistent read determine which rows are changed, inserted, deleted, or skipped?
- Does an absence check rely on a race-prone `NOT EXISTS` without a unique constraint or concurrency strategy?
- Are locking hints justified by the required isolation behavior? Do not prescribe RCSI, SNAPSHOT, or a hint without checking database configuration and workload.
- For `MERGE`, are source keys unique for the `ON` condition, target uniqueness enforced, trigger behavior understood, and concurrent insert/update behavior tested?
- Are error handling and transaction boundaries appropriate to the caller and deployment environment?

## Maintainability and performance

- Are output columns and insert columns explicit where the schema may evolve?
- Are aliases meaningful enough to follow relationships?
- Are expressions applied to indexed columns in predicates only when justified by the plan and workload?
- Is performance advice backed by an actual plan and representative measurements, not a slogan?
- Are code formatting and naming consistent with the repository?

Record unresolved assumptions. Do not turn every checklist item into a finding: report only issues supported by the task context or a concrete risk.
