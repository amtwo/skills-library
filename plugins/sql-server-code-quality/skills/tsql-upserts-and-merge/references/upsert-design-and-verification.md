# Upsert Design and Verification

This reference is an original decision checklist for the `tsql-upserts-and-merge` skill. It is informed by the source readings listed in `related-reading.md`, not reproduced from them.

## Clarify semantics before syntax

Treat these as separate questions:

1. **Identity:** Which columns identify one logical row? Is the key enforced as unique in the database? Are nullable or computed key components involved?
2. **Conflict behavior:** Should a match replace columns, update only changed columns, add a delta, or reject stale writes? Does the caller need optimistic concurrency (for example a `rowversion`)?
3. **Input scope:** Is the source one row, a batch, or a full snapshot? Are duplicate source keys possible? Does absence from a batch mean anything?
4. **Concurrency:** Can calls overlap? Are keys skewed or hot? What should happen on deadlock, duplicate key, or timeout? Who retries, and is retrying the operation idempotent?
5. **Deployment context:** Which SQL Server engine and compatibility level, indexes, triggers, isolation settings, and caller transaction rules apply?

An implementation is not correct if it chooses valid syntax but the wrong conflict semantics.

## Why common shapes fail

- `IF EXISTS` followed by `UPDATE`/`INSERT` has a gap between observing that a row is absent and creating it. Multiple sessions can take the absent path together. A transaction provides atomic rollback but does not automatically prevent that race.
- `UPDATE`, then `INSERT` without protecting the absent-key lookup has a similar race. A unique constraint may turn it into a visible key violation; without that constraint, duplicates may be silently stored.
- A bare `MERGE` does not by itself provide the required isolation for every concurrent insert/update workload.
- `NOT EXISTS` alone is an observation, not a reservation of the missing key. The schema constraint and transaction/locking strategy must handle concurrent changes.
- Catching a duplicate-key error indiscriminately can turn an unrelated constraint failure into an update or hide a defect. Verify that the intended key conflict occurred before taking a fallback action; otherwise rethrow.

## Evaluate separate-statement strategies

For an update-first strategy, a common starting point when existing rows are frequent is one explicit transaction: update using `UPDLOCK` and `SERIALIZABLE`, then insert only if the update matched no row. `UPDLOCK` can reduce lock-conversion races; serializable semantics protect the missing-key range. Verify that the query plan uses a suitable index for the key predicate. Do not state that the hints guarantee a narrow or deadlock-free plan: concurrent access can still block or deadlock, and deadlock victims must be retried if the application requires every request to succeed.

For an insert-first strategy, make the unique key the final integrity guard. If a duplicate-key fallback is chosen, scope the handler narrowly, distinguish the expected key conflict from all other errors, and assess the cost of exceptions at the actual insert/update ratio. Do not suppress duplicate errors globally or assume a `CATCH` block is safe merely because the error number matches.

For a multirow strategy, use a relation (for example, a table-valued parameter or staging table) with a defined unique key. Resolve duplicate source rows by a documented deterministic rule. Perform set-based updates and inserts in a controlled transaction with a strategy that protects missing keys. Analyze batches that can arrive in different key orders for deadlocks. Avoid applying singleton advice blindly.

## Review MERGE-specific semantics

- Match on stable identity keys only. A target-side status filter in `ON` can make an existing row appear unmatched and route it to an insert branch.
- Ensure each source key matches at most one target row; otherwise SQL Server can reject an attempt to update the same target multiple times.
- Use `WHEN NOT MATCHED BY SOURCE THEN DELETE` only when the source really is the complete intended target set. For an incremental payload, it can delete valid rows missing from that payload.
- Assess appropriate target key-range protection and supporting indexes. `HOLDLOCK` is a serializable behavior on the referenced target; it can widen locking and cause contention or deadlocks when the key access path is poor.
- Check current product/version limitations, trigger semantics, output requirements, and execution plans. Do not rely on old bug lists without validating the target build.
- Keep MERGE's required semicolon and parameterize dynamic values.

## Concurrent verification matrix

Use independent sessions against the same database and repeat enough iterations to expose contention. Include:

| Initial state | Input pattern | What to check |
| --- | --- | --- |
| Key absent | Multiple writers insert the same logical key | Exactly one logical row, expected conflict/update outcome, no silent duplicates |
| Key present | Multiple writers change one hot key | Intended winner/additive result; no unintended lost update |
| Mixed keys | Overlapping batches with different key order | Deadlocks, blocking, correct retry behavior, all expected rows |
| Partial batch | Source omits unrelated target rows | No unintended deletion or overwrite |
| Duplicate source key | More than one input row has the same identity | Deterministic rejection or documented reduction before target write |

Check the persisted table state and any observable error/result, not just that statements completed. Record server version, indexes, isolation settings, iteration count, and limitations. If tests cannot be run, mark concurrency safety unverified.
