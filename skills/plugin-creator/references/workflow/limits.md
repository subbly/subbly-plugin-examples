# Limits and retries

Design for production volume, not for the fixture. Count the records of a real shop, the elements of each loop, and the actions per run and per day, then correct the estimate from the first test.

| Limit | Value |
| --- | --- |
| One node output | 6 MB |
| Outputs a run holds at once; a finished loop element keeps only its last node's | 50 MB |
| Active time of a run | 30 minutes |
| Pages of one list | 100 by default: [pages.md](pages.md) |
| Store | 64 KB per value, 256 KB in all: [memory.md](memory.md) |
| Subbly private API | 300 requests a minute per shop |
| Another provider's rate limit | its docs |
| Shop's daily email limit | one for all mail of the shop: [emails.md](emails.md) |

A design that does not fit usually gets there by dropping elements that need nothing, returning only the fields a later node reads, or splitting the list across runs.

## Rate limits

A 429 retries after about 1 s, then 5 s, then 25 s each time. A node has 2 retries by default, so a burst that trips a limit fails within about 10 seconds; `retries: 4` waits out most of a minute. Subbly takes cancel, item delete, and the invoice actions one at a time. Keep `concurrency` low on a loop over `subbly.*` nodes, and split large batches across runs.

## Writes that may have happened

A package node with `idempotent: false` (creates, batches, `subbly.order.ship`) does not retry after a 5xx, a network error, or a timeout, since the write may have gone through. The run fails on that node; check the shop before a rerun or a continue. A 429 still retries. `core.http.request` does retry a write: [core-nodes.md](core-nodes.md).
