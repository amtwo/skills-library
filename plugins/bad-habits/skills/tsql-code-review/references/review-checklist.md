# T-SQL Review Checklist

Use this to guide inspection. Raise a finding only when there is concrete evidence or a plausible, material risk tied to the actual code and context.

## Result correctness

- Do joins use the intended keys and preserve the intended rows? Could one-to-many relationships multiply results?
- Is `DISTINCT` masking an unintended join cardinality problem, or is deduplication actually part of the requirement?
- Do NULL values change predicate outcomes, aggregates, `NOT IN`, or uniqueness assumptions?
- Are date/time comparisons correct at the start and end boundaries, given the column's data type and precision?
- Are implicit conversions, collation differences, truncation, arithmetic overflow, and decimal scale handled?
- Do grouping, windowing, ordering, and top-N logic have the required deterministic tie behavior?

## Writes and concurrency

- Are target rows selected by precise predicates? Do reads under weak isolation determine writes or skipped inserts?
- Can concurrent sessions both observe an absent row or process the same work? Is there a constraint or transaction strategy for that race?
- Can multiple source rows match one target row in `UPDATE ... FROM` or `MERGE`?
- For `MERGE`, are concurrency, unique constraints, triggers, source uniqueness, supported version, and current Microsoft guidance addressed?
- Are transaction scope, rollback/error behavior, and retry semantics correct for callers?
- Are destructive operations scoped, reviewable, and safe for the intended deployment process?

## Security and maintainability

- Is dynamic SQL necessary? Are values bound as parameters and identifiers validated/quoted?
- Are permissions and execution context appropriate?
- Are externally consumed columns explicit and types/lengths deliberate?
- Are aliases and join structure understandable and consistent with local conventions?
- Do comments explain non-obvious decisions rather than restating the code?

## Performance and compatibility

- Is there an actual plan and representative runtime evidence? Are estimates, spills, scans, lookups, memory grants, waits, and row counts relevant to the observed concern?
- Are indexes, hints, computed predicates, and isolation changes supported by the measured workload?
- Does the syntax and behavior match the target SQL Server version, compatibility level, platform, and database options?
- Are tests representative of data size, skew, concurrency, and parameter values?
