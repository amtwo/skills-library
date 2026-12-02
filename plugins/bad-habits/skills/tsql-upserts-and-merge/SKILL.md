---
name: tsql-upserts-and-merge
description: Design or review SQL Server insert-or-update logic, MERGE statements, duplicate-key races, lost writes, and concurrency behavior.
---

# T-SQL Upserts and MERGE

Use this skill when a task needs to insert a row when a key is absent and update it when present, translate another database's upsert syntax, synchronize a source into a target, or diagnose duplicate-key, deadlock, or lost-write behavior.

Read `references/upsert-design-and-verification.md` before proposing an implementation and `references/related-reading.md` for the specific Aaron Bertrand articles and Microsoft's reference skill that informed this skill. The guidance and examples here are independently written; do not copy code or wording from those sources.

## Decide what the operation means

Before choosing syntax, establish:

- The business key and the exact unique constraint or unique index that enforces it.
- Whether a match means replace, update selected fields, increment, compare-and-swap, or something else. Concurrent updates that both succeed can still be last-writer-wins; decide whether that is acceptable.
- Whether the input is one row, a batch, or a complete snapshot. A partial batch must not cause unrelated target rows to be deleted.
- Expected insert/update ratio, hot-key contention, transaction boundaries, retry ownership, and acceptable blocking.
- SQL Server product/version, compatibility level, indexes, triggers, constraints, and caller behavior when errors occur.

If the logical key is not protected by a database uniqueness rule, treat duplicate rows as a data-model issue to resolve before presenting an upsert as safe.

## Default approach

Strongly prefer separate statements with explicit transaction and locking semantics over `MERGE` for ordinary upserts. This follows Aaron Bertrand's recommendation to avoid `MERGE` as the routine default. A pre-check such as `IF EXISTS` followed by `UPDATE` or `INSERT` is not concurrency control, and adding a transaction alone does not reserve an absent key.

Choose a pattern based on workload and intended semantics. For a common update path, evaluate an update-first transaction that protects the key lookup and missing-key range, then inserts only if no row was updated. For an insert-heavy path, an insert-first strategy may be worth evaluating, but it must handle only the expected unique-key race and must not swallow unrelated failures. For batch work, stage and validate a set-based source, ensure one source row per business key, and protect the complete write sequence.

Lock hints and isolation are not magic tokens. A serializable range strategy depends on the optimizer using a suitable index for the key predicate. Contention may produce blocking or deadlocks; transaction order, retry behavior, and failure semantics remain part of the design. Do not copy a singleton example into a multirow workload without analyzing its distinct race conditions.

## When MERGE is explicitly required

Do not translate `ON CONFLICT`, `UPSERT`, or an update-then-insert requirement into `MERGE` by reflex. If the caller has a concrete reason to use it, verify the exact SQL Server platform/version and current Microsoft guidance, then review all of the following:

- The match condition contains only the intended key comparison. Put other row filters in the appropriate `WHEN` condition or source query.
- The source has at most one row for every target match key; decide deterministically how to handle duplicates before the statement.
- A `WHEN NOT MATCHED BY SOURCE` action is used only when the source really is the complete authoritative set for the target scope. It is dangerous for partial batches.
- Concurrency on missing keys is protected where required. Evaluate target range locking such as `HOLDLOCK` together with a unique, supporting key index; expect and handle deadlocks where appropriate.
- The statement is terminated with a semicolon. Dynamic values are parameters, not concatenated literals.
- Trigger behavior, output behavior, indexes, target features, and transaction/retry behavior match the actual workload.

Do not claim `MERGE` is invalid in every possible case, but keep the default recommendation to avoid it. Use it only when a concrete requirement justifies the choice, and tie the exception to current documentation and tested behavior.

## Require a concurrent verification plan

Concurrency claims require multi-session verification; serial execution does not exercise the race windows. Verify the algorithm against the actual SQL Server version and representative schema using concurrent sessions that include both an initially missing key and an existing hot key. Compare the exact expected final state, not only return codes. Check for lost updates, duplicate logical keys, duplicate-key errors, deadlocks, and retried work. Include expected and adverse paths, and record test limits.

Do not invent test results or claim production safety from syntax inspection. If concurrency testing cannot be run, say what remains unverified and provide a precise test plan.
