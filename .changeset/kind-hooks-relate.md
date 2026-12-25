---
'orchid-orm': minor
---

Run hooks registered in `init` for writes made through relations: nested `create`, `update`, and `delete`, `queryRelated`, and `chain`. Reads with `queryRelated` and `chain` run `beforeQuery` and `afterQuery` (#952)
