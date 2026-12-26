---
'orchid-orm': minor
'pqb': patch
---

Run hooks registered in `init` for writes through relations: nested `create`, `update`, and `delete`, `queryRelated`, and `chain`. Reads with `queryRelated` and `chain` run `beforeQuery` and `afterQuery` (#952)

Throw a clear error for `union`, `intersect`, and `except` in a query that runs `after` hooks of a write. When the query selected a single `json` column, it saved the record but returned wrong data (#1127)

Fix `create` and `update` that return all columns and have nested writes: they could fail with `each UNION query must have the same number of columns` when the main table has columns in the database that are not defined in the code (#952)
